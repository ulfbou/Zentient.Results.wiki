# API Reference: Result

This document provides a detailed reference for `Result`, a core struct within the Zentient.Results library.

---

## 1. Result

### 1.1. Overview

* **Namespace:** `Zentient.Results`
* **Type:** `readonly struct`
* **Summary:** Represents the immutable outcome of an operation that does not return a specific value. It explicitly indicates success or failure, providing access to status, messages, and structured error information.

### 1.2. Design Philosophy / Rationale

`Result` is designed as a `readonly struct` to ensure immutability, thread-safety, and performance benefits by minimizing heap allocations. It serves as the non-generic base for operations that perform an action but don't produce a return value (e.g., updating a database record). Its factory methods provide a clear and consistent API for creating various success and failure states, aligning with HTTP status codes and domain-specific error handling.

### 1.3. Inheritance / Implementation

* `Implements:` `IResult`

---

## 2. Constructors

### 2.1. Internal Constructor

* **Signature:** `internal Result(IResultStatus status, IEnumerable<string>? messages = null, IEnumerable<ErrorInfo>? errors = null)`
* **Summary:** Initializes a new instance of the `Result` struct. This constructor is internal and primarily used by the static factory methods.
* **Parameters:**
    * `status` (`IResultStatus`): The high-level status of the operation (e.g., `ResultStatuses.Success`, `ResultStatuses.BadRequest`).
    * `messages` (`IEnumerable<string>?`): An optional collection of informational messages associated with the result.
    * `errors` (`IEnumerable<ErrorInfo>?`): An optional collection of structured error information.

---

## 3. Properties

*Note: `Result` implements `IResult`, so it exposes all properties defined by `IResult` (`IsSuccess`, `IsFailure`, `Errors`, `Messages`, `Error`, `Status`). Refer to the `IResult` documentation for details on these properties.*

---

## 4. Factory Methods

### 4.1. `Success(IResultStatus? status = null, string? message = null)`

* **Signature:** `public static IResult Success(IResultStatus? status = null, string? message = null)`
* **Summary:** Creates a successful `Result` instance.
* **Parameters:**
    * `status` (`IResultStatus?`): Optional. The status for a successful operation. Defaults to `ResultStatuses.Success` (HTTP 200 OK).
    * `message` (`string?`): Optional. An informational message to associate with the successful result.
* **Return Value:** (`IResult`): A new successful `Result` instance.
* **Example Usage:**
    ```csharp
    // Successful operation, default OK status
    IResult opResult = Result.Success();

    // Successful operation with a custom message
    IResult createdResult = Result.Success(message: "Resource created successfully.");

    // Successful operation with a specific status (e.g., Accepted)
    IResult acceptedResult = Result.Success(ResultStatuses.Accepted, "Request accepted for processing.");
    ```

### 4.2. `Created(string? message = null)`

* **Signature:** `public static IResult Created(string? message = null)`
* **Summary:** Creates a successful `Result` instance with a "Created" status.
* **Parameters:**
    * `message` (`string?`): Optional. An informational message for the created status.
* **Return Value:** (`IResult`): A new successful `Result` instance with `ResultStatuses.Created` (HTTP 201 Created).
* **Example Usage:**
    ```csharp
    IResult createOp = Result.Created("User account created.");
    ```

### 4.3. `NoContent(string? message = null)`

* **Signature:** `public static IResult NoContent(string? message = null)`
* **Summary:** Creates a successful `Result` instance with a "No Content" status.
* **Parameters:**
    * `message` (`string?`): Optional. An informational message for the no content status.
* **Return Value:** (`IResult`): A new successful `Result` instance with `ResultStatuses.NoContent` (HTTP 204 No Content).
* **Example Usage:**
    ```csharp
    IResult deleteOp = Result.NoContent("Resource deleted successfully.");
    ```

### 4.4. `Failure(ErrorInfo error, IResultStatus? status = null)`

* **Signature:** `public static IResult Failure(ErrorInfo error, IResultStatus? status = null)`
* **Summary:** Creates a failed `Result` instance with a single `ErrorInfo`.
* **Parameters:**
    * `error` (`ErrorInfo`): The structured error information. Cannot be default.
    * `status` (`IResultStatus?`): Optional. The status for the failed operation. Defaults to `ResultStatuses.BadRequest` (HTTP 400 Bad Request).
* **Return Value:** (`IResult`): A new failed `Result` instance.
* **Exceptions Thrown:** `Guard.AgainstDefault` (if `error` is default).
* **Example Usage:**
    ```csharp
    ErrorInfo validationError = new ErrorInfo(ErrorCategory.Validation, "InvalidEmail", "Email format is incorrect.");
    IResult invalidEmailResult = Result.Failure(validationError);
    ```

