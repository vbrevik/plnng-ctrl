# PLNNG-CTRL (Planning Module)

Operational planning and assumptions management for planners.

## Crates

| Crate | Description |
|-------|-------------|
| `assumptions` | Planning assumptions tracking and validation |
| `planning-server` | Unified server for planning features |

## Target Users

- **Operational Planners**
- **Joint Planning Groups (JPG)**
- **Mission Planners**

## Features

- Planning assumptions CRUD
- Assumption validation/invalidation
- CONOPS development
- COA analysis
- Branch and sequel planning

## Future Expansion

This module will expand to include:
- Detailed COA development
- Wargaming integration
- Synchronization matrix
- Decision support matrix

## Quick Start

```bash
cargo build --workspace
cargo run -p planning-server
```
