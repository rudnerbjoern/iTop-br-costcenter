# Optional cost center bridges for iTop 3.3

## Installation and compatibility matrix

The [manifest](../extension.xml) bundles six modules at version `3.3.0`.
The selectable base `br-costcenter` requires `itop-config-mgmt/3.3.0`.
It owns the catalog and assignments on FunctionalCI and Contact. The five
bridges below are optional. Each requires `br-costcenter/3.3.0` directly.
Setup's `auto_select` checks that both the base and the named partner are selected.
The table lists the other dependencies. **Ticket bridge** means
`br-costcenter-bridge-for-itop-tickets/3.3.0` throughout.

| Module ID | Partner for automatic selection | Additional required dependencies | Alternative dependency in the descriptor |
| --- | --- | --- | --- |
| `br-costcenter-bridge-for-itop-tickets` | `itop-tickets` | `itop-tickets/3.3.0` | None |
| `br-costcenter-bridge-for-itop-request-mgmt-itil` | `itop-request-mgmt-itil` | `itop-request-mgmt-itil/3.3.0` and ticket bridge | None |
| `br-costcenter-bridge-for-combodo-pmp-light` | `combodo-pmp-light` | `itop-config-mgmt/3.3.0` and ticket bridge | `br-costcenter/3.3.0 \|\| combodo-pmp-light/1.1.0` |
| `br-costcenter-bridge-for-br-medicaldevice` | `br-medicaldevice` | `itop-config-mgmt/3.3.0` | `br-costcenter/3.3.0 \|\| br-medicaldevice/3.2.1` |
| `br-costcenter-bridge-for-br-orderrequest` | `br-orderrequest` | `itop-config-mgmt/3.3.0` and ticket bridge | `br-costcenter/3.3.0 \|\| br-orderrequest/0.0.1` |

A plain dependency version is a minimum. In the three `||` expressions either
side suffices. The base already satisfies the left side, so Setup does not
independently enforce the partner versions on the right. Check those partner
versions, their own iTop compatibility and the target XML layout before installation.
The numbers describe dependency declarations, not a tested version matrix.

Without the corresponding partner selected, its bridge is not auto-selected.
The three alternatives allow discovery without those external extensions and
allow ordering after participating providers. Hard dependencies still matter
during module discovery. Check missing modules when the bundle is unavailable.
Never force a bridge whose target classes are absent. All 17 bridge class
deltas use `must_exist`. A missing target or required fieldset can break compilation.

