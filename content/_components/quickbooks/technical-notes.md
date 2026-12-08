---
title: Quickbooks Technical Notes
layout: component
description: Technical notes for Quickbooks component.
icon: quickbooks.png
icontext: Quickbooks component
category: quickbooks
updatedDate: 2026-12-04
ComponentVersion: 1.1.0
---

## Changelog

### 1.1.0 (December 04, 2026)
* Added optional `Active Status` configuration field to the `Get New and Updated Objects Polling` Trigger:
  * `Active only` - retrieves only active records (default, existing behavior)
  * `Active and inactive` - retrieves both active and deactivated records
  * `Inactive only` - retrieves only deactivated records
  * Object types without an `Active` field are polled without the status filter and a warning is logged
* Migrated to Node.js 24
* Replaced `elasticio-node` messages with a local implementation
* Removed unused dependencies (`elasticio-node`, `elasticio-rest-node`, `sinon`, `better-npm-audit`)
* Migrated CI from CircleCI to GitHub Actions
* Updated dependencies to their latest versions

### 1.0.0 (September 17, 2024)
* Added `Get New and Updated Objects Polling` Trigger
* Added `Make Raw Request` Action
* Initial component release
