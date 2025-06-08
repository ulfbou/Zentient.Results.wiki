# API Reference: ErrorCategory

This document provides a detailed reference for `ErrorCategory`, a core enum within the Zentient.Results library.

---

## 1. ErrorCategory

### 1.1. Overview

* **Namespace:** `Zentient.Results`
* **Type:** `enum`
* **Summary:** Defines a set of predefined classifications for different types of errors or failures that can occur within an application. It provides a high-level, machine-readable category for an `ErrorInfo` instance, aiding in consistent error handling and reporting.

### 1.2. Design Philosophy / Rationale

`ErrorCategory` offers a structured way to categorize errors beyond simple numerical codes. This allows for more generic and robust error handling logic, where applications can react to broad categories of issues (e.g., any validation error, any not found error) rather than needing to inspect specific error codes. The inclusion of `[EnumMember(Value = "...")]` attributes ensures consistent string serialization of these categories, which is important for API compatibility and logging.

---

## 2. Fields

### 2.1. `None`

* **Value:** `0`
* **Summary:** Represents the absence of a specific error category. Typically used as a default or for scenarios where categorization is not applicable.
* **Enum Member Value:** `"none"`

### 2.2. `General`

* **Summary:** Indicates a general, uncategorized error. Use this when a more specific category does not fit the nature of the error.
* **Enum Member Value:** `"general"`

### 2.3. `Validation`

* **Summary:** Denotes errors related to invalid input, data format issues, or violations of business rules during data validation.
* **Enum Member Value:** `"validation"`

### 2.4. `Authentication`

* **Summary:** Represents errors related to user authentication, such as invalid credentials, expired tokens, or failed login attempts.
* **Enum Member Value:** `"authentication"`

### 2.5. `Authorization`

* **Summary:** Indicates errors where a user or system lacks the necessary permissions to perform a requested action.
* **Enum Member Value:** `"authorization"`

### 2.6. `NotFound`

* **Summary:** Signifies that a requested resource or entity could not be found.
* **Enum Member Value:** `"not_found"`

### 2.7. `Conflict`

* **Summary:** Indicates a conflict with the current state of the resource, often occurring during concurrent operations (e.g., trying to update a record that has been modified by another process).
* **Enum Member Value:** `"conflict"`

### 2.8. `Exception`

* **Summary:** Categorizes errors that originated from a caught .NET exception.
* **Enum Member Value:** `"exception"`

### 2.9. `Network`

* **Summary:** Represents errors related to network connectivity, such as connection timeouts, unreachable hosts, or unstable network conditions.
* **Enum Member Value:** `"network"`

### 2.10. `Database`

* **Summary:** Denotes errors occurring during database operations, such as connection issues, query failures, or constraint violations.
* **Enum Member Value:** `"database"`

### 2.11. `Timeout`

* **Summary:** Indicates that an operation exceeded its allotted time limit, often due to a slow external service or a long-running internal process. This is distinct from a network timeout, referring to a general operation timeout.
* **Enum Member Value:** `"timeout"`

### 2.12. `Security`

* **Summary:** Represents errors related to broader security concerns, such as data tampering, denial-of-service attempts, or security policy violations (beyond authentication/authorization specifics).
* **Enum Member Value:** `"security"`

### 2.13. `Request`

* **Summary:** Denotes errors specific to the structure or content of a request that prevent it from being processed, even before domain-specific validation. This can include malformed requests or unsupported media types.
* **Enum Member Value:** `"request"`

### 2.14. `Unauthorized`

* **Summary:** Indicates that authentication credentials are missing or invalid, requiring authentication to proceed. (Similar to HTTP 401).
* **Enum Member Value:** `"unauthorized"`

### 2.15. `Forbidden`

* **Summary:** Indicates that the server understood the request but refuses to authorize it, even if authenticated. (Similar to HTTP 403).
* **Enum Member Value:** `"forbidden"`

### 2.16. `Concurrency`

* **Summary:** Represents errors arising from concurrent access or modification conflicts, often in multi-user environments.
* **Enum Member Value:** `"concurrency"`

### 2.17. `TooManyRequests`

* **Summary:** Indicates that the user has sent too many requests in a given amount of time. (Similar to HTTP 429).
* **Enum Member Value:** `"too_many_requests"`

### 2.18. `ExternalService`

* **Summary:** Represents errors encountered when interacting with external APIs or third-party services.
* **Enum Member Value:** `"external_service"`

### 2.19. `BusinessLogic`

* **Summary:** Denotes errors that occur due to a violation of core business rules or logic, even if input data is syntactically valid.
* **Enum Member Value:** `"business_logic"`

### 2.20. `ServiceUnavailable`

* **Summary:** Indicates that the service is temporarily unable to handle the request, typically due to maintenance or overload. (Similar to HTTP 503).
* **Enum Member Value:** `"service_unavailable"`

### 2.21. `InternalServerError`

* **Summary:** Represents an unexpected server-side error that prevented the fulfillment of the request. (Similar to HTTP 500).
* **Enum Member Value:** `"internal_server_error"`

### 2.22. `ProblemDetails`

* **Summary:** Specifically categorizes errors that are derived from or align with the RFC 7807 Problem Details for HTTP APIs standard.
* **Enum Member Value:** `"problem_details"`

---

## 7. Remarks / Additional Notes

* **Extensibility:** While this enum provides a comprehensive set of common categories, developers can extend its usage or map custom domain errors to these categories as needed.
* **Serialization:** The `[EnumMember(Value = "...")]` attributes ensure that when `ErrorInfo` is serialized to JSON, these categories are represented by their specified string values, improving readability and interoperability.

---

**Last Updated:** 2025-06-08 **Version:** 0.3.0
