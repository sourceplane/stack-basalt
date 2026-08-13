# ef-migrate

`ef-migrate` is an exported Orun composition in the Stack Basalt catalog.

## Purpose

EF Core migration bundles — planned and rehearsed on pull requests, applied on merge.

## Contract

- **Type:** `ef-migrate`
- **Path:** `compositions/ef-migrate`
- **Definition:** `composition.yaml`
- **Schema:** `schema.yaml`

## Profiles

| Profile | Description |
|---------|-------------|
| `plan-only` | PR gate — bundle, print idempotent SQL, rehearse against a throwaway Postgres. Never touches the environment. |
| `verify` | Bundle and rehearse, without the SQL dump. |
| `apply` | Rehearses the same bundle, then applies it to the environment. |

Every profile is a capability **subset** of the same job template — a verify
lane is a deploy lane with the mutating capabilities excluded, never a separate
script that can drift. `scripts/verify.sh` fails the build if a profile names a
capability no job template declares.
