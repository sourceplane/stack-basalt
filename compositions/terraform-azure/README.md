# terraform-azure

`terraform-azure` is an exported Orun composition in the Stack Basalt catalog.

## Purpose

Terraform for Azure resources, authenticated by workload identity federation.

## Contract

- **Type:** `terraform-azure`
- **Path:** `compositions/terraform-azure`
- **Definition:** `composition.yaml`
- **Schema:** `schema.yaml`

## Profiles

| Profile | Description |
|---------|-------------|
| `verify` | Offline — fmt only. No credential, no state access. |
| `plan` | Authenticate, init against platform state, validate, plan. |
| `apply` | Applies the saved plan and publishes wiring outputs. |

Every profile is a capability **subset** of the same job template — a verify
lane is a deploy lane with the mutating capabilities excluded, never a separate
script that can drift. `scripts/verify.sh` fails the build if a profile names a
capability no job template declares.
