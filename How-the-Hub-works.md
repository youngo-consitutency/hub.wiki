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

An account identifies a person or organisation. An assignment records a responsibility in a group, team or other body. A working-group contact should be able to manage their own group without gaining access to every other group. The staff console has a separate account collection; a member account labelled admin is not automatically a console account.

This UML class diagram shows the main relationships, rather than every database field.

```mermaid
classDiagram
    Account "1" --> "0..*" Assignment : holds
    Assignment "0..*" --> "1" Scope : applies within
    Scope <|-- WorkingGroup
    Scope <|-- Team
    Account "1" --> "0..*" DecisionProposal : proposes
    DecisionProposal "1" --> "0..*" DecisionBallot : receives
    Account "1" --> "0..*" FundingRequest : submits
    WorkingGroup "1" --> "0..*" Event : organises
    class Account {
        membershipStatus
        membershipTrack
    }
    class Assignment {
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

Members can suggest content. Assigned editors prepare it and publishers review it. An assistant’s research must retain sources and a verification caveat. Research responses do not approve, publish or transmit material. Separate proposal tools, where implemented, still require the relevant human review and application steps.

## The software in plain English

| Part | Role | Where to look |
| --- | --- | --- |
| React | Builds the screens and interactive controls | `spa/src` |
| Next.js | Runs the website and server routes | `src/app` |
| Payload | Provides content collections, account handling and the staff console | `src/payload.config.ts`, `src/collections` |
| PostgreSQL | Stores accounts, content, assignments and workflow records | Database; structure changes in `src/db/migrations` |
| Domain API | The named server actions used by the member interface | `src/endpoints`, `src/lib` |

A deployment is a running copy of this software. Its database, secrets and delivery settings determine whether it is a development, demo or live environment. A successful build alone does not prove the live service is ready.