### 4.5. `Failure(IEnumerable<ErrorInfo> errors, IResultStatus? status = null)`

* **Signature:** `public static IResult Failure(IEnumerable<ErrorInfo> errors, IResultStatus? status = null)`
* **Summary:** Creates a failed `Result` instance with a collection of `ErrorInfo` objects.
* **Parameters:**
    * `errors` (`IEnumerable<ErrorInfo>`): A collection of structured error information. Cannot be null or empty.
    * `status` (`IResultStatus?`): Optional. The status for the failed operation. Defaults to `ResultStatuses.BadRequest` (HTTP 400 Bad Request).
* **Return Value:** (`IResult`): A new failed `Result` instance.
* **Exceptions Thrown:** `Guard.AgainstNullOrEmpty` (if `errors` is null or empty).
* **Example Usage:**
    ```csharp
    List<ErrorInfo> multipleErrors = new List<ErrorInfo>
    {
        new ErrorInfo(ErrorCategory.Validation, "InvalidName", "Name is too short."),
        new ErrorInfo(ErrorCategory.Validation, "InvalidAge", "Age must be positive.")
    };
    IResult multiErrorResult = Result.Failure(multipleErrors);
    ```

### 4.6. `Validation(IEnumerable<ErrorInfo> errors)`

* **Signature:** `public static IResult Validation(IEnumerable<ErrorInfo> errors)`
* **Summary:** Creates a failed `Result` instance specifically for validation errors, using `ResultStatuses.UnprocessableEntity`.
* **Parameters:**
    * `errors` (`IEnumerable<ErrorInfo>`): A collection of `ErrorInfo` objects representing validation failures.
* **Return Value:** (`IResult`): A new failed `Result` instance with `ResultStatuses.UnprocessableEntity` (HTTP 422 Unprocessable Entity).
* **Example Usage:**
    ```csharp
    List<ErrorInfo> valErrors = new List<ErrorInfo> { new ErrorInfo(ErrorCategory.Validation, "RequiredField", "Username is required.") };
    IResult validationFailed = Result.Validation(valErrors);
    ```

### 4.7. `Unauthorized(ErrorInfo? error = null)`

* **Signature:** `public static IResult Unauthorized(ErrorInfo? error = null)`
* **Summary:** Creates a failed `Result` instance with an "Unauthorized" status.
* **Parameters:**
    * `error` (`ErrorInfo?`): Optional. A specific `ErrorInfo`. Defaults to a generic authentication error.
* **Return Value:** (`IResult`): A new failed `Result` instance with `ResultStatuses.Unauthorized` (HTTP 401 Unauthorized).
* **Example Usage:**
    ```csharp
    IResult authRequired = Result.Unauthorized();
    ```

### 4.8. `Forbidden(ErrorInfo? error = null)`

* **Signature:** `public static IResult Forbidden(ErrorInfo? error = null)`
* **Summary:** Creates a failed `Result` instance with a "Forbidden" status.
* **Parameters:**
    * `error` (`ErrorInfo?`): Optional. A specific `ErrorInfo`. Defaults to a generic authorization error.
* **Return Value:** (`IResult`): A new failed `Result` instance with `ResultStatuses.Forbidden` (HTTP 403 Forbidden).
* **Example Usage:**
    ```csharp
    IResult noPermission = Result.Forbidden();
    ```

### 4.9. `NotFound(ErrorInfo? error = null)`

* **Signature:** `public static IResult NotFound(ErrorInfo? error = null)`
* **Summary:** Creates a failed `Result` instance with a "Not Found" status.
* **Parameters:**
    * `error` (`ErrorInfo?`): Optional. A specific `ErrorInfo`. Defaults to a generic resource not found error.
* **Return Value:** (`IResult`): A new failed `Result` instance with `ResultStatuses.NotFound` (HTTP 404 Not Found).
* **Example Usage:**
    ```csharp
    IResult resourceNotFound = Result.NotFound();
    ```

### 4.10. `Conflict(ErrorInfo? error = null)`

* **Signature:** `public static IResult Conflict(ErrorInfo? error = null)`
* **Summary:** Creates a failed `Result` instance with a "Conflict" status.
* **Parameters:**
    * `error` (`ErrorInfo?`): Optional. A specific `ErrorInfo`. Defaults to a generic conflict error.
* **Return Value:** (`IResult`): A new failed `Result` instance with `ResultStatuses.Conflict` (HTTP 409 Conflict).
* **Example Usage:**
    ```csharp
    IResult dataConflict = Result.Conflict();
    ```

