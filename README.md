# SmartStormBasin-Reservoir-Network

Detention basin monitoring with dynamic gate control, flood mitigation, and habitat protection.

This project provides on-chain registries and oracles for basin infrastructure and water level telemetry to support safe, transparent operations during storm events. It is built with Clarinet and Clarity and organized for collaborative development with a main/development branch strategy.

## Goals
- Register basins, gates, and spillways with immutable hydraulic parameters.
- Ingest water-level sensor readings and provide time-series queries and basic analytics.
- Enable transparent data for dynamic gate control and downstream safety alerts.
- Track ecosystem-relevant metadata (sediment/nutrients) alongside hydraulic context.

## Repository layout
- `contracts/` — Clarity smart contracts (added on development branch).
- `tests/` — Unit tests scaffolded by Clarinet.
- `settings/` — Clarinet network settings.
- `Clarinet.toml` — Clarinet project configuration.
- `package.json` — Scripts for Clarinet workflows.

## Branching model
- `main`: Initialization files + this README only.
- `development`: Active development, including contract sources and updates. PRs target `main`.

## Contracts (on development branch)
- `basin-inventory-registry.clar`
  - Registers basins, gates, and spillways.
  - Immutable basin identity; updatable operational metadata with access control.
  - Read-only queries to list and fetch infra by basin.
- `water-level-oracle.clar`
  - Owner-writable time-series for sensors (per-basin, per-sensor).
  - Rolling stats (min/max/avg) and range queries.
  - Basic quality flags for ecosystem protection context.

## Data model highlights
- Basins keyed by `uint` identifiers with owner principals.
- Gates and spillways keyed by composite `(basin-id, local-id)`.
- Telemetry keyed by `(sensor-id, seq-num)` and indexed by basin.
- No cross-contract calls; pure separation of concerns.

## Development
Prerequisites:
- Node.js, Clarinet, Git, GitHub CLI (gh)

Common commands:
- Create contract scaffolds: `clarinet contract new <name>`
- Type-check contracts: `clarinet check`
- Run tests: `clarinet test`

Project scripts (via `package.json`):
- `npm run check` → `clarinet check`
- `npm test` → `clarinet test`

## Security and operations
- Registry writes limited to basin owners and authorized operators.
- Oracle writes limited to contract owner; reads are public.
- All parameters validated with conservative bounds and sanity checks.

## License
MIT