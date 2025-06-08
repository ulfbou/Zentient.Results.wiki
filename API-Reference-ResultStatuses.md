# API Reference: ResultStatuses

This document provides a detailed reference for `ResultStatuses`, a static class within the Zentient.Results library.

---

## 1. ResultStatuses

### 1.1. Overview

* **Namespace:** `Zentient.Results`
* **Type:** `Static Class`
* **Summary:** Provides a centralized collection of predefined, commonly used `IResultStatus` instances, primarily aligning with standard HTTP status codes. This class promotes consistency by offering well-known status objects for various operation outcomes, eliminating the need to re-instantiate common statuses repeatedly.

### 1.2. Design Philosophy / Rationale

`ResultStatuses` acts as a registry for immutable `IResultStatus` objects. Its static nature means these instances are created once and reused throughout the application, enhancing performance by reducing object creation and ensuring that all parts of the codebase refer to the exact same status objects for common outcomes. This design decision also significantly improves code readability and maintainability by providing clear, descriptive names for common statuses.

---

## 2. Fields

### 2.1. `Success`

* **Type:** `IResultStatus`
* **Value:** `(200) OK`
* **Summary:** Represents a successful operation.
* **Remarks:** Corresponds to HTTP status code 200 OK.

### 2.2. `Created`

* **Type:** `IResultStatus`
* **Value:** `(201) Created`
* **Summary:** Indicates that a new resource has been successfully created.
* **Remarks:** Corresponds to HTTP status code 201 Created.

### 2.3. `Accepted`

* **Type:** `IResultStatus`
* **Value:** `(202) Accepted`
* **Summary:** Signifies that a request has been accepted for processing, but the processing is not yet complete.
* **Remarks:** Corresponds to HTTP status code 202 Accepted.

### 2.4. `NoContent`

* **Type:** `IResultStatus`
* **Value:** `(204) No Content`
* **Summary:** Indicates that the request has been successfully processed, but there is no content to return.
* **Remarks:** Corresponds to HTTP status code 204 No Content.

### 2.5. `BadRequest`

* **Type:** `IResultStatus`
* **Value:** `(400) Bad Request`
* **Summary:** Represents a client-side error due to a malformed request, invalid syntax, or a request that fails validation.
* **Remarks:** Corresponds to HTTP status code 400 Bad Request.

### 2.6. `Unauthorized`

* **Type:** `IResultStatus`
* **Value:** `(401) Unauthorized`
* **Summary:** Indicates that the request lacks valid authentication credentials.
* **Remarks:** Corresponds to HTTP status code 401 Unauthorized.

### 2.7. `PaymentRequired`

* **Type:** `IResultStatus`
* **Value:** `(402) Payment Required`
* **Summary:** Reserved for future use. The intent is that a payment is required to complete the request.
* **Remarks:** Corresponds to HTTP status code 402 Payment Required.

### 2.8. `Forbidden`

* **Type:** `IResultStatus`
* **Value:** `(403) Forbidden`
* **Summary:** Signifies that the server understood the request but refuses to authorize it, even with valid authentication.
* **Remarks:** Corresponds to HTTP status code 403 Forbidden.

### 2.9. `NotFound`

* **Type:** `IResultStatus`
* **Value:** `(404) Not Found`
* **Summary:** Indicates that the requested resource could not be found on the server.
* **Remarks:** Corresponds to HTTP status code 404 Not Found.

### 2.10. `MethodNotAllowed`

* **Type:** `IResultStatus`
* **Value:** `(405) Method Not Allowed`
* **Summary:** The request method is known by the server but has been disabled or is not supported for the target resource.
* **Remarks:** Corresponds to HTTP status code 405 Method Not Allowed.

### 2.11. `RequestTimeout`

* **Type:** `IResultStatus`
* **Value:** `(408) Request Timeout`
* **Summary:** The server timed out waiting for the request.
* **Remarks:** Corresponds to HTTP status code 408 Request Timeout.

### 2.12. `Conflict`