### 4.11. `InternalError(ErrorInfo? error = null)`

* **Signature:** `public static IResult InternalError(ErrorInfo? error = null)`
* **Summary:** Creates a failed `Result` instance with an "Internal Server Error" status.
* **Parameters:**
    * `error` (`ErrorInfo?`): Optional. A specific `ErrorInfo`. Defaults to a generic internal error.
* **Return Value:** (`IResult`): A new failed `Result` instance with `ResultStatuses.Error` (HTTP 500 Internal Server Error).
* **Example Usage:**
    ```csharp
    IResult unexpectedError = Result.InternalError();
    ```

### 4.12. `FromException(Exception ex, IResultStatus? status = null)`

* **Signature:** `public static IResult FromException(Exception ex, IResultStatus? status = null)`
* **Summary:** Creates a failed `Result` instance from an `Exception`.
* **Parameters:**
    * `ex` (`Exception`): The exception to encapsulate.
    * `status` (`IResultStatus?`): Optional. The status for the result. Defaults to `ResultStatuses.Error` (HTTP 500 Internal Server Error).
* **Return Value:** (`IResult`): A new failed `Result` instance with an `ErrorInfo` derived from the exception details.
* **Behavior:** The exception's type name becomes the `ErrorInfo.Code`, its message becomes `ErrorInfo.Message`, and the exception itself is included in `ErrorInfo.Data` for deeper inspection.
* **Example Usage:**
    ```csharp
    try
    {
        throw new InvalidOperationException("Something unexpected happened.");
    }
    catch (Exception ex)
    {
        IResult errorResult = Result.FromException(ex);
        // errorResult.Error will be "Something unexpected happened."
    }
    ```

### 4.13. `Problem(ProblemDetails problemDetails)` (Internal & Conditional)

* **Signature:** `internal static IResult Problem(ProblemDetails problemDetails)`
* **Summary:** (Conditionally compiled via `#if PROBLEM_DETAILS`) Converts an ASP.NET Core `ProblemDetails` object into a `Zentient.Results.IResult` failure.
* **Parameters:**
    * `problemDetails` (`ProblemDetails`): The ASP.NET Core `ProblemDetails` instance.
* **Return Value:** (`IResult`): A new failed `Result` instance.
* **Behavior:** This method maps standard `ProblemDetails` properties (`Status`, `Type`, `Title`, `Detail`, `Extensions`) to `ResultStatus` and `ErrorInfo` fields. For `ValidationProblemDetails`, it further extracts validation errors from `problemDetails.Errors` into inner `ErrorInfo` instances.
* **Remarks:** This method is `internal` and requires the `PROBLEM_DETAILS` compilation symbol. It is primarily for internal integration with ASP.NET Core.

---

## 5. Operators

### 5.1. `implicit operator Result(ErrorInfo error)`

* **Signature:** `public static implicit operator Result(ErrorInfo error)`
* **Summary:** Allows implicit conversion of an `ErrorInfo` struct directly into a failed `Result` instance.
* **Rationale:** Provides a highly ergonomic syntax for returning a failure result when only an `ErrorInfo` is available, reducing boilerplate.
* **Behavior:** The converted `Result` will have `IsFailure` as `true`, the provided `ErrorInfo` in its `Errors` collection, and `ResultStatuses.BadRequest` as its `Status`.
* **Example Usage:**
    ```csharp
    ErrorInfo notFoundError = new ErrorInfo(ErrorCategory.NotFound, "NotFound", "Item not found.");
    IResult result = notFoundError; // Implicitly converts to a failed Result
    ```

---

## 6. Example Usage (ToString() Override)

### 6.1. `ToString()`

* **Signature:** `public override string ToString()`
* **Summary:** Provides a string representation of the `Result` instance for debugging and logging purposes.
* **Behavior:**
    * For successful results: `Result: Success (StatusCode) | Message: [Optional Message]`
    * For failed results: `Result: Failure (StatusCode) | Error: [First Error Message] | All Errors: [All ErrorInfo.ToString() messages]`
* **Example Usage:**
    ```csharp
    IResult successResult = Result.Success("Operation successful!");
    Console.WriteLine(successResult.ToString()); // Output: Result: Success (200) OK | Message: Operation successful!

    IResult errorResult = Result.Failure(new ErrorInfo(ErrorCategory.General, "Code", "Something went wrong!"));
    Console.WriteLine(errorResult.ToString()); // Output: Result: Failure (400) Bad Request | Error: Something went wrong! | All Errors: [General:Code] Something went wrong!
    ```

-----

**Last Updated:** 2025-06-08 **Version:** 0.3.0
