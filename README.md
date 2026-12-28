# iTop BR Cost Center

[![GPL-3.0 license](https://img.shields.io/github/license/rudnerbjoern/iTop-br-costcenter)](LICENSE)
[Download from GitHub Releases](https://github.com/rudnerbjoern/iTop-br-costcenter/releases)

Create an organization-specific cost center catalog in iTop and assign its entries
to configuration items (CIs), persons, and teams. Open a cost center to see the
CIs assigned directly to it and its immediate child cost centers.

## What you can do

- **Build a cost center hierarchy.** Give each cost center a code, a name, and an
  owner organization. Add a parent when it belongs under another cost center.
  Codes are unique within each organization.
- **Find CIs by cost center.** Assign cost centers on supported CI forms and filter
  searches by cost center. The organization filter admits the CI's own
  organization and its ancestors.
- **Assign cost centers to contacts.** Set the **Cost center** field on person
  and team forms. The field is also available in contact, person, and team searches.
- **Track active and inactive entries.** New cost centers are active by default.
  Set a cost center to inactive when it is retired.

## Compatibility

| iTop version   | Which version to use                              |
| -------------- | ------------------------------------------------- |
| 3.3.0 or later | Version 3.3.0                                     |
| 3.2.x          | The [itop/3.2 branch][itop-32] or a 3.2.x release |
| 2.7 or 3.1     | The [itop/2.7 branch][itop-27]                    |

The base module uses iTop Configuration Management. The optional integrations
also require their corresponding iTop module or extension.

## Install and verify version 3.3.0

For other versions, follow the instructions on the matching branch above.

1. Download the 3.3.0 ZIP from
   [GitHub Releases](https://github.com/rudnerbjoern/iTop-br-costcenter/releases).
2. Download the matching `.sha256` file into the same directory. With
   `sha256sum`, verify the ZIP before extraction. For 3.3.0, expect the archive
   name followed by `OK` from this command.

   ```sh
   sha256sum --check br-costcenter-v3.3.0.zip.sha256
   ```

3. Extract the package into the `extensions/` directory of your iTop installation.
   The descriptor should be at `extensions/br-costcenter/extension.xml`.
4. Run iTop Setup and select **Datamodel: Cost Center**.
5. In the iTop back office, open **Catalogs → Cost Centers**. Create a cost center,
   then assign it using the **Cost center** field on a supported CI form.

The interface labels are available in English and German. To check the installation,
assign a CI in the same organization, save, then reopen the cost center and check
the **CIs** tab. If Setup cannot find the extension, check for a second wrapper
directory and verify `itop-config-mgmt/3.3.0` and the [hard dependencies of the bridges](docs/integrations.md).

## Documentation for iTop 3.3

| Task | Guide |
| --- | --- |
| Create, move or retire cost centers | [Hierarchy and sample catalog](docs/cost-center-hierarchy.md) |
| Assign a CI or contact and diagnose missing choices | [Organization filtering](docs/organization-filtering.md) |
| Identify field owners, validation rules and supported forms | [Data model and class matrix](docs/data-model.md) |
| Choose modules and check state restrictions | [Bridge compatibility and order defaults](docs/integrations.md) |
| Find direct assignments or report across a subtree | [OQL cookbook](docs/oql-examples.md) |
| Extend a class or reuse inherited fields | [Extension development](docs/extension-development.md) |

## Optional integrations

The bundle includes five bridges. iTop Setup uses the installed modules and
their dependencies to determine which bridges apply.

- **iTop Tickets Management** adds cost center fields to tickets.
- **ITIL User Request Management** exposes the field on user request forms and
  makes it read-only in the resolved state.
- **Project Management Light** exposes the field on projects.
- **Medical Devices** exposes the field on supported medical device forms.
- **Order Requests** supports a default cost center per request type. Changing
  to an existing type can replace or clear a manual assignment.

## Development and license

See the [test instructions](tests/README.md) for local validation and the
[release instructions](scripts/README.md) for packaging.

Licensed under the [GNU General Public License v3.0](LICENSE).
Copyright (c) 2024-2026 Björn Rudner.

[itop-32]: https://github.com/rudnerbjoern/iTop-br-costcenter/tree/itop/3.2
[itop-27]: https://github.com/rudnerbjoern/iTop-br-costcenter/tree/itop/2.7
