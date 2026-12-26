# Website architecture

[Project overview](../README.md) | [Live website](https://lightideas.com/)

## Conceptual architecture
This diagram groups detected technologies and apparent module responsibilities. It is not a verified production topology or dependency graph.

```mermaid
flowchart TD
    A[Website visitors] --> B[WordPress presentation layer]
    B --> C[Light Ideas Theme]
    B --> D[WordPress application layer]
    D --> E[WooCommerce]
    D --> F[Named Light Ideas plugins]
    F --- G[Accounts and community]
    F --- H[Home and marketplace]
    F --- I[Payment-related module]
    D --> J[(MySQL)]
    K[Nginx and Plesk detected] -. infrastructure context .-> B
```

The theme represents the presentation layer; WooCommerce represents commerce capabilities. Named plugins suggest functional groupings, not verified data flows. Payment providers, authentication mechanisms, API endpoints and deployment configuration are not disclosed or inferred.

See [technology overview](../docs/technology-overview.md) for evidence boundaries.
