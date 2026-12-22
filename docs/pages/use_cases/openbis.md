---
page_id: openbis
title: openBIS
description: openBIS exchanges research object metadata and schemas using the RO-Crate Interoperability Profile.
url: https://openbis.ch/
domains: []
tasks: [data_handling, manage_data]
roles: [data_steward, repository_manager, researcher]
---

[openBIS](https://openbis.ch/) is a research data management platform that combines an electronic lab notebook with tools for organising data and inventory.

## RO-Crate in openBIS

With the [openBIS RO-Crate server](https://openbis.readthedocs.io/en/7.x/system-documentation/configuration/ro-crate-server/index.html), teams can exchange selected research objects along with their schemas and semantic annotations. The integration uses the [RO-Crate Interoperability Profile](https://github.com/researchobjectschema/ro-crate-interoperability-profile/blob/main/0.2.x/spec.md).

A data steward can export a JSON-LD manifest to inspect the metadata on its own, or choose a ZIP crate to exchange the package. Before importing a compatible crate, the server can check its internal consistency and report missing required properties, unexpected value types, or missing references. See the [openBIS 7 RO-Crate documentation](https://openbis.readthedocs.io/en/7.x/software-developer-documentation/apis/ro-crate-api.html) for the supported export, validation and import operations.

This integration uses the Interoperability Profile, not the separate [ELN archive format](eln). Check which profile the receiving tool supports before choosing a format.
