# API Reference: IResult

This document provides a detailed reference for `IResult`, a core interface within the Zentient.Results library.

---

## 1. IResult

### 1.1. Overview
* **Namespace:** `Zentient.Results`
* **Type:** `Interface`
* **Summary:** Defines the fundamental contract for the outcome of any operation in Zentient.Results. It provides properties to unequivocally determine if an operation succeeded or failed, and to access associated messages, errors, and status information, irrespective of whether a value was returned.

### 1.2. Design Philosophy / Rationale
`IResult` serves as the base contract for both the non-generic `Result` and the generic `IResult<T>`. Its design ensures a consistent and explicit way to communicate the success or failure of an operation across all layers of an application. By defining common properties for inspecting the outcome, it enables polymorphic handling of results, simplifying client code that needs to react to an operation's completion, regardless of the specific data it might carry.

### 1.3. Inheritance / Implementation
* **Implemented by:** `Result`, `IResult<T>` (which itself is implemented by `Result<T>`)

---

## 2. Properties

### 2.1. `IsSuccess`
* **Type:** `bool`
* **Summary:** Gets a value indicating whether the operation represented by this result was successful.
* **Behavior:** Returns `true` if the `Status.Code` is in the 2xx range (inclusive of 200 and exclusive of 300) **AND** there are no associated `Errors`. Otherwise, returns `false`.

### 2.2. `IsFailure`
* **Type:** `bool`
* **Summary:** Gets a value indicating whether the operation represented by this result failed.
* **Behavior:** Returns `true` if the `Status.Code` is outside the 2xx range **OR** there are one or more `Errors`. It is the logical negation of `IsSuccess`.

### 2.3. `Errors`
* **Type:** `IReadOnlyList<ErrorInfo>`
* **Summary:** Gets a read-only list of structured error information associated with a failed result.
* **Behavior:** If `IsFailure` is `true`, this collection will contain one or more `ErrorInfo` objects providing details about why the operation failed. If `IsSuccess` is `true`, this collection will be empty.
* **Remarks:** Provides a comprehensive set of error details, supporting multiple errors for scenarios like validation failures.

### 2.4. `Messages`
* **Type:** `IReadOnlyList<string>`
* **Summary:** Gets a read-only list of informational messages associated with the result.
* **Behavior:** This collection can contain messages for both successful and failed results, providing additional context that is not necessarily an error (e.g., "User created successfully with warning").

### 2.5. `Error`
* **Type:** `string?`
* **Summary:** Gets the message of the first `ErrorInfo` in the `Errors` collection, or `null` if there are no errors.
* **Behavior:** Provides a convenient way to access a single, primary error message for display or logging, without needing to iterate through the `Errors` collection.
* **Remarks:** This property is lazily evaluated for performance optimization.

### 2.6. `Status`
* **Type:** `IResultStatus`
* **Summary:** Gets the high-level status of the operation, typically reflecting an HTTP status code or a custom domain-specific code and description.
* **Behavior:** Provides an abstract representation of the operation's outcome code and its descriptive text. Used internally to determine `IsSuccess` or `IsFailure`.

---

## 7. Remarks / Additional Notes

* **Unified Outcome Reporting:** `IResult` standardizes how the outcome of any operation is conveyed, separating the result from the need for exceptions for expected failures.
* **Read-Only Access:** All properties expose read-only collections or immutable types, ensuring the integrity and predictability of the result once it has been created.
* **Polymorphic Handling:** Due to its interface nature, methods can accept or return `IResult`, allowing for flexible design that can handle both generic and type-specific results (`IResult<T>`) uniformly.

---

**Last Updated:** 2025-06-08 **Version:** 0.3.0
