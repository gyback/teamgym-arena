---
status: proposed
date: 2026-11-29
decision-makers: Gustav Gybäck
---

# Changing a submitted competition application — immutable revisions, organiser-approved amendments and organiser-defined amendment windows

<!-- Related issue: #68 -->

## Context and Problem Statement

A club's `CompetitionApplication` enters its **Teams** into a competition's **Sections** and **Classes**, with a
roster snapshot of the competing gymnasts ([ADR-0006](0006-tenancy-and-organisation-model.md),
[ADR-0007](0007-primary-data-store-and-data-access.md)). Clubs often need to change an application after they have
submitted it. The most common case is substituting an injured gymnast, but clubs also add or remove a team, or move
a team to another class.

Competitions that host many classes, such as the Swedish level classes Level 9 down to Level 3, often let a team rank
the classes it wants to compete in. The organiser then places each team in one of its choices, for example when the
team's first choice is full. A team that cannot be placed in any of its choices may need to change its entry to
another class.

ADR-0006 says the applying club creates, edits and withdraws the application and the organiser reviews it. It does
not say what an edit after submission means. If the club edits a submitted application in place, the data can change
while the organiser is reviewing it, or after the organiser has accepted it and started the schedule. Nobody can then
tell what the organiser actually reviewed or accepted.

How does a submitted application change, who controls when it may change, and how do we keep a trail of those
changes that both parties can trust?

## Decision Drivers

- The organiser always reviews and decides on a fixed state of an application, never one that changes underneath
  them.
- Both parties can see who changed what and when, and who accepted or rejected each change.
- The organiser controls whether, and until when, late changes are allowed. Competitions differ: a local cup may
  accept substitutions up to the day of the competition, a championship may close them at a fixed date.
- Routine late changes, such as a gymnast substitution, stay cheap for the club and for the organiser.
- A team can rank the **Section** and **Class** combinations it wants to compete in, where the competition allows it,
  and the organiser's placement of the team is part of the trail.
- Every state of an application is checked against the competition's rules, which are fixed once the competition is
  published ([ADR-0006](0006-tenancy-and-organisation-model.md)).
- GDPR: roster snapshots hold personal data about minors. Keeping history must not escape the retention, scrubbing and
  erasure rules of [ADR-0007](0007-primary-data-store-and-data-access.md).
- It fits the modular monolith ([ADR-0004](0004-backend-runtime-and-architectural-style.md)) and PostgreSQL with
  EF Core ([ADR-0007](0007-primary-data-store-and-data-access.md)) with no new infrastructure or library.

## Considered Options

This ADR makes two decisions.

**1. How the history of an application is kept**

- **Option H1:** Edit in place, with a change log (an audit table filled by an EF Core interceptor or a database
  trigger)
- **Option H2:** Immutable application revisions: every submission is a numbered, frozen snapshot
- **Option H3:** Event sourcing the application aggregate

**2. What a club may change after submitting**

- **Option C1:** Nothing: a submitted application is locked, and a club that needs a change withdraws it and applies
  again
- **Option C2:** Free changes until the application deadline, then locked
- **Option C3:** Free resubmission until the application deadline or the organiser's first decision; after that,
  amendments that the organiser accepts or rejects, allowed only in an amendment window that the organiser defines

## Decision Outcome

Chosen options:

1. **History — Option H2: immutable application revisions**, because a revision is the exact thing the organiser
   reviews and decides on. This gives a complete trail and a clear answer to "what did the organiser accept" with
   ordinary relational tables. A change log (H1) records changes but cannot stop them from happening during a review.
   Event sourcing (H3) gives the same guarantees as H2 at a much higher cost.