* **Type:** `IResultStatus`
* **Value:** `(409) Conflict`
* **Summary:** Indicates a conflict with the current state of the resource, such as an edit conflict.
* **Remarks:** Corresponds to HTTP status code 409 Conflict.

### 2.13. `Gone`

* **Type:** `IResultStatus`
* **Value:** `(410) Gone`
* **Summary:** Indicates that the target resource is no longer available at the origin server and no forwarding address is known.
* **Remarks:** Corresponds to HTTP status code 410 Gone.

### 2.14. `PreconditionFailed`

* **Type:** `IResultStatus`
* **Value:** `(412) Precondition Failed`
* **Summary:** The server does not meet one of the preconditions that the requester put on the request header fields.
* **Remarks:** Corresponds to HTTP status code 412 Precondition Failed.

### 2.15. `UnprocessableEntity`

* **Type:** `IResultStatus`
* **Value:** `(422) Unprocessable Entity`
* **Summary:** The server understands the content type of the request entity, and the syntax of the request entity is correct, but it was unable to process the contained instructions. Often used for validation errors.
* **Remarks:** Corresponds to HTTP status code 422 Unprocessable Entity.

### 2.16. `TooManyRequests`

* **Type:** `IResultStatus`
* **Value:** `(429) Too Many Requests`
* **Summary:** The user has sent too many requests in a given amount of time.
* **Remarks:** Corresponds to HTTP status code 429 Too Many Requests.

### 2.17. `Error`

* **Type:** `IResultStatus`
* **Value:** `(500) Error`
* **Summary:** A generic error status indicating an unexpected internal server error.
* **Remarks:** Corresponds to HTTP status code 500 Internal Server Error. This is the default status for unhandled failures.

### 2.18. `NotImplemented`

* **Type:** `IResultStatus`
* **Value:** `(501) Not Implemented`
* **Summary:** The server does not support the functionality required to fulfill the request.
* **Remarks:** Corresponds to HTTP status code 501 Not Implemented.

### 2.19. `ServiceUnavailable`

* **Type:** `IResultStatus`
* **Value:** `(503) Service Unavailable`
* **Summary:** The server is currently unable to handle the request due to a temporary overload or scheduled maintenance.
* **Remarks:** Corresponds to HTTP status code 503 Service Unavailable.

---

## 3. Methods

### 3.1. `GetStatus(int code, string? description = null)`

* **Signature:** `public static IResultStatus GetStatus(int code, string? description = null)`
* **Summary:** Retrieves an `IResultStatus` instance for a given numerical code. If a predefined status with that code exists, it's returned. Otherwise, a new custom status is created and cached.
* **Parameters:**
    * `code` (`int`): The numerical status code.
    * `description` (`string?`): Optional. The description for the status if a new one needs to be created. Defaults to "Custom code: [code]".
* **Return Value:** (`IResultStatus`): An `IResultStatus` instance corresponding to the provided code.
* **Behavior:** This method allows for dynamic retrieval of status objects. If the `code` matches one of the pre-defined statuses, the existing static instance is returned. If not, a new `CustomResultStatus` instance is created (and added to the internal dictionary for future use) with the provided `code` and `description`.
* **Example Usage:**
    ```csharp
    IResultStatus okStatus = ResultStatuses.GetStatus(200); // Returns ResultStatuses.Success
    IResultStatus customStatus = ResultStatuses.GetStatus(999, "Custom Operation Status"); // Creates a new status
    IResultStatus anotherCustomStatus = ResultStatuses.GetStatus(999); // Returns the already created custom status
    ```

---

## 7. Remarks / Additional Notes

* **Centralized Status Management:** `ResultStatuses` acts as the single source of truth for all standard operation outcomes, ensuring consistency across the application.
* **Type Safety:** Using `ResultStatuses.Success` is more robust and less error-prone than manually typing `new ResultStatus(200, "OK")` everywhere.
* **Performance:** Pre-initialized static instances avoid repeated object allocation for common statuses.
* **Extensibility with `GetStatus`:** While providing many common statuses, the `GetStatus` method ensures that developers can easily work with custom status codes without having to manage their own registries.

---

**Last Updated:** 2025-06-08 **Version:** 0.3.0
