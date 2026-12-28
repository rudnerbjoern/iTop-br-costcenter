# Build and maintain a CostCenter hierarchy in iTop 3.3

## Create a root, a child and a grandchild

Install `br-costcenter` 3.3.0 using the [setup instructions](../README.md).
Use an account that can create cost centers and read their organizations.
Suppose Group (10) owns two subsidiaries, North (20) and South (30).
Lab (21) reports to North. Partner (40) is independent.

1. Open **Catalogs → Cost Centers** and create **Shared services**. Enter
   code `SHARED`, select **Group** as owner, leave **Parent** empty and save.
2. Create **Operations** with code `OPS` for **North**. Select **Shared services**
   as parent. Save and reopen the parent to check the direct child.
3. Create **Diagnostics** under North's **Operations**. Give it its own code and
   owner. Repeat for the other rows in the example. IDs here illustrate the IDs
   assigned by iTop. Use your actual IDs in [OQL queries](oql-examples.md).

| ID | Code | Name | Owner organization | Parent ID | Status |
| --- | --- | --- | --- | --- | --- |
| 100 | SHARED | Shared services | Group (10) | None | active |
| 101 | OPS | Operations | North (20) | 100 | active |
| 102 | DIAG | Diagnostics | North (20) | 101 | active |
| 103 | OLD | Legacy lab | North (20) | 101 | inactive |
| 104 | LAB | Instruments | Lab (21) | None | active |
| 200 | OPS | Operations | South (30) | None | active |
| 300 | EXT | Contract services | Partner (40) | None | active |

North and South can both use `OPS`. A second `OPS` in North fails the blocking
`code_org` rule, even at another level or with a different name. Retiring 101
would still reserve that code in North.

## Direct children, descendants and independent trees

`CostCenter.parent_id` is an optional `AttributeHierarchicalKey` back to
`CostCenter`. Each center has at most one parent. `costcenters_list` reverses the
key one level. The English tab is labeled **Childs**. On 100 it contains 101.
Records 102 and 103 are indirect descendants of 100. Traverse the tree with
`BELOW STRICT` to report all descendants, subject to visibility.

`Organization.parent_id` is a separate hierarchy. North's 101 can point to
Group's 100 because the cost center parent field has no organization filter or
same-owner rule. Lab has an organizational parent yet 104 is a cost center root.
Changing either tree does not synchronize the other. The owner, code, status
and assignments are independent on each record. A server assigned to 102
does not appear in the direct CI list of 101 or 100.

## Move a subtree or change its owner

Edit **Parent** on 101 and choose another visible center outside its subtree,
or clear it to make 101 a root. Children 102 and 103 stay attached to 101.
iTop excludes the current center and its descendants as parents to prevent cycles.
The extension adds no move workflow. Changing the owner is a separate edit.
Moving 101 to owner South with code `OPS` would collide with 200.
Review [assignment choices](organization-filtering.md) after an ownership or
organization change. There is no bulk reassignment rule.

## Retire or delete a cost center

Set **Status** to **Inactive** to keep a retired record and its existing links.
iTop treats it as obsolete. Check **Show Obsolete Data** when searching for it.
The extension neither deactivates children nor clears assignments on retirement.

Before deletion inspect direct children, CIs, contacts, tickets and order type
defaults. Review iTop's proposed updates. `DEL_MANUAL` has different effects
depending on whether an inbound reference can be cleared.

- `CostCenter.org_id` is mandatory. A referenced organization cannot simply be
  deleted while its cost centers still require it. Resolve those references first.
- `parent_id` is nullable. On deletion of 101, iTop's standard deletion plan
  clears the parent keys of 102 and 103. They become roots. They do not move
  to 100. Deeper children keep their own direct parents.
- Nullable `costcenter_id` and `default_costcenter_id` references are scheduled
  for reset too. The referring objects survive. Updates must pass iTop's
  permissions and consistency checks. Other modules or callbacks can affect
  the final result, including [order defaults](integrations.md).

See iTop 3.3 [deletion planning](https://github.com/Combodo/iTop/blob/3.3.0/core/dbobject.class.php#L5179-L5201)
and [hierarchical key validation](https://github.com/Combodo/iTop/blob/3.3.0/sources/Core/AttributeDefinition/AttributeHierarchicalKey.php#L169-L182).
