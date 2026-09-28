The YOUNGO Hub brings public information, member activity and internal review processes into one system. It is designed so that different groups of users can work within the same platform without automatically gaining access to areas outside their responsibilities.

Public visitors can explore YOUNGO, its working groups, youth conferences and shared resources. Members can sign in to contribute to group work, events, opportunities, decisions and other internal processes. People with additional responsibilities, such as working-group contacts or reviewers, receive access to the relevant parts of the system.

## Platform structure

The Hub is divided into three connected spaces.

| Space | Purpose | Access |
| --- | --- | --- |
| Public website | YOUNGO information, working groups, youth conferences and resources | Anyone |
| Member Hub | Group work, events, opportunities, contributions, decisions, voting and requests | Members, depending on their status and responsibilities |
| Staff console | Administrative records, configuration and system management | Separately authorised staff accounts |

These spaces use the same underlying platform, but they do not share the same permissions.

The shared resource collection also sits inside the Hub. When material is imported from another source, its original attribution and review status are retained. Inclusion in the resource collection should not be interpreted as an endorsement by YOUNGO.

## Request and access flow

The browser provides the interface, while the Hub server is responsible for enforcing access rules and interacting with the database.

Whenever someone opens a group, submits a proposal, changes a record or performs another protected action, the browser sends the request together with the user's session. The server then checks the person's identity, membership status and relevant responsibilities before deciding whether the request should continue.

Only an authorised request can read or modify protected records.

This distinction is important because interface-level restrictions are not security controls. Hiding a button can improve the user experience, but the same permission rule must still be enforced by the server.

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

## Accounts, assignments and responsibilities

An account represents a person or organisation using the Hub. Responsibilities are stored separately as assignments rather than being treated as broad account-wide privileges.

An assignment links an account to a specific scope, such as a working group, team, YOUNGO body or organisation, and records the role held within that scope.

This allows permissions to stay local to the responsibility that created them. For example, a working-group contact may need to manage events, records and membership information for their own group, but that should not give them equivalent access to every other working group.

For this reason, access checks consider both the role and the scope in which that role applies.

Assignments are created through the relevant appointment, selection or governance process. They can also include an active period through `startsAt` and `endsAt`. They should not be treated as arbitrary fields that can be changed directly through the generated API.

The staff console follows a separate access model. A normal member account does not become a staff-console account simply because it receives an `admin` label or another high-level role inside the member system.

The following diagram shows the main relationships between accounts, assignments and several core Hub entities. It is intentionally simplified and does not represent every database field.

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

Election ballots are handled separately from ordinary decision ballots.

The account-linked `DecisionBallot` relationship shown above describes ballots used in normal decision-making processes. It should not be interpreted as the design used for secret elections.

The current election implementation uses a separate credential-based approach, but it still relies on trust in the Hub server. It is therefore not an independently verifiable cryptographic election system.

## Decisions and voting

The Hub can record a decision-making process from the initial proposal through consultation, revision, voting and the final outcome.

A proposal normally begins in a draft state. Once presented, it can move into consultation, where members provide feedback. The proposal can then be revised before moving to the actual decision stage.

Some decisions may be adopted through consensus, while others move to a formal vote. Voting outcomes depend on the applicable rules, including eligibility, support thresholds and quorum requirements.

Different YOUNGO bodies and process types may follow different timelines or additional procedures. The state diagram below therefore represents the main route rather than every possible transition.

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

Other cases, including withdrawals, vetoes and accelerated processes, follow their own rules.

The system also keeps operational state separate from formal political or organisational status. For example, a proposal appearing as adopted inside a demo deployment does not mean YOUNGO has actually endorsed it.

Recording a decision, formally endorsing a position, publishing material and transmitting it outside YOUNGO are separate actions and should remain separate in both the software and the surrounding governance process.

## Content and assistant tools

Members can suggest content through the Hub, after which it moves through the relevant editorial and review process.

Editors can prepare or revise submitted material, while authorised publishers are responsible for final review and publication. This keeps content creation separate from the authority to publish it.

Assistant tools connect to the Hub through a separate service called `mcp-content`.

The service does not receive direct database credentials. Instead, it holds a Hub account credential and communicates with the platform through the same application-level interfaces used by other clients.

As a result, assistant-generated changes remain subject to normal permissions, review queues and audit records. An assistant cannot bypass the Hub's access model simply because it is operating through an automated interface.

Research produced by an assistant must retain its sources and make clear when the information still requires verification. Research output alone does not approve, publish, endorse or transmit material.

Where dedicated assistant tools exist for proposals or other governed processes, they still sit inside the relevant human review and approval flow.

## Technology stack

The Hub combines a Next.js application, Payload CMS, PostgreSQL and a React-based member interface.

| Component | Role | Main location |
| --- | --- | --- |
| Next.js | Hosts the website, API, staff console, health endpoint and calendar feeds | `src/app` |
| Payload CMS | Defines collections, authentication, the admin console and database migrations | `src/payload.config.ts`, `src/collections`, `src/db/migrations` |
| PostgreSQL | Stores accounts, content, assignments, workflows and audit records | Accessed through Payload and `pg` in `src/lib/pg.ts` |
| React SPA | Provides the member-facing interface and client-side navigation | `spa/src`, mounted through `src/components/SpaRoot.tsx` |
| Domain API | Provides the JSON endpoints used by the member interface | `src/endpoints`, registered through `src/endpoints/index.ts` |
| Domain logic | Contains framework-independent rules for decisions, memberships, tallies and similar processes | `src/lib`, `src/modules` |
| Shared vocabulary | Contains labels and constants shared between the server and member interface | `spa/shared` |
| Content MCP | Exposes Hub content and actions to assistant tools without direct database access | `mcp-content` |

The Next.js application exposes several important routes. The main API is available through `/api/[...slug]`, while the staff console is mounted at `/console`. Operational checks use `/healthz`, and calendar feeds are exposed through `/ics/*`.

The member interface is implemented as a React single-page application under `spa/src` and mounted into the main application through `src/components/SpaRoot.tsx`.

The domain API is kept separate from the member interface itself. Its endpoints live under `src/endpoints`, while business rules that should not depend on HTTP or UI behaviour live under `src/lib` and `src/modules`.

This separation is intended to keep rules such as decision windows, membership checks and vote tallies reusable and testable without tying them directly to one interface.

## Notifications and background work

Delivery work is decoupled from requests. Email broadcasts and push campaigns enqueue per-recipient jobs in `notification_outbox` and return immediately; delivery runs in the background with leases, retries and deduplication, so a slow provider cannot time out the request and a duplicate enqueue cannot double-send. See [Notifications and delivery](Notifications-and-delivery).

## Testing

The integration test suite uses Vitest and lives under `tests/int`.

These tests run against a real server and database so that API behaviour, persistence and access rules can be tested together rather than only as isolated functions.

End-to-end tests use Playwright and live under `tests/e2e`. They cover user-facing flows across both the member interface and the staff console.

Together, the two test layers are intended to catch both backend integration problems and failures in real browser-based workflows.

## Deployments and environments

A deployment is a running instance of the Hub.

The codebase itself does not determine whether that instance is a development, demo or live environment. That depends on the surrounding configuration, including the database, secrets, delivery settings and external services connected to it.

For the same reason, a successful software build does not prove that a live deployment is ready.

A build only confirms that the application could be produced successfully from the current source code. Deployment readiness also depends on configuration, migrations, secrets, external services, access controls and the state of the environment itself.