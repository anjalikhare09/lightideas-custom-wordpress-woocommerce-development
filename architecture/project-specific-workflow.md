# Project-specific development workflow

[Project overview](../README.md) | [Live website](https://lightideas.com/)

## Conceptual delivery workflow
The following illustrates a reasonable development sequence for the confirmed scope, not an audited record of project milestones.

```mermaid
flowchart TD
    A[Client-provided mockups] --> B[Interpret layout and requirements]
    B --> C[WordPress theme and page development]
    C --> D[WooCommerce customization]
    C --> E[Community and marketplace related customization]
    D --> F[Third-party integration work]
    E --> F
    F --> G[Recommended functional and responsive checks]
    G --> H[Website delivery]
```

## Review considerations
Compare layouts with approved mockups, review navigation and product discovery, and check relevant integration behavior in an authorized test environment. These are recommended checks, not claims of completed testing. Ongoing maintenance is outside the confirmed scope.

See [quality and scope](../docs/quality-and-scope.md).
