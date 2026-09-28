The Hub connects YOUNGO’s public information, member work and review processes. Visitors can explore YOUNGO and its resources. Members sign in to contribute. Assigned teams handle the work that needs extra permissions.

## Three connected spaces

| Space | What it is for | Who uses it |
| --- | --- | --- |
| Public website | YOUNGO information, working groups, youth conferences and resources | Anyone |
| Member Hub | Group work, events, opportunities, contributions, decisions, voting and requests | Members, with access based on their status and responsibilities |
| Staff console | Managing stored records and administrative settings | Separately authorised staff accounts |

The shared resource collection lives inside the Hub. Imported records retain their source credits and review status. A listing is not an endorsement.

## What happens when you use it

The browser displays the interface. A server receives each request, checks access and reads or changes the database. Hiding a button is not an access check: the server must enforce the same rule.

```mermaid
sequenceDiagram
    actor Member
    participant Browser as Member interface
    participant Server as Hub server
    participant Access as Access checks
    participant DB as PostgreSQL database
    Member->>Browser: Open a group or submit a proposal
    Browser->>Server: Send request with session
    Server->>Access: Check identity, status and responsibility
    alt Allowed
        Server->>DB: Read or update permitted records
        DB-->>Server: Result
        Server-->>Browser: Permitted result
        Browser-->>Member: Show result
    else Not allowed
        Server-->>Browser: Sign-in or access error
        Browser-->>Member: Explain what is missing
    end
```

## Accounts and responsibilities

An account identifies a person or organisation. An assignment records a responsibility in a working group, team, platform body or organisation, each identified by a scope type and identifier. A working-group contact should be able to manage their own group without gaining access to every other group, so access checks resolve the assignment's scope rather than any global label. Assignments are created by governed appointment and selection flows and carry an active window — they are not edited directly over the generated API. The staff console has a separate account collection; a member account labelled admin is not automatically a console account.

This UML class diagram shows the main relationships, rather than every database field.

```mermaid
classDiagram
    Account "1" --> "0..*" Assignment : holds
    Assignment "0..*" --> "1" Scope : applies within
    Scope <|-- WorkingGroup
    Scope <|-- Team
    Scope <|-- Body
    Scope <|-- Organisation
    Account "1" --> "0..*" DecisionProposal : proposes
    DecisionProposal "1" --> "0..*" DecisionBallot : receives
    Account "1" --> "0..*" FundingRequest : submits
    WorkingGroup "1" --> "0..*" Event : organises
    class Account {
        membershipStatus
        membershipTrack
    }
    class Assignment {
        scopeType
        scopeId
        role
        status
        startsAt
        endsAt
    }
    class DecisionProposal {
        status
        version
        consultationEndsAt
        votingEndsAt
    }
```

Election ballots use a separate credential-based design. The diagram’s account-linked decision ballots must not be read as a description of election secrecy. The current election implementation relies on trust in the server; it is not an independently verifiable cryptographic election system.

## Decisions and voting

A decision-making process (DMP) records a proposal, consultation, revisions and its outcome. The software includes several process types; timing and eligibility depend on the applicable policy and body. This simplified UML state diagram shows the main route, not every exceptional transition.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Consultation: Present proposal
    Consultation --> Revision: Resolve feedback
    Revision --> Decision: Present revised proposal
    Decision --> Adopted: Record consensus
    Decision --> Voting: Open eligible vote
    Voting --> Adopted: Required support and quorum
    Voting --> Rejected: Insufficient support
    Voting --> FailedQuorum: Too few eligible votes
    Adopted --> [*]
    Rejected --> [*]
    FailedQuorum --> [*]
```

Withdrawal, vetoes and accelerated processes have their own rules. A demo outcome does not establish constituency endorsement. Publishing a decision, endorsing a policy and transmitting material outside YOUNGO are separate actions.

## Content and assistants

Members can suggest content. Assigned editors prepare it and publishers review it. Assistant tools reach the Hub through the separate `mcp-content` service, which holds a Hub account credential — never database access — so every agent write passes through the same review queues and audit trail as a human's. An assistant's research must retain sources and a verification caveat. Research responses do not approve, publish or transmit material. Separate proposal tools, where implemented, still require the relevant human review and application steps.

## The tech stack

| Part | Role | Where to look |
| --- | --- | --- |
| Next.js | Hosts the site, the API (`/api/[...slug]`), the staff console (`/console`), health check (`/healthz`) and calendar feeds (`/ics/*`) | `src/app` |
| Payload CMS | Collection schemas, account/auth handling, admin console, migrations | `src/payload.config.ts`, `src/collections`, `src/db/migrations` |
| PostgreSQL | Stores everything — accounts, content, assignments, workflow and audit records | Accessed via Payload and `pg` (`src/lib/pg.ts`) |
| React SPA | The member interface, bundled into the app and routed client-side | `spa/src`, mounted by `src/components/SpaRoot.tsx` |
| Domain API | JSON endpoints the member interface calls, one file per domain | `src/endpoints`, registered via `src/endpoints/index.ts` |
| Domain logic | Framework-free rules (decision windows, tallies, memberships) kept separate from HTTP | `src/lib`, `src/modules` |
| Shared vocabulary | Labels and constants used by both server and member interface | `spa/shared` |
| Content MCP | Separate service exposing Hub content to assistant tools; never holds database credentials | `mcp-content` |

Tests: Vitest integration suite (`tests/int`) runs against a real server and database; Playwright (`tests/e2e`) drives the console and member flows.

A deployment is a running copy of this software. Its database, secrets and delivery settings determine whether it is a development, demo or live environment. A successful build alone does not prove the live service is ready.
