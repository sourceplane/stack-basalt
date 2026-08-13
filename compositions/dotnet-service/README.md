# dotnet-service

`dotnet-service` is an exported Orun composition in the Stack Basalt catalog.

## Purpose

Build, test, containerize and deploy a .NET service to Azure Container Apps.

## Contract

- **Type:** `dotnet-service`
- **Path:** `compositions/dotnet-service`
- **Definition:** `composition.yaml`
- **Schema:** `schema.yaml`

## Profiles

| Profile | Description |
|---------|-------------|
| `pull-request` | PR validation — build, test, render config from the committed fixture. No cloud access. |
| `verify` | Same gate, for lanes that must not mutate. |
| `deploy` | Adds federated Azure login, `az acr build`, live wiring, revision deploy, smoke. |
| `canary` | Deploy, shift `canaryWeight%`, soak, smoke, promote. A failed smoke leaves the old revision on 100%. |

Every profile is a capability **subset** of the same job template — a verify
lane is a deploy lane with the mutating capabilities excluded, never a separate
script that can drift. `scripts/verify.sh` fails the build if a profile names a
capability no job template declares.
