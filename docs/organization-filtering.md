# Assign cost centers and check organization filters in iTop 3.3

## Assign an existing cost center to a CI, person or team

With `br-costcenter` installed, create the catalog entry first. Edit the
object, choose its organization, then set **Cost center** and save.
Inline creation through this field is disabled. To change an existing CI's
assignment, edit the CI itself. The **CIs** tab on a cost center uses
`add_only` for creating a new linked CI.

For example, set a North server, a North person and a North team to
[Operations (101)](cost-center-hierarchy.md). Search each class by
**Cost center**. Only the server should appear in the center's
`functionalcis_list`. Person and Team each inherit the optional key from
`Contact`. The module does not copy values between contacts, team members
and their equipment. To remove an assignment, clear the key on the object
where editable. [Order requests](integrations.md) can refill a blank value.

## Why the picker offers ancestor organizations

The XML filter below is shared by `FunctionalCI.costcenter_id`,
`Contact.costcenter_id`, the ticket bridge's `Ticket.costcenter_id` and
the order bridge's `OrderRequestType.default_costcenter_id`. Each depends
on `org_id`. The parameter needs a current object. For a standalone
query replace `:this->org_id` with a numeric organization ID.

```oql
SELECT cc FROM CostCenter AS cc
JOIN Organization AS root ON cc.org_id = root.id
JOIN Organization AS child ON child.parent_id BELOW root.id
WHERE child.id = :this->org_id
```

1. `root` is the candidate cost center's owner. It can be any node in the tree.
2. `child.parent_id BELOW root.id` includes that organization itself and all
   its descendants. `BELOW STRICT` would remove the owner itself.
3. `child.id` is fixed to the assigning object's organization. Working back
   from this node leaves its own organization and its ancestors as owners.
   The query never follows `CostCenter.parent_id`.

See [iTop hierarchy examples](https://www.itophub.io/wiki/page?id=3_3_0:oql:oql_examples#with_or_without_strict)
and the [numeric OQL recipe](oql-examples.md).

## Organization eligibility matrix for North

In the [sample catalog](cost-center-hierarchy.md) the object belongs to North (20),
under Group (10). South (30) is a sibling. Lab (21) is a child of North.

| Candidate or context | Passes the organization predicate? | Reason |
| --- | --- | --- |
| Own organization, 101 or 102 | Yes | North is included below itself. |
| Parent organization, 100 | Yes | North is below Group. The same applies to higher ancestors. |
| Child organization, 104 | No | North is above Lab. |
| Sibling organization, 200 | No | North is outside South's subtree. |
| Independent organization, 300 | No | Partner is in another tree. |
| Inactive center, 103 | Yes for North | No status clause. Obsolescence filtering normally hides it. |
| Object without an organization | No match when bound to 0 | No Organization has ID 0. An unavailable parameter is a different case. |

## Diagnose missing choices and enforce requirements

- **Empty or unexpected list.** Set the object's organization first and recheck
  the choice after changing it. An unresolved query parameter can cause iTop to
  fall back to an unfiltered value set. A bound `0` has the behavior above.
- **Retired record missing.** Check obsolete-object visibility and the owner's
  visibility. Existing assignments can remain even when a new picker hides them.
- **Field missing.** Check the [class matrix](data-model.md), selected modules
  and effective form. A field can exist without a corresponding presentation item.
- **Import or API requirement.** Standard external key checks validate the target's
  existence. This extension supplies no separate write rule enforcing the picker
  predicate. Validate the owner path and desired status explicitly in your
  integration if required. Test direct writes as well as form selection.
- **Access requirement.** Use profiles, class rights and allowed organizations
  to evaluate authorization. A filtered choice list alone cannot establish
  tenant isolation.

See iTop 3.3 [external key fallback](https://github.com/Combodo/iTop/blob/3.3.0/sources/Core/AttributeDefinition/AttributeExternalKey.php#L159-L166),
[value sets](https://github.com/Combodo/iTop/blob/3.3.0/core/valuesetdef.class.inc.php)
and [object validation](https://github.com/Combodo/iTop/blob/3.3.0/core/dbobject.class.php#L1957-L1988).