2. **Changes after submission — Option C3: organiser-approved amendments in an organiser-defined window**, because it
   matches how gymnastics entries work in practice (entries are open until a deadline, late changes need the
   organiser's approval), keeps the organiser in control, and still makes a substitution a small change instead of a
   withdrawal.

### 1. Application revisions

An application is an aggregate root (`CompetitionApplication`) that owns an ordered list of revisions
(`ApplicationRevision`). The revisions are a child collection that the aggregate always loads whole (`AutoInclude()`).

```text
CompetitionApplication                        # aggregate root, xmin concurrency token
├── Id, CompetitionId, ApplyingOrganisationId, OrganiserOrganisationId
├── Status: Draft | Submitted | Accepted | Rejected | Waitlisted | Withdrawn
├── CurrentRevisionNumber: int?               # the revision in force; null until the first submission
├── Placements: EntryPlacement[]              # append-only organiser placements, see section 3
└── Revisions: ApplicationRevision[]
    ├── Number: int                           # 1, 2, 3 … within the application
    ├── State: Draft | Submitted | Current | Superseded | Declined | Discarded
    ├── CreatedByUserId, CreatedAtUtc
    ├── SubmittedByUserId?, SubmittedAtUtc?
    ├── DecidedByUserId?, DecidedAtUtc?, DecisionNote?   # set when the organiser accepts or declines an amendment
    └── TeamEntries: TeamEntry[]
        ├── TeamId
        ├── Preferences: EntryPreference[]    # rank 1, 2, 3 …, each a Section and a Class; one when ranking is off
        └── Roster snapshot (ADR-0007)
```

- **A submitted revision never changes.** The domain model exposes no way to edit the team entries of a revision that
  is not a `Draft`. The only later writes to a submitted revision are its state (for example `Current` to
  `Superseded`), the decision fields, and the GDPR scrubbing and anonymisation of its roster snapshot (see below).
- **A change is a new revision.** The club starts a draft revision as a copy of the current one, edits it, and submits
  it. At most one revision is a `Draft` or awaits a decision at any time.
- **The application status says where the review is; the revision states say which content is in force.** For
  example, an `Accepted` application can have revision 2 `Current` and revision 3 `Submitted`, awaiting the
  organiser's decision on the amendment.
- **Every revision records who and when** (`UserId`, never a name or e-mail address, and UTC `DateTimeOffset` from
  `TimeProvider`). The list of revisions is the audit trail. The difference between two revisions is computed from
  their team entries when it is shown, not stored.
- **Decisions name the revision.** The organiser's accept and decline commands carry the revision number they were
  shown. If that revision is no longer the one awaiting a decision, the command fails with `409 Conflict`. Together
  with the aggregate's `xmin` token ([ADR-0007](0007-primary-data-store-and-data-access.md)), this guarantees that
  the organiser decides on exactly what they saw.
- **Every revision is validated against the competition's rules** before it can be submitted. Applications calls a
  rule-check interface in `Competitions.Contracts`, which Competitions implements over the competition's own fixed
  copy of the rules ([ADR-0004](0004-backend-runtime-and-architectural-style.md) cross-module reads). Because the
  rules cannot change after publishing, every revision of an application is judged by the same rules.

### 2. Changing an application after submission

Each competition has an **application deadline** and an **amendment policy**, both owned by the `Competitions`
module and set by the organiser. Applications reads them through `Competitions.Contracts`. They are not part of the
competition's rules, so the organiser can change them after publishing, for example to extend the deadline or to
close amendments early.

| Situation | What the club can do with a new revision |
| --- | --- |
| Before the first submission | Edit the `Draft` revision freely. Only the club sees it. |
| Submitted, before the application deadline, and the organiser has not decided yet | **Resubmit.** The new revision becomes `Current` at once and the previous one becomes `Superseded`. The organiser reviews the latest one. No approval is needed, because the organiser has not acted on the old content. |
| After the application deadline, or after the organiser has accepted or waitlisted the application | **Propose an amendment**, if the amendment policy allows that kind of change now. The revision stays `Submitted` until the organiser accepts it (it becomes `Current`) or declines it (it becomes `Declined`, and the current revision stays in force). |
| Amendments are closed | No changes. The club can still withdraw. |

The amendment policy has an **amendment window** (from the application deadline until a time the organiser chooses,
or closed) and says, for each **kind of change**, whether it may be proposed in the window:

- **Roster change:** the same teams in the same **Sections** and **Classes**, with different gymnasts, for example a
  substitution.
- **Entry change:** a team is added or removed, or its ranked **Section** and **Class** preferences change (one is
  added, removed or reordered, which includes moving to another class when ranking is off). This affects capacity and
  the schedule, so organisers will often allow roster changes but not entry changes.

The kind of change is derived by comparing the draft revision with the current one, never taken from the client.

**Withdrawal is not an amendment.** A club can withdraw its application at any time before the competition, which
sets the status to `Withdrawn` and keeps every revision.

### 3. Ranked preferences and placement

Each competition has an **entry preference policy**, owned by `Competitions` and set by the organiser: the most
preferences a team entry may rank. `1` means no ranking, so every entry names exactly one **Section** and **Class**.
The policy is set while the competition is a draft and is fixed when it is published, like the rules, so that every
application to a competition has the same shape.

- **A team ranks Section and Class pairs.** Usually the pairs differ only in **Class** (Level 5 first, Level 6
  second), but a team can also rank across **Sections**, for example **Mixed** first and **Open** second. No pair
  appears twice, and every pair is checked against the competition's rules when the revision is submitted, so a team
  can only rank combinations it is eligible for.
- **The organiser places each entry, and placing is a review decision, not an amendment.** The organiser places an
  entry in one of its ranked preferences, or marks it `NotPlaced`. A placement is an `EntryPlacement` on the
  application: the `TeamId`, the revision number it was made on, the chosen rank (or `NotPlaced`), the organiser's
  `UserId` and the UTC time. Placements are never edited. Placing the entry again appends a new placement, and the
  latest one counts, so the trail shows every placement and re-placement.
- **A placement only applies to the revision it names.** Like accept and decline, the placement command carries the
  revision number the organiser was shown, and fails with `409 Conflict` if that revision is no longer current. When a
  new revision becomes current, an entry keeps its placement only if its preferences did not change. Otherwise it is
  unplaced again and the organiser places it anew.
- **The organiser can accept an application only when every entry is placed or `NotPlaced`.** The placed preference
  is the **Section** and **Class** the team competes in, and the one `Scheduling` uses.
- **A team that did not fit any of its choices** is `NotPlaced` and does not compete. Its club can propose an entry
  change that removes the team or moves it to a class it did not rank, through the amendment window of section 2, or
  withdraw the whole application. The organiser never places a team in a class it did not rank.

### 4. Visibility and permissions

This refines the two-party visibility rule of [ADR-0006](0006-tenancy-and-organisation-model.md) without changing it:

- The applying club sees the application and all its revisions.
- The organiser sees the application once it has a submitted revision, and then every revision except a `Draft` or a
  `Discarded` one, which never left the club. A request for one of those returns `404 Not Found`
  ([ADR-0008](0008-identity-authentication-and-authorisation.md)).
- Creating, editing, submitting and withdrawing revisions needs `Application.Submit`. Accepting and declining an
  amendment, and placing entries, need `Application.Review`
  ([ADR-0008](0008-identity-authentication-and-authorisation.md)). Setting the deadline, the amendment policy and the
  entry preference policy needs `Competition.Manage`.

### 5. Persistence and personal data

- The tables live in the `applications` schema: `competition_applications`, `application_revisions`,
  `application_team_entries`, `application_entry_preferences`, `application_entry_placements` and
  `application_roster_entries`. The roster snapshot of [ADR-0007](0007-primary-data-store-and-data-access.md) is now
  kept per revision.
- Revisions multiply roster snapshots. The ADR-0007 rules apply to **every revision**: the 12-month scrub after the
  competition, and erasure or anonymisation on request, clear the personal data in all revisions' roster entries,
  keeping the non-personal counts. History never becomes a reason to keep personal data longer.
- A `DecisionNote` is written by the organiser for the club. The UI asks organisers not to put personal data in it,
  and it is never logged.

### 6. Integration events

When the content in force of an `Accepted` application changes (an amendment is accepted, or an entry is placed
again), Applications publishes an in-process integration event with the application and revision identifiers, so
that `Scheduling` can react ([ADR-0004](0004-backend-runtime-and-architectural-style.md)). Withdrawal publishes its
own event, as ADR-0004 already foresees.

### Out of scope

- Accepting some amendments automatically, for example a roster change that still satisfies the rules. The policy
  can gain an "accept automatically" setting per kind of change later, without changing this model.
- How the organiser decides placements: by hand, by capacity per class, or automatically by rank. That is feature
  work in `Applications`; this ADR only fixes what a placement is and how it is recorded.
- Late-entry or amendment fees. The MVP has no payments.
- A general, cross-module audit log of every user action. If one is needed, it gets its own ADR.

### Consequences

- Good, because the organiser always reviews and decides on a frozen revision, so a club can never change data under
  an ongoing review or after acceptance without the organiser's consent.
- Good, because the trail of who changed and decided what, and when, is the data model itself, not a side table that
  can drift from it.
- Good, because organisers choose per competition how strict late changes are, and substitutions stay cheap.
- Good, because a team that does not get its first choice can be placed in another ranked class without an amendment,
  and the organiser never moves a team to a class it did not ask for.
- Good, because the model needs only ordinary tables, EF Core and the existing `xmin` concurrency, with no new
  infrastructure.
- Bad, because every change copies the whole set of team entries and roster snapshots, which multiplies rows and
  personal data. Applications are small (a few teams, tens of gymnasts), and the ADR-0007 scrubbing covers every
  revision.
- Bad, because the application status and the revision states are two state machines that must stay consistent. They
  live in one aggregate and are covered by domain unit tests.
- Bad, because placements are a third piece of state next to the application status and the revision states, and
  must be re-checked whenever a new revision becomes current.
- Bad, because the `applications` tables differ from the list in ADR-0007, which this ADR extends.

### Confirmation

- Domain unit tests in `tests/Modules/Applications.UnitTests` cover the revision rules: a submitted revision's team
  entries cannot change, resubmission before the deadline, amendments only inside the window and only for the allowed
  kinds of change, decisions on a stale revision fail, and declining keeps the current revision in force. They also
  cover preferences and placement: ranking within the competition's limit and only eligible pairs, placing only in a
  ranked preference, placements surviving a new revision only when the entry's preferences are unchanged, and
  accepting only when every entry is placed or `NotPlaced`.
- Integration tests in `tests/Api.IntegrationTests` cover the endpoints: the organiser gets `404` for a club's draft
  revision, another organisation gets `404` for the whole application, a stale decision or placement gets `409`, a
  club cannot place its own entries (`403`), and the scrubbing
  and erasure jobs clear the roster entries of every revision.
- Code review checks that no handler or EF Core configuration edits a submitted revision's team entries.

## Pros and Cons of the Options

### Option H1: Edit in place, with a change log

- Good, because it is cheap to add, and an interceptor or trigger catches every change without effort in each use case.
- Good, because it can audit any table, not only applications.
- Bad, because it records changes after they have happened. It cannot stop a club from changing an application while
  the organiser reviews it, which is the problem this ADR solves.
- Bad, because reconstructing what the organiser saw at a given moment means replaying column-level changes.
- Bad, because a change log holds old values of personal data in a second place, which the ADR-0007 scrubbing would
  also have to cover.

### Option H2: Immutable application revisions

- Good, because each revision is exactly what was submitted and reviewed, and the organiser decides on a named
  revision.
- Good, because comparing two revisions is simple, and showing the history needs no replay.
- Good, because it uses ordinary relational tables and EF Core.
- Neutral, because the copies make an application larger, which matters little at TeamGym scale.
- Bad, because it adds a second state machine (revision states) next to the application status.

### Option H3: Event sourcing the application aggregate

- Good, because it gives the most complete trail: every change is an event.
- Bad, because it needs an event store, projections and event versioning, a new pattern that no other module uses and
  that [ADR-0004](0004-backend-runtime-and-architectural-style.md) and
  [ADR-0007](0007-primary-data-store-and-data-access.md) did not choose.
- Bad, because erasing personal data from an immutable event stream needs extra techniques (such as crypto-shredding).
- Bad, because the question that matters ("what did the organiser accept") still needs a projection that looks like
  H2's revisions.

### Option C1: Lock on submission

- Good, because it is the simplest rule.
- Bad, because a single substitution means withdrawing and applying again, which loses the place in the review and
  any waitlist position, and makes the organiser review everything again.

### Option C2: Free changes until the application deadline, then locked

- Good, because it is simple, and it is how many entry systems work.
- Bad, because changes before the deadline can still happen during the organiser's review, or after the organiser
  has already accepted the application.
- Bad, because the very common late substitution is impossible.

### Option C3: Organiser-approved amendments in an organiser-defined window

- Good, because the organiser controls when, and which kinds of, late changes are possible, per competition.
- Good, because the organiser explicitly accepts every change after the deadline or after a decision.
- Good, because a substitution stays a small, reviewable change.
- Bad, because the organiser has more decisions to make, which automatic acceptance can reduce later.
- Bad, because the deadline, the window and the kinds of change are more rules to explain in the UI.

## More Information

- Refines the `CompetitionApplication` row of the ownership table in
  [ADR-0006](0006-tenancy-and-organisation-model.md) and extends the `applications` tables and roster snapshot
  retention of [ADR-0007](0007-primary-data-store-and-data-access.md).
- Builds on the competition's fixed copy of the rules and the two-party application visibility introduced with the
  rule sets (#25).
- Revisit this decision if organisers ask for automatic acceptance, or if a cross-module audit log is needed.