See [iTop dependency evaluation](https://github.com/Combodo/iTop/blob/3.3.0/setup/moduledependency/dependencyexpression.class.inc.php)
and [extension discovery](https://github.com/Combodo/iTop/blob/3.3.0/setup/extensionsmap.class.inc.php#L489-L506).

The examples use the [sample catalog](cost-center-hierarchy.md). Substitute real
object IDs from your installation when assigning or searching for records.

## Ticket and request class matrix

The ticket bridge defines the optional `Ticket.costcenter_id` and derived
`Ticket.costcenter_name`. The key uses the [organization filter](organization-filtering.md).
Each ticket descendant below inherits both fields. The form and search additions
show the key. Flags apply to that key in the specified state.

| Class | Bridge action | Detail position | Search rank | Read-only state added |
| --- | --- | --- | --- | --- |
| `Ticket` | Defines both fields | Top level 115 | 115 | None |
| `UserRequest` | ITIL presentation and flag | `col:col1` / `fieldset:Ticket:moreinfo` 22 | 251 | `resolved` |
| `Project` | Project Management Light presentation and flag | `col:col0` / `fieldset:Project:Budget` 07 | 221 | `closed` |
| `OrderRequest` | Presentation, flag and default calculation | `col:col1` / `fieldset:OrderRequest:costs` 15 | 95 | `submitted` |
| `OrderRequestType` | Defines `default_costcenter_id` and `default_costcenter_name` | Top level 65 | 65 | None |

### Assign a ticket, ITIL user request or project

- **Ticket.** Assign Operations (101) on a supported North ticket form and
  search `Ticket` by `costcenter_id`. There is no automatic copy from a caller.
  A subclass with a custom layout may require its own presentation change.
- **UserRequest.** Set the value under the ticket information fieldset before
  resolution. At `resolved` the ITIL bridge makes it read-only. This rule
  targets `itop-request-mgmt-itil`. A different request module does not activate it.
- **Project.** Choose 101 in the budget section and search by that key after
  closing the project. The field is read-only at `closed`. The bridge adds no
  calculation of budget amounts.

These flags describe the bridge contributions. Other states, permissions and
providers can impose additional restrictions. A read-only form flag is distinct
from a compute-values callback. See the upstream [Project](https://github.com/Combodo/combodo-pmp-light/blob/4415244fe7df66c30d0b6e234c81235b0ede547d/datamodel.combodo-pmp-light.xml#L1086-L1093)
and [OrderRequest](https://github.com/rudnerbjoern/iTop-br-orderrequest/blob/main/br-orderrequest/datamodel.br-orderrequest.xml)
definitions.

## OrderRequest defaults and manual overrides

On `OrderRequestType` set **Default cost center** to an existing center
available for the type's organization. Its optional key targets `CostCenter`.
The external field reads the center's name. On `OrderRequest` the actual
assignment is `costcenter_id`. The dictionary label `cost_center` defines no
such XML attribute in this bridge.

The [order bridge callback](../br-costcenter-bridge-for-br-orderrequest/datamodel.br-costcenter-bridge-for-br-orderrequest.xml)
`OnOrderRequestComputeValuesCostCenter` runs on `EVENT_DB_COMPUTE_VALUES` at rank 20.
It checks whether `request_type_id` is a key in `ListChanges()`. Apply the first
matching row when the event runs.

| Selected type and change | Current assignment | Type default | Callback result |
| --- | --- | --- | --- |
| Type ID missing, zero or negative, including removal | Any | Irrelevant | Leave unchanged |
| Positive type ID, unchanged | Positive ID | Irrelevant | Preserve the value without a type lookup |
| Lookup fails | Any | Unknown | Leave unchanged |
| Found type, changed | Any, including a manual value | Positive ID | Replace with default |
| Found type, changed | Any | Empty or nonpositive | Clear with `null` |
| Found type, unchanged | Empty or nonpositive | Positive ID | Fill with default |
| Found type, unchanged | Empty or nonpositive | Empty or nonpositive | Leave unchanged |

For example, type A defaults to 101. A blank order receives 101. A manual
override to 102 survives recomputation while A is unchanged. Clearing the
assignment can refill 101. Switching to type B with default 100 replaces even
a manual 102. Switching to a found type C with no default clears it. Removing
the type entirely leaves the current assignment alone.

The callback tests neither status nor organization. It does not declare an
immediate browser refresh on type change. The XML dependency on `request_type_id`
is commented out. Check persisted results after computation and respect the
`submitted` flag when designing form behavior.

## Medical device class matrix

The medical device bridge only adds `costcenter_id` to details under
`col:col2` / `fieldset:Server:otherinfo` at rank 5 and to search at rank 150
on every class below. [MedicalDevice](https://github.com/rudnerbjoern/iTop-br-medicaldevice/blob/main/br-medicaldevice/datamodel.br-medicaldevice.xml)
descends from `ConnectableCI` and inherits both FunctionalCI cost center fields.

| Class group | Classes with explicit layout changes |
| --- | --- |
| Base device | `MedicalDevice` |
| Sample processing | `MedicalDeviceAnalyser`, `MedicalDeviceCentrifuge`, `MedicalDeviceSamplePreparation`, `MedicalDeviceLiquidHandlingSystem`, `MedicalDeviceTubeSorter` |
| Storage and incubation | `MedicalDeviceRefrigerator`, `MedicalDeviceIncubator` |
| Other devices | `MedicalDeviceMIE`, `MedicalDevicePOCT`, `MedicalDeviceMicroscope`, `MedicalDeviceSafetyCabinet` |

For example, assign a North microscope to Diagnostics (102). Search microscopes
by cost center or open the center's CIs tab. The bridge adds no fields, default
calculation or lifecycle restrictions. Without it, an installed FunctionalCI
descendant still inherits the base fields.

## Workstations and peripherals supplied by another extension

[iTop BR Peripherals](https://github.com/rudnerbjoern/iTop-br-peripherals/blob/main/docs/integrations.md)
ships its own cost center bridge. It can expose the inherited key on workstations
and devices and copy a nonzero workstation assignment to connected equipment.
Check that extension's synchronization settings if a manual device value changes.
This package contains only the five bridges in the installation matrix.
