# Cost center OQL cookbook for iTop 3.3

Use these queries in an iTop OQL query context with `br-costcenter` 3.3.0.
All examples passed syntax checks with the iTop 3.3 parser. No queries were
executed against an installed catalog. Results describe the [sample catalog](cost-center-hierarchy.md)
and assume read access and appropriate obsolete-object visibility. Substitute actual numeric object
IDs, including organization IDs. iTop uses `0` for an unset external key here.
Select objects by technical class name, without SQL table names or `SELECT *`.

Each recipe assumes the base module. For the named bridges, see the
[installation matrix](integrations.md). A presentation bridge can be useful for entering
data even when the inherited key alone suffices to query it.

## Which cost centers are in the catalog?

Base module required.

```oql
SELECT CostCenter
```

Returns visible CostCenter objects across owners with no status predicate. This is the catalog menu query.

## Which cost centers are active?

Base module required.

```oql
SELECT CostCenter WHERE status = 'active'
```

Matches the default status. A child has its own status even if its parent is inactive.

## Which cost centers are inactive?

Requires the base module and visibility of obsolete objects.

```oql
SELECT CostCenter WHERE status = 'inactive'
```

Returns retired records such as 103. A context hiding obsolete objects may return none.

## Which record has code OPS at North?

Requires the base module. Replace 20 with the ID of North in your installation.

```oql
SELECT CostCenter WHERE code = 'OPS' AND org_id = 20
```

Matches at most one record, 101. The same code at organization 30 is a different cost center.

## Which cost centers are roots?

Base module required.

```oql
SELECT CostCenter WHERE parent_id = 0
```

Returns records with no parent, including 100 and 200. This says nothing about the owner's position in the organization tree.

## Which cost centers are immediate children of 100?

Base module required.

```oql
SELECT CostCenter WHERE parent_id = 100
```

Matches the direct children listed in `costcenters_list` on 100. Only 101 qualifies.

## Which cost centers descend from 100 at any depth?

Base module required.

```oql
SELECT cc FROM CostCenter AS cc
JOIN CostCenter AS ancestor ON cc.parent_id BELOW STRICT ancestor.id
WHERE ancestor.id = 100
```

Traverses the hierarchical key to find 101, 102 and, when visible, 103. Strict traversal omits 100 itself.

## Which cost centers belong to North itself?

Requires the base module. Replace 20 with the ID of North in your installation.

```oql
SELECT CostCenter WHERE org_id = 20
```

Returns only North-owned records, including 101 and 102. Ownership uses the direct external key.

## Which CIs are assigned directly to 101?

Base module required.

```oql
SELECT FunctionalCI WHERE costcenter_id = 101
```

Matches CIs listed in `functionalcis_list` on 101. A CI on 102 is outside this set.

## Which CIs have no cost center?

Base module required.

```oql
SELECT FunctionalCI WHERE costcenter_id = 0
```

Finds unset external keys across FunctionalCI subclasses, including classes without a form change.

## Which CIs still reference inactive cost centers?

Requires the base module. Check visibility of the selected CIs, including obsolete CIs if needed.

```oql
SELECT ci FROM FunctionalCI AS ci
JOIN CostCenter AS cc ON ci.costcenter_id = cc.id
WHERE cc.status = 'inactive'
```

Returns CIs with a direct link to a retired center such as 103. The query selects CIs, so the joined center can be inactive even when obsolete CIs are hidden. Unassigned
CIs have no matching target. Review these links before removing a center.

## Which persons are assigned to 101?

Base module required.

```oql
SELECT Person WHERE costcenter_id = 101
```

Returns people whose inherited Contact key points to 101. Team membership is irrelevant.

## Which teams are assigned to 101?

Base module required.

```oql
SELECT Team WHERE costcenter_id = 101
```

Returns teams linked through Contact, independently of individual members.

## Which servers use 101?

Requires the base module and `Server` from its `itop-config-mgmt` dependency.

```oql
SELECT Server WHERE costcenter_id = 101
```

Limits the inherited FunctionalCI key test to Server objects and subclasses.

## Which PCs use 101?

Requires the base module and `PC` from `itop-endusers-devices`.

```oql
SELECT PC WHERE costcenter_id = 101
```

Finds PCs assigned through FunctionalCI, even when their users have different assignments.

## Which cost centers pass the organization filter for North?

Requires the base module. Replace 20 with the ID of North in your installation.

```oql
SELECT cc FROM CostCenter AS cc
JOIN Organization AS root ON cc.org_id = root.id
JOIN Organization AS child ON child.parent_id BELOW root.id
WHERE child.id = 20
```

North is the child alias. Owners may be North or Group, including 100 and 101. This tests organization scope alone.

## Which tickets use 101?

Ticket bridge and `itop-tickets` required.

```oql
SELECT Ticket WHERE costcenter_id = 101
```

Returns directly assigned tickets across ticket subclasses. The caller's cost center has no effect.

## Which projects use 101?

Requires `combodo-pmp-light` and the ticket bridge. The project bridge adds the budget form item and closed-state rule.

```oql
SELECT Project WHERE costcenter_id = 101
```

Returns matching projects, including visible closed ones. The read-only flag does not filter results.

## Which CIs use 100 or any of its descendants?

Base module required.

```oql
SELECT ci FROM FunctionalCI AS ci
JOIN CostCenter AS cc ON ci.costcenter_id = cc.id
JOIN CostCenter AS ancestor ON cc.parent_id BELOW ancestor.id
WHERE ancestor.id = 100
```

Includes visible CIs on 100, 101, 102 and 103. Joining a retired center does not by itself exclude the CI. This report does not change assignments.

## What is the cost center name for a given contact?

Requires the base module. Replace 501 with the ID of a person or team.

```oql
SELECT cc FROM CostCenter AS cc
JOIN Contact AS c ON c.costcenter_id = cc.id
WHERE c.id = 501
```

Read `name` on the returned CostCenter. For a person assigned to 101 this
is `Operations`. An unassigned contact returns no center. Check visibility
before interpreting an empty result.

## Which contacts use a center named Operations owned by North?

Base module required.

```oql
SELECT c FROM Contact AS c
JOIN CostCenter AS cc ON c.costcenter_id = cc.id
WHERE cc.name = 'Operations' AND cc.org_id = 20
```

Joins through the Contact key to read the target name. Several centers can share a name.

## Which resolved user requests reference 101?

Requires `itop-request-mgmt-itil` and the ticket bridge for this ITIL example. The ITIL bridge adds the form and state flag.

```oql
SELECT UserRequest WHERE costcenter_id = 101 AND status = 'resolved'
```

Finds requests in the state where the bridge marks the inherited field read-only.

## Which order types default to 101?

Order request and ticket bridges with `br-orderrequest` required.

```oql
SELECT OrderRequestType WHERE default_costcenter_id = 101
```

Returns types with this default. Actual requests can have a different assignment.

## Which orders actually use 101?

Requires `br-orderrequest` and the ticket bridge. The order bridge adds form changes and type defaults.

```oql
SELECT OrderRequest WHERE costcenter_id = 101
```

Checks the current Ticket key on orders, regardless of type defaults.

## Which medical devices use 101?

Requires `br-medicaldevice` and the base module. Add the medical device bridge for the documented forms.

```oql
SELECT MedicalDevice WHERE costcenter_id = 101
```

Finds matching devices via FunctionalCI. Only the device class and inherited key are needed for the query itself.
