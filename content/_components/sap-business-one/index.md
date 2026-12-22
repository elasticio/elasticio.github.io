---
title: SAP Business One component
layout: component
section: ERP components
description: The SAP Business One component is designed to interact seamlessly with the SAP Business One Service Layer API
icon: sap-business-one.png
icontext: SAP Business One component
category: sap-business-one
ComponentVersion: 1.1.0
updatedDate: 2026-12-21
---

## Table of Contents

* [Description](#description)
* [Credentials](#credentials)
* [Actions](#actions)
  * [Delete Object by Unique Criteria](#delete-object-by-unique-criteria)
  * [Lookup Object by Unique Criteria](#lookup-object-by-unique-criteria)
  * [Lookup Objects (plural)](#lookup-objects-plural)
  * [Make Raw Request](#make-raw-request)
  * [Upsert Object](#upsert-object)
* [Triggers](#triggers)
  * [Get New and Updated Objects Polling](#get-new-and-updated-objects-polling)
* [Known Limitations](#known-limitations)

## Description

The SAP Business One component is designed to interact seamlessly with the [SAP Business One Service Layer API](https://help.sap.com/doc/056f69366b5345a386bb8149f1700c19/10.0/en-US/Service%20Layer%20API%20Reference.html).

This component has been tested with API version `v1` (OData version 3) and `v2` (OData version 4).

The component manages SAP Business One Service Layer session cookies automatically, refreshes sessions on `401` responses, and retries transient `429` and `5xx` responses with exponential backoff (up to 5 retries) with a 60-second request timeout.

## Credentials

The following fields are required for configuring component credentials:
* **Service Layer API** - (string, required): The full path to your SAP Business One Service Layer API, for example, `https://my-service-layer-server.com:55000/b1s/v2`.
* **Company DB** - (string, required): The name of the company database.
* **Username** - (string, required): Your username.
* **Password** - (string, required): Your password.
* **Skip SSL validation (Not recommended)** - (checkbox, optional): If checked, the component will bypass SSL certificate validation for the provided Service Layer API.

## Actions

### Delete Object by Unique Criteria

Deletes an object by the provided criteria. As criteria, it uses a set (one or more) of fields marked as `Key` in its OData metadata.

> **Please Note:** The component performs only a "Soft Delete" due to SAP restrictions. In most cases, the object will be marked as deleted rather than being actually removed.

#### Configuration Fields

* **Object Type** - (dropdown, required): An object type you want to delete. It is a dynamic field. The list of available objects is retrieved automatically from the OData metadata.

#### Input Metadata

Dynamically fetched input metadata. Only the fields designated as `Key` in the OData metadata are populated.

Example for `BusinessPartners`:
```json
{
  "CardCode": "C20000"
}
```

#### Output Metadata

* **key** - (string, required): Unique identifier of the deleted object (or the API response body if returned by SAP Business One).

Example output:
```json
{
  "key": "CardCode='C20000'"
}
```

### Lookup Object by Unique Criteria

Look up data by the provided criteria. As criteria, it uses a set (one or more) of fields marked as `Key` in its OData metadata.

#### Configuration Fields

* **Object Type** - (dropdown, required): An object type you want to look for. It is a dynamic field. The list of available objects is retrieved automatically from the OData metadata.
* **Fields in resulting object** - (multiselect dropdown, optional): Select the fields that will be included in the resulting object. Leave blank if you want to include all fields.
* **Include linked objects** - (multiselect dropdown, optional): You can select related objects that should be included in the resulting object.<br>**Note:** If you select any objects here, you are also required to select `Fields in resulting object`.
* **Allow zero results** - (checkbox, optional): When selected, if zero results are returned (HTTP 404), the empty object `{}` is emitted; otherwise an error is thrown.

#### Input Metadata

Dynamically fetched input metadata. Only the fields designated as `Key` in the OData metadata are populated.

Example for `BusinessPartners`:
```json
{
  "CardCode": "C20000"
}
```

#### Output Metadata

Dynamically fetched output metadata matching the selected `Object Type`.

Example output:
```json
{
  "CardCode": "C20000",
  "CardName": "Norm Thompson",
  "CardType": "cCustomer",
  "Phone1": "555-0100"
}
```

### Lookup Objects (plural)

Lookup a set of objects by a defined criteria list. Results can be emitted individually or as a page.

#### Configuration Fields

* **Object Type** - (dropdown, required): Object type to look up, e.g. `BusinessPartners`.
* **Emit Behavior** - (dropdown, optional): Defines the way result objects are emitted, either `Emit individually` (default) or `Emit page`.
* **Number of search terms** - (number, optional): Specify the number of search terms (positive integer `[1-99]` or `0`). Leave blank or enter `0` to look up all entities of the chosen type.
* **Expert Mode for Filter Expression** - (checkbox, optional, defaults to `false`): If checked, any OData filter expression can be entered in the input metadata field `Filter Expression`.
* **Page Size** - (number, optional, default and max `100`): Number of records to be fetched per API request. Please enter a positive integer only; the default and maximum value is `100`.
* **Fields in resulting object** - (multiselect dropdown, optional): Select the fields that will be included in the resulting object. Leave blank if you want to include all fields.
* **Include linked objects** - (multiselect dropdown, optional): You can select related objects that should be included in the resulting object.<br>**Note:** If you select any objects here, you are also required to select `Fields in resulting object`.

#### Input Metadata

If configuration field **Expert Mode for Filter Expression** is enabled:
* **Filter Expression** - (string, required): Any OData filter expression (without `$filter=`). For advanced users. Examples:
  * `startswith(CardName,'A') and CardType eq 'cCustomer'`
  * `DocType eq 'dDocument_Items'`

If configuration field **Expert Mode for Filter Expression** is disabled:
* Depends on configuration field **Number of search terms**. If set to `N` (`1..99`), `N` search terms and `N - 1` logical operators are generated; if set to `0` (or blank), no search terms are generated.
Each term contains the following fields:

  * **Field name** - (string, required): The name of the chosen entity's field. You must select one field from the allowed values list.
  * **Condition** - (string, required): The condition used to compare the selected field with the value. Available conditions:
    * `gt` - Greater than
    * `lt` - Less than
    * `eq` - Equal to
    * `ne` - Not equal to
    * `ge` - Greater than or equal to
    * `le` - Less than or equal to
    * `has` - Contains (in the context of membership or presence)
    * `in` - Belongs to a set or collection
    * `startswith` - Begins with
    * `endswith` - Ends with
    * `contains` - Includes or possesses within
  * **Field value** - (string, required): The value that the field must match according to the specified condition.
  * **Detect type** - (boolean, optional): When set to `true`, the component attempts to detect the value type and apply formatting such as wrapping strings in single quotes.

  Between search terms, there is a **Logical operator** to combine multiple terms. Available options:
    * `and`
    * `or`

  Example for `Number of search terms = 2`:
  ```json
  {
    "sTerm_1": {
      "fieldName": "CardCode",
      "condition": "startswith",
      "fieldValue": "C",
      "detectType": true
    },
    "link_1_2": "and",
    "sTerm_2": {
      "fieldName": "CardType",
      "condition": "eq",
      "fieldValue": "cCustomer",
      "detectType": true
    }
  }
  ```

#### Output Metadata
* For `Emit page` mode: An object with key `results` containing an array of matching objects:
  ```json
  {
    "results": [
      {
        "CardCode": "C20000",
        "CardName": "Norm Thompson",
        "CardType": "cCustomer"
      }
    ]
  }
  ```
* For `Emit individually` mode: Each matching object is emitted as the message body:
  ```json
  {
    "CardCode": "C20000",
    "CardName": "Norm Thompson",
    "CardType": "cCustomer"
  }
  ```

### Make Raw Request

This action executes a raw OData request against the SAP Business One Service Layer API.

#### Configuration Fields

* **Don't throw error on 404 Response** - (checkbox, optional): If enabled, `404` HTTP responses are not treated as errors. The default value is `false`.
* **Error Codes to emit as messages** - (string, optional): A comma-separated list of HTTP status codes or ranges (from `300` to `599`), for example `400` or `400, 402-404`. By default, this list is empty. When specified, the component emits a message containing `statusCode`, `headers`, and `responseBody` instead of throwing an error (or retrying `429`/`5xx` responses) upon receiving one of these status codes. Status code `401` continues to trigger automatic SAP Business One session re-login.

#### Input Metadata

* **Method** - (string, required): The HTTP verb to use for the request, one of `GET`, `POST`, `PUT`, `PATCH`, or `DELETE`.
* **Url** - (string, required): The path of the resource relative to the base URL provided in the credentials (`Service Layer API`).
* **Request Body** - (object, optional): The body of the request to be sent.

Example input:
```json
{
  "method": "GET",
  "url": "BusinessPartners('C20000')"
}
```

#### Output Metadata

* **Status Code** (`statusCode`) - (number, required): The HTTP status code of the response.
* **Response Body** (`responseBody`) - (object, optional): The body of the HTTP response.
* **HTTP headers** (`headers`) - (object, required): The HTTP headers included in the response.

Example output:
```json
{
  "statusCode": 200,
  "headers": {
    "content-type": "application/json;charset=utf-8"
  },
  "responseBody": {
    "CardCode": "C20000",
    "CardName": "Norm Thompson"
  }
}
```

Example emitted error output when **Error Codes to emit as messages** includes `400`:
```json
{
  "statusCode": 400,
  "headers": {
    "content-type": "application/json;charset=utf-8"
  },
  "responseBody": {
    "error": {
      "code": -5002,
      "message": {
        "lang": "en-us",
        "value": "Quantity falls into negative inventory"
      }
    }
  }
}
```

### Upsert Object

Updates (if record found) or creates a new object.

#### Configuration Fields

* **Object type** - (dropdown, required): The type of the object to upsert.
* **Throw error if not found** - (checkbox, optional): If a search value is provided and the object is not found, the component throws an error instead of creating a new object.

#### Input Metadata

* **Value to search in "{Field}"** - (string, optional): Key identifier value(s) of the object to look up and update, plus dynamically generated fields for the selected **Object type**.

Example input (`BusinessPartners`):
```json
{
  "valueToFindThisObject_'CardCode'": "C20000",
  "CardName": "Norm Thompson Updated",
  "Phone1": "555-0199"
}
```

#### Output Metadata

The result object from the upsert operation. It contains the created object in the case of creation, or the updated object / `{ "key": "..." }` if an existing object was updated and SAP Business One returned an empty response body.

## Triggers

### Get New and Updated Objects Polling

Retrieve new or updated objects based on a timestamp field.

#### Configuration Fields

* **Object Type** - (dropdown, required): The type of object to poll on, e.g. `BusinessPartners`.
* **Time stamp field to poll on** - (dropdown, required): Select an available date/time field pair that will be used to filter new or updated objects.
* **Emit Behavior** - (dropdown, optional): Indicates how objects are emitted: `Emit individually` (default) or `Emit page`.
* **Start Time** - (string, optional): The timestamp, in ISO 8601 UTC format (`YYYY-MM-DD[T]HH:MM:SS[Z]`), to start polling from (exclusive). If omitted, all existing objects are fetched on the initial run.
* **Size of Polling Page** - (number, optional, defaults to `100`, max `100`): Number of records to be fetched per API request.
* **Additional filter** - (string, optional): Additional OData filter expression, for example: `CardType eq 'cCustomer'`.
* **Fields in resulting object** - (multiselect dropdown, optional): Select the fields that will be included in the resulting object. Leave blank if you want to include all fields.
* **Include linked objects** - (multiselect dropdown, optional): You can select related objects that should be included in the resulting object.<br>**Note:** If you select any objects here, you are also required to select `Fields in resulting object`.

#### Input Metadata

None.

#### Output Metadata
* For `Emit page`: An object with key `results` that has an array of objects as its value:
  ```json
  {
    "results": [
      {
        "CardCode": "C20000",
        "CardName": "Norm Thompson",
        "CreateDate": "2024-06-01T00:00:00Z",
        "CreateTime": "14:22:10"
      }
    ]
  }
  ```
* For `Emit individually`: Each object fills the entire message body:
  ```json
  {
    "CardCode": "C20000",
    "CardName": "Norm Thompson",
    "CreateDate": "2024-06-01T00:00:00Z",
    "CreateTime": "14:22:10"
  }
  ```

## Known Limitations

1. The maximum response size from the SAP Business One Service Layer API is limited to 10 MB. If this limit is exceeded, you will receive a `maxContentLength size of 10485760 exceeded` error. This typically occurs when using large objects in the `Include linked objects` parameter. In such cases, consider reducing `Page Size` / `Size of Polling Page`.
2. HTTP requests use a 60-second timeout and automatically retry `429` and `5xx` responses up to 5 times with exponential backoff.