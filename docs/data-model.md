# CostCenter data model and class matrix for iTop 3.3

The [base XML](../br-costcenter/datamodel.br-costcenter.xml) defines one concrete class,
`CostCenter`, under `cmdbAbstractObject`. Its categories are `bizmodel`, `searchable` and
`structure`. The mapped table is `costcenter` with autoincrement key `id` and no final
class column specified. Use the iTop object ID for references. The example IDs below
come from the [sample catalog](cost-center-hierarchy.md).

## CostCenter fields, storage and validation

Stored fields use their technical names as primary column names. For the hierarchy,
iTop also maintains `parent_id_left` and `parent_id_right` as nested set boundaries.
Use the hierarchical key in OQL. Derived fields and
reverse sets have no separate value to supply at creation.

| Technical name | Type | Required and initial value | Meaning, allowed values and example |
| --- | --- | --- | --- |
| `code` | `AttributeString` | Required, initially empty | Business code such as `OPS`. Unique with `org_id`. No custom format rule. |
| `name` | `AttributeString` | Required, initially empty | Descriptive name such as `Operations`. May repeat. |
| `org_id` | `AttributeExternalKey` | Required, initially unset | Existing `Organization` ID, e.g. `20`. `DEL_MANUAL` protects the owner while referenced. |
| `org_name` | `AttributeExternalField` | Derived | Reads `Organization.name` via `org_id`, e.g. `North`. |
| `status` | `AttributeEnum` | Required, defaults to `active` | `active` or `inactive`. The latter marks the object obsolete. |
| `parent_id` | `AttributeHierarchicalKey` | Optional, unset for a root | Direct parent `CostCenter` ID, e.g. `100`. No cycles. Nullable `DEL_MANUAL`. |
| `parent_name` | `AttributeExternalField` | Derived, empty at root | Reads `CostCenter.name` via `parent_id`, e.g. `Shared services`. |
| `costcenters_list` | `AttributeLinkedSet` | No required children, initially empty | Direct `CostCenter` objects pointing here through `parent_id`. For 101 these include 102. |
| `functionalcis_list` | `AttributeLinkedSet` | No required CIs, initially empty | Direct `FunctionalCI` objects pointing here through `costcenter_id`, e.g. a server. |

The friendly name uses `code` then `name`, for example `OPS Operations`.
The blocking rule `code_org` compares only `code` and `org_id`. Changing the parent,
name or status does not release a code. Reconciliation lists `code`, `name`, `org_id`
and `org_name`. For an integration lookup use the unique pair, then write the resulting
ID. The derived name fields return the target's plain name, without the code.

## Catalog navigation, permissions and searches

**Catalogs → Cost Centers** is the `CostCenter` OQL menu node (rank 12,
`do_search=1`). It runs `SELECT CostCenter`. The class belongs to the `Configuration`
rights group. Check the user's profiles and allowed organizations for actual access.
English and German labels come from the module dictionaries. Dictionary entries
such as `parent_id_friendlyname` do not add stored fields.

| View | Items in the module |
| --- | --- |
| Details | `code`, `name`, `status`, `org_id`, `parent_id`, `costcenters_list`, `functionalcis_list` |
| Default search | `code`, `name`, `org_id` |
| Search and list | `code`, `name`, `status`, `org_id`, `parent_id` |

`status` is the state attribute with list display and active/inactive styling.
There is no CostCenter transition workflow. See [retirement and deletion](cost-center-hierarchy.md)
for changes to existing references.

## Which class defines each assignment field?

All assignment keys below are optional `AttributeExternalKey` fields targeting
`CostCenter`, initially unset (`0`), with same-named SQL columns, `DEL_MANUAL`,
`allow_target_creation=false` and a dependency on `org_id`. They share the
[organization filter](organization-filtering.md). A derived `AttributeExternalField`
reads `name` via the key on its row. For example, assigning ID 101 yields `Operations`.

| Defining class | Key to write | Derived field to read | Reverse set on CostCenter | Source |
| --- | --- | --- | --- | --- |
| `FunctionalCI` | `costcenter_id` | `costcenter_name` | `functionalcis_list` | Base |
| `Contact` | `costcenter_id` | None, join to `CostCenter` | None | Base |
| `Ticket` | `costcenter_id` | `costcenter_name` | None | Ticket bridge |
| `OrderRequestType` | `default_costcenter_id` | `default_costcenter_name` | None | Order request bridge |

A key holds one ID per object. Many objects can reference the same center.
These are direct links without an intermediate link class. The reverse sets reflect
those links. Contacts and tickets do not appear in the CI set. A type's default
and an order's actual assignment are separate values.

## Base class deltas and inherited fields

`_delta="define"` creates `CostCenter`. The following four classes use
`_delta="must_exist"`. Ranks describe additions to the host layout.

| Existing class | Fields and presentation changes |
| --- | --- |
| `FunctionalCI` | Defines the key and name. No base form or search change here. |
| `Contact` | Defines the key only. Adds it to search at 35. |
| `Person` | Inherits the Contact key. Details in `col:col1` / `fieldset:Person:info` at 35 and search at 35. |
| `Team` | Inherits the Contact key. Top-level details and search at 35. |

### Conditional CI forms and searches

Each class below uses `_delta="if_exists"`. When present it inherits
`costcenter_id` and `costcenter_name` from `FunctionalCI`. The module adds only
`costcenter_id` to details and search. Nested fieldsets below are under `col:col2`.
Other FunctionalCI descendants can inherit the fields even without explicit form changes.

| Provider | Classes | Detail location and rank | Search rank |
| --- | --- | --- | --- |
| `itop-endusers-devices` | `Phone`, `IPPhone` | Top level 105 | 105 |
| `itop-endusers-devices` | `MobilePhone` | Top level 125 | 125 |
| `itop-endusers-devices` | `Tablet`, `Peripheral` | Top level 95 | 95 |
| `itop-endusers-devices` | `PC`, `Printer` | `fieldset:ConfigMgmt:otherinfo` 5 | 95 |
| `itop-config-mgmt` | `Server`, `NetworkDevice` | `fieldset:Server:otherinfo` 5 | 95 |
| `itop-storage-mgmt` | `StorageSystem`, `SANSwitch` | `fieldset:ConfigMgmt:otherinfo` 5 | 95 |
| `itop-storage-mgmt` | `TapeLibrary`, `NAS` | `fieldset:Server:otherinfo` 5 | 95 |
| `itop-virtualization-mgmt` | `VirtualMachine` | `fieldset:Server:otherinfo` 15 | 95 |
| `itop-config-mgmt` | `Middleware`, `DBServer`, `WebServer`, `PCSoftware`, `OtherSoftware` | Top level 95 | 95 |
| `itop-config-mgmt` | `MiddlewareInstance`, `DatabaseSchema` | Top level 55 | 95 |
| `itop-config-mgmt` | `WebApplication` | Top level 65 | 95 |

The [bridge class matrix](integrations.md) covers the other 17 class deltas,
including all medical devices, inherited ticket fields and state flags.
See also the [iTop 3.3 class definitions](https://github.com/Combodo/iTop/tree/3.3.0/datamodels/2.x).
