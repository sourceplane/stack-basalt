# dotnet-package

`dotnet-package` is an exported Orun composition in the Stack Basalt catalog.

## Purpose

Restore, build, test and pack a shared .NET library.

## Contract

- **Type:** `dotnet-package`
- **Path:** `compositions/dotnet-package`
- **Definition:** `composition.yaml`
- **Schema:** `schema.yaml`

## Profiles

| Profile | Description |
|---------|-------------|
| `quick-check` | Fast PR gate — build and test. |
| `verify` | Same gate for non-artifact lanes. |
| `release` | Adds `dotnet pack`. |

Every profile is a capability **subset** of the same job template — a verify
lane is a deploy lane with the mutating capabilities excluded, never a separate
script that can drift. `scripts/verify.sh` fails the build if a profile names a
capability no job template declares.
