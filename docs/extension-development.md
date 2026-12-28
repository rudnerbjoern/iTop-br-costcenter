# Integrate br-costcenter into an iTop 3.3 extension

## Decide whether to define a relationship

Inspect the compiled target class and its ancestors first. Identify the business
relationship and use the [field ownership matrix](data-model.md).

- A FunctionalCI descendant already has `costcenter_id` and `costcenter_name`.
  A Contact descendant has only `costcenter_id`. For a name lookup join the
  key to `CostCenter.id`. A derived field can also follow an inherited key.
- A Ticket descendant needs `br-costcenter-bridge-for-itop-tickets/3.3.0` to
  inherit both attributes. Require that module in any bridge using those fields.
- For an inherited assignment missing from a form, add `item` elements to
  `presentation/details` and `presentation/search`. Check the existing item
  IDs and fieldset path first. A dictionary label cannot define an attribute.
- Define another key only for a genuinely independent relationship. The
  [order type default](integrations.md) is distinct from the ticket assignment.

## Create a separate bridge module

The following example adds an optional **Funding cost center** to a team that
already has its normal cost center. The funding center can differ from the
operational one. These example fields are local to the example module.
The module requires the base and Configuration Management and follows the
[existing registration pattern](../br-costcenter-bridge-for-itop-tickets/module.br-costcenter-bridge-for-itop-tickets.php).

Place `module.example-team-funding.php` and `datamodel.example-team-funding.xml`
in an `example-team-funding/` module directory under iTop's `extensions/`.
Use a separate installation for evaluating your changes.

```php
<?php

SetupWebPage::AddModule(
    __FILE__,
    'example-team-funding/1.0.0',
    array(
        'label' => 'Team funding cost center',
        'category' => 'business',
        'dependencies' => array(
            'itop-config-mgmt/3.3.0',
            'br-costcenter/3.3.0',
        ),
        'mandatory' => false,
        'visible' => true,
        'auto_select' => 'SetupInfo::ModuleIsSelected("br-costcenter") && SetupInfo::ModuleIsSelected("itop-config-mgmt")',
        'datamodel' => array(),
        'webservice' => array(),
        'dictionary' => array(),
        'data.struct' => array(),
        'data.sample' => array(),
        'doc.manual_setup' => '',
        'doc.more_information' => '',
        'settings' => array(),
    )
);
```

### Add the external key, external field, details item and search filter

Save the following as `datamodel.example-team-funding.xml`. `Team` inherits
`org_id`. Declare that dependency so that changing the team organization can
refresh the funding choices. The [filter](organization-filtering.md) admits
the team's own organization and its ancestors. The external field derives
the plain name and needs no SQL column.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<itop_design version="3.3" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <classes>
        <class id="Team" _delta="must_exist">
            <fields>
                <field id="funding_costcenter_id" xsi:type="AttributeExternalKey" _delta="define">
                    <sql>funding_costcenter_id</sql>
                    <target_class>CostCenter</target_class>
                    <is_null_allowed>true</is_null_allowed>
                    <on_target_delete>DEL_MANUAL</on_target_delete>
                    <allow_target_creation>false</allow_target_creation>
                    <dependencies>
                        <attribute id="org_id" />
                    </dependencies>
                    <filter><![CDATA[SELECT cc FROM CostCenter AS cc JOIN Organization AS root ON cc.org_id=root.id JOIN Organization AS child ON child.parent_id BELOW root.id WHERE child.id= :this->org_id]]></filter>
                </field>
                <field id="funding_costcenter_name" xsi:type="AttributeExternalField" _delta="define">
                    <extkey_attcode>funding_costcenter_id</extkey_attcode>
                    <target_attcode>name</target_attcode>
                </field>
            </fields>
            <presentation>
                <details>
                    <items>
                        <item id="funding_costcenter_id" _delta="define">
                            <rank>36</rank>
                        </item>
                    </items>
                </details>
                <search>
                    <items>
                        <item id="funding_costcenter_id" _delta="define">
                            <rank>36</rank>
                        </item>
                    </items>
                </search>
            </presentation>
        </class>
    </classes>
</itop_design>
```

### Label the Team fields

Place this file at `dictionaries/en.dict.example-team-funding.php` inside the
module. Add corresponding entries for the other interface languages you support.

```php
<?php

Dict::Add('EN US', 'English', 'English', array(
    'Class:Team/Attribute:funding_costcenter_id' => 'Funding cost center',
    'Class:Team/Attribute:funding_costcenter_name' => 'Funding cost center name',
));
```

Run Setup with the dependencies and example module selected. Inspect the
compiled Team fields. Create the [sample catalog](cost-center-hierarchy.md) or
substitute your actual IDs before testing. For a North team, keep `costcenter_id` at 101, set
`funding_costcenter_id` to 100 and save. Expect `funding_costcenter_name`
to read `Shared services` and the search item to find the team by 100.
Clearing the optional funding key should leave 101 intact. The example is
syntax and schema checked only. Verify compilation and behavior in your target installation.

## Reuse a key on a new CI form

For your own FunctionalCI subclass with a custom layout, omit the example
`fields` section entirely. Target your existing class, and use `costcenter_id`
in both item positions. Place the details item inside an existing column and
fieldset if the host uses them. Compare the complete
[medical device example](../br-costcenter-bridge-for-br-medicaldevice/datamodel.br-costcenter-bridge-for-br-medicaldevice.xml).
Do not add another item where the base or a bridge already contributes one.

## Keep a partner extension optional

Keep partner-specific XML and callbacks out of the base module. When a bridge
needs a partner, make its selection conditional on both module IDs with
`SetupInfo::ModuleIsSelected`. Declare actual dependency versions separately.
A hard dependency on a missing provider can prevent discovery of a bundled
extension. For the alternative dependency pattern and its version limits see
the [compatibility matrix](integrations.md) and
[project descriptor](../br-costcenter-bridge-for-combodo-pmp-light/module.br-costcenter-bridge-for-combodo-pmp-light.php).

Use `_delta="if_exists"` to skip a layout change when the host class is absent.
Use `must_exist` for indispensable targets and `define` for new leaves.
Check Setup with and without the optional partner, then inspect concrete
subclass forms, searches, write permissions and state restrictions.
See the [iTop XML customization guide](https://www.itophub.io/wiki/page?id=3_3_0:customization:insert-xml).
