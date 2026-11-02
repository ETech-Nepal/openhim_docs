# diagrams/

Mermaid sources (`.mmd`) with rendered PNGs next to them. Render one with
`npx @mermaid-js/mermaid-cli -i <file>.mmd -o <file>.png -b white -s 2`.

| File | Shows | Used in |
| --- | --- | --- |
| `components.mmd` | Components and routes | [README](../../README.md), [14](../14-system-architecture.md), [ARCHITECTURE-AND-DFD](../../ARCHITECTURE-AND-DFD.md) |
| `dfd-level-0.mmd` | Context DFD | [14](../14-system-architecture.md) |
| `dfd-level-1.mmd` | Processes and data stores | [15](../15-data-flow-diagrams.md) |
| `flow1-token.mmd` | Token request and authenticated call | [15](../15-data-flow-diagrams.md) |
| `flow2-cdrs-ingest.mmd` | CDRS rows through transform, identity, JeMPI, HAPI | [15](../15-data-flow-diagrams.md) |
| `flow5-merge.mmd` | Duplicate review and merge | [15](../15-data-flow-diagrams.md) |
| `duplicate-merge-flow.mmd` | Merge as DFD level 2 (process 5.0) | [11](../11-mpi-jempi.md) |
| `hid-generation-flow.mmd` | Health ID issuing and binding to the golden record | [13](../13-hid-generation.md) |
| `patient-lifecycle.mmd` | States of a patient identity | [ARCHITECTURE-AND-DFD](../../ARCHITECTURE-AND-DFD.md) |
| `database-erd.mmd` | Identity database (`health_ids`, `review_tasks`) | [10](../10-database.md) |
| `deployment-architecture.mmd` | Single-VPS deployment | [14](../14-system-architecture.md) |
| `trust-boundaries.mmd` | Trust boundaries | [19](../19-security.md) |

The diagrams of the earlier design (`system-architecture`, `request-flow`,
`patient-registration-flow`, `patient-id-flow`) were removed on 2 November 2026; they
showed the deleted FHIR orchestrator, intake and admin mediators.
