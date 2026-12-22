---
title: SAP Business One Technical Notes
layout: component
description: Technical Notes for the SAP Business One component.
icon: sap-business-one.png
icontext: SAP Business One component
category: sap-business-one
ComponentVersion: 1.1.0
updatedDate: 2026-12-21
---

## Changelog

### 1.1.0 (December 21, 2026)

* Added `Error Codes to emit as messages` (`ignoreErrorCodes`) field to `Make Raw Request` action
* Upgraded Node.js engine to `24.x`, removed `elasticio-node` and updated dependencies:
  * `@elastic.io/component-commons-library`: `3.2.1` -> `4.0.3`
  * `axios`: `1.7.7` -> `1.22.0`
  * `elasticio-sailor-nodejs`: `2.7.4` -> `2.7.9`
* Migrated CI/CD from CircleCI to GitHub Actions
* Fixed metadata schemas (`getMetaModel` output structure, `Make Raw Request` `responseBody`), added missing `Object Type` guards, circular type protection, and alphabetical dropdown sorting
* Fixed polling trigger (`Get New and Updated Objects Polling`) initial epoch-0 filter, debug-mode snapshot handling, and HTTP `404`-only lookup handling in `Lookup Object by Unique Criteria` and `Upsert Object`
* Improved `Client` error/login handling

### 1.0.0 (January 09, 2024)

* Added `Delete Object by Unique Criteria` action
* Added `Lookup Object by Unique Criteria` action
* Added `Lookup Objects (plural)` action
* Added `Make Raw Request` action
* Added `Upsert Object` action
* Added `Get New and Updated Objects Polling` trigger
* Initial component release