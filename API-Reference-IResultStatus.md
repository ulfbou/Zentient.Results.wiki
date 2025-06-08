# API Reference: IResultStatus

This document provides a detailed reference for `IResultStatus`, a core interface within the Zentient.Results library.

---

## 1. IResultStatus

### 1.1. Overview

* **Namespace:** `Zentient.Results`
* **Type:** `Interface`
* **Summary:** Defines the contract for a high-level status associated with an operation's outcome. It provides a numerical code and a human-readable description, allowing for consistent and extensible status reporting within the `IResult` and `IResult<T>` types.

### 1.2. Design Philosophy / Rationale

`IResultStatus` decouples the specific meaning of an operation's outcome from the core `Result` types. This separation allows `Result` and `Result<T>` to remain generic, while providing a flexible mechanism to convey diverse statuses, such as HTTP status codes (e.g., 200 OK, 404 Not Found) or custom, domain-specific states (e.g., "OrderPartiallyFulfilled"). Its interface nature enables extensibility, allowing developers to define their own status implementations if needed.

### 1.3. Inheritance / Implementation

* **Implemented by:** `ResultStatus`

---

## 2. Properties

### 2.1. `Code`

* **Type:** `int`
* **Summary:** Gets the numerical code representing the status of the operation.
* **Behavior:** For HTTP-aligned statuses, this typically corresponds to an HTTP status code (e.g., 200, 400, 500). For custom statuses, it can be any integer value defined by the implementor.
* **Remarks:** Used internally by `IResult` to determine `IsSuccess` or `IsFailure` (codes in the 2xx range are generally considered successful).

### 2.2. `Description`

* **Type:** `string`
* **Summary:** Gets a human-readable description of the status.
* **Behavior:** Provides a concise text representation of the `Code`, offering more context than just the number.
* **Remarks:** Examples include "OK", "Bad Request", "Not Found", or custom descriptions like "Item Already Exists".

---

## 7. Remarks / Additional Notes

* **Semantic Meaning:** `IResultStatus` provides a crucial layer of semantic meaning to operation outcomes. While `ErrorInfo` offers granular details about *why* something failed, `IResultStatus` tells you *what kind* of outcome occurred at a higher level.
* **Extensibility:** By being an interface, `IResultStatus` supports the creation of custom status types beyond those predefined in `ResultStatuses`, catering to unique application domain requirements.
* **Consistency:** Its presence in all `IResult` types ensures a consistent way to check the top-level outcome, making error handling and API response generation more uniform.

---

**Last Updated:** 2025-06-08 **Version:** 0.3.0
