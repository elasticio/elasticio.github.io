---
title: Rest API OAuth2 Client Credentials component Technical Notes
layout: component
description: Technical Notes for the Rest API OAuth2 Client Credentials component
icon: rest-api-client-credentials-auth-component.png
icontext: Rest API OAuth2 Client Credentials component
category: rest-api-client
updatedDate: 2026-12-22
ComponentVersion: 1.5.0
---

## Changelog

### 1.5.0 (December 22, 2026)

* Fixed request timeout handling in the `HTTP request` action so the default 60-second timeout and custom `Request timeout in sec` (`timeoutInSec`) values are applied directly without being overwritten to 15 seconds
* Updated Node.js engine to `24.x` and upgraded dependencies:
  * `@elastic.io/component-commons-library`: `3.2.2` -> `4.0.3`
  * `elasticio-sailor-nodejs`: `2.7.5` -> `2.7.9`
  * `axios`: `1.9.0` -> `1.22.0`
* Removed legacy `elasticio-node` dependency and replaced message creation with a local helper
* Migrated CI/CD from CircleCI to GitHub Actions and updated `.grype-ignore.yaml`

### 1.4.0 (May 21, 2025)

* Added a new `Response format` configuration field in the `HTTP request` action to support file downloads
* Updated Sailor version to `2.7.5`
* Updated component-commons-library version to `3.2.2`

### 1.3.1 (November 15, 2024)

* Update Sailor to `2.7.4` to fix the issue with the disappearing rebound indication

### 1.3.0 (November 07, 2024)

* Updated API request handling to use `axiosReqWithRetryOnServerError` from `component-commons-library`
* Added new option `Rebound Selected Codes` to configuration field `Error Tolerance` in `HTTP request` action
* Update Sailor version to `2.7.3`
* Update component-commons-library version to `3.2.1`

### 1.2.0 (June 03, 2024)

* Added `Maximum response size in bytes` configuration field to `HTTP request` action.

### 1.1.0 (December 29, 2023)

* Added `Request timeout` in sec configuration field to `HTTP request` action.
* Set default requests timeout to 60sec.
* Added more detailed logs for errors.

### 1.0.1 (October 31, 2023)

* Updated dependencies to the latest versions.
* Made REST client reusable.

### 1.0.0 (November 26, 2021)

* Added `HTTP request` action.
