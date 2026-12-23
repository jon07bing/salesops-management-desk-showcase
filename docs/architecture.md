# High-level architecture

SalesOps Management Desk is designed as a web-based operations workspace. The diagrams below describe logical relationships rather than the deployed network, infrastructure inventory, database schema or internal implementation.

## Logical application architecture — implemented components

```mermaid
flowchart LR
    U["Authenticated users"] --> W["Responsive web workspace"]
    W <--> A["Authentication and access management"]
    W <--> D["Managed relational data platform"]
    W <--> S["Application service functions"]
    S <--> D
    S --> N["Notification services"]
    S <--> I["Supporting integrations"]
```

- **Web workspace:** Presents requests, dashboards, deadlines, recurring work and team administration.
- **Identity and access:** Associates users with authenticated sessions and role-aware application capabilities.
- **Data platform:** Persists operational records and supports realtime updates.
- **Application services:** Support workflows that require server-side processing and integration.
- **Supporting integrations:** Enable notifications and spreadsheet synchronization.

This is a simplified logical view of capabilities present in the implementation. It does not specify protocols, service locations, configuration, network boundaries or infrastructure settings.

## Request lifecycle — conceptual workflow

```mermaid
flowchart LR
    A["Request submitted"] --> B["To Do"]
    B --> C["In Progress"]
    C --> D["Done"]
    B -.-> E["Deadline and workload visibility"]
    C -.-> E
    D -.-> E
    R["Recurring work"] -.-> B
```

The lifecycle diagram is illustrative rather than a specification of permitted transitions or internal rules. The actual application applies access and workflow rules appropriate to each user's context.
