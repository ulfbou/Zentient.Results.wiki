# API Reference: Result<T>

This document provides a detailed reference for `Result<T>`, a core struct within the Zentient.Results library.

-----

## 1. Result<T>

### 1.1. Overview

  * **Namespace:** `Zentient.Results`
  * **Type:** `readonly struct`
  * **Summary:** Represents the immutable outcome of an operation that returns a specific value of type `T`. It explicitly indicates success or failure, providing access to the `T` value (on success), status, messages, and structured error information. This generic `Result` type is central to enabling functional programming patterns like mapping and binding.

### 1.2. Design Philosophy / Rationale

`Result<T>` is designed as a `readonly struct` to ensure immutability, thread-safety, and performance benefits by minimizing heap allocations. It extends the core `IResult` contract by adding a typed `Value` property, making it explicit what kind of data a successful operation returns. Its robust set of factory methods and monadic operators (`Map`, `Bind`, `Match`) facilitate a fluent, composable, and error-aware programming style, crucial for building predictable application flows.

### 1.3. Inheritance / Implementation

  * `Implements:` `IResult<T>` (which itself implements `IResult`)

-----

## 2. Constructors

### 2.1. Internal Constructor

  * **Signature:** `internal Result(T? value, IResultStatus status, IEnumerable<string>? messages = null, IEnumerable<ErrorInfo>? errors = null)`
  * **Summary:** Initializes a new instance of the `Result<T>` struct. This constructor is internal and primarily used by the static factory methods.
  * **Parameters:**
      * `value` (`T?`): The value of type `T` to associate with the result. This will be `null` or `default(T)` for failed results, or if no content is intended (`NoContent`).
      * `status` (`IResultStatus`): The high-level status of the operation (e.g., `ResultStatuses.Success`, `ResultStatuses.BadRequest`).
      * `messages` (`IEnumerable<string>?`): An optional collection of informational messages associated with the result.
      * `errors` (`IEnumerable<ErrorInfo>?`): An optional collection of structured error information.

-----

## 3. Properties

*Note: `Result<T>` implements `IResult<T>` (and thus `IResult`), so it exposes all properties defined by `IResult<T>` and `IResult` (`Value`, `IsSuccess`, `IsFailure`, `Errors`, `Messages`, `Error`, `Status`). Refer to the `IResult<T>` and `IResult` documentation for details on these properties.*

-----

## 4. Factory Methods

### 4.1. `Success(T value, string? message = null)`

  * **Signature:** `public static IResult<T> Success(T value, string? message = null)`
  * **Summary:** Creates a successful `Result<T>` instance with the specified value.
  * **Parameters:**
      * `value` (`T`): The successful value produced by the operation.
      * `message` (`string?`): Optional. An informational message to associate with the successful result.
  * **Return Value:** (`IResult<T>`): A new successful `Result<T>` instance with `ResultStatuses.Success` (HTTP 200 OK).
  * **Example Usage:**
    ```csharp
    IResult<int> successResult = Result<int>.Success(42, "Calculation complete.");
    // successResult.IsSuccess is true, successResult.Value is 42
    ```

### 4.2. `Ok(T value, string? message = null)`

  * **Signature:** `public static IResult<T> Ok(T value, string? message = null)`
  * **Summary:** Creates a successful `Result<T>` instance, semantically equivalent to `Success`, with an "OK" status.
  * **Parameters:**
      * `value` (`T`): The successful value produced by the operation.
      * `message` (`string?`): Optional. An informational message for the "OK" status. Defaults to an empty string.
  * **Return Value:** (`IResult<T>`): A new successful `Result<T>` instance with `ResultStatuses.Success` (HTTP 200 OK).
  * **Example Usage:**
    ```csharp
    IResult<string> okResponse = Result<string>.Ok("Data retrieved.", "Success!");
    ```

### 4.3. `Created(T value, string? message = null)`

  * **Signature:** `public static IResult<T> Created(T value, string? message = null)`
  * **Summary:** Creates a successful `Result<T>` instance with a "Created" status and the specified value.
  * **Parameters:**
      * `value` (`T`): The value of the resource that was created.
      * `message` (`string?`): Optional. An informational message for the created status.
  * **Return Value:** (`IResult<T>`): A new successful `Result<T>` instance with `ResultStatuses.Created` (HTTP 201 Created).
  * **Example Usage:**
    ```csharp
    User newUser = new User { Id = Guid.NewGuid(), Name = "John Doe" };
    IResult<User> userCreated = Result<User>.Created(newUser, "User account created successfully.");
    ```

### 4.4. `NoContent(string? message = null)`

  * **Signature:** `public static IResult<T> NoContent(string? message = null)`
  * **Summary:** Creates a successful `Result<T>` instance with a "No Content" status, indicating that the operation succeeded but no value is being returned.
  * **Parameters:**
      * `message` (`string?`): Optional. An informational message for the no content status.
  * **Return Value:** (`IResult<T>`): A new successful `Result<T>` instance with `ResultStatuses.NoContent` (HTTP 204 No Content) and `Value` set to `default(T)`.
  * **Example Usage:**
    ```csharp
    IResult<bool> deleteSuccess = Result<bool>.NoContent("Record removed."); // Value will be default(bool)
    ```

### 4.5. `Failure(T? value, ErrorInfo error, IResultStatus status)`

  * **Signature:** `public static IResult<T> Failure(T? value, ErrorInfo error, IResultStatus status)`
  * **Summary:** Creates a failed `Result<T>` instance with an optional value, a single `ErrorInfo`, and a specific status.
  * **Parameters:**
      * `value` (`T?`): An optional value to include, even if the result is a failure (e.g., a partially constructed object).
      * `error` (`ErrorInfo`): The structured error information.
      * `status` (`IResultStatus`): The status for the failed operation.
  * **Return Value:** (`IResult<T>`): A new failed `Result<T>` instance.
  * **Example Usage:**
    ```csharp
    ErrorInfo notFound = new ErrorInfo(ErrorCategory.NotFound, "UserNotFound", "User not found.");
    IResult<User> failedUser = Result<User>.Failure(default, notFound, ResultStatuses.NotFound);
    ```

### 4.6. `Failure(T? value, IEnumerable<ErrorInfo> errors, IResultStatus status)`

  * **Signature:** `public static IResult<T> Failure(T? value, IEnumerable<ErrorInfo> errors, IResultStatus status)`
  * **Summary:** Creates a failed `Result<T>` instance with an optional value, a collection of `ErrorInfo` objects, and a specific status.
  * **Parameters:**
      * `value` (`T?`): An optional value to include.
      * `errors` (`IEnumerable<ErrorInfo>`): A collection of structured error information. Cannot be null or empty.
      * `status` (`IResultStatus`): The status for the failed operation.
  * **Return Value:** (`IResult<T>`): A new failed `Result<T>` instance.
  * **Exceptions Thrown:** `ArgumentNullException` (if `errors` is null), `ArgumentException` (if `errors` collection is empty).
  * **Example Usage:**
    ```csharp
    List<ErrorInfo> validationErrors = new List<ErrorInfo>
    {
        new ErrorInfo(ErrorCategory.Validation, "NameTooShort", "Name must be at least 3 characters."),
        new ErrorInfo(ErrorCategory.Validation, "EmailInvalid", "Email format is incorrect.")
    };
    IResult<User> multiErrorUser = Result<User>.Failure(default, validationErrors, ResultStatuses.BadRequest);
    ```

### 4.7. `Validation(IEnumerable<ErrorInfo> errors)`

  * **Signature:** `public static IResult<T> Validation(IEnumerable<ErrorInfo> errors)`
  * **Summary:** Creates a failed `Result<T>` instance specifically for validation errors, using `ResultStatuses.UnprocessableEntity`.
  * **Parameters:**
      * `errors` (`IEnumerable<ErrorInfo>`): A collection of `ErrorInfo` objects representing validation failures.
  * **Return Value:** (`IResult<T>`): A new failed `Result<T>` instance with `ResultStatuses.UnprocessableEntity` (HTTP 422 Unprocessable Entity) and `Value` set to `default(T)`.
  * **Example Usage:**
    ```csharp
    IResult<Order> orderValidationFailure = Result<Order>.Validation(validationErrors);
    ```

### 4.8. `FromException(T? value, Exception ex, IResultStatus? status = null)`

  * **Signature:** `public static IResult<T> FromException(T? value, Exception ex, IResultStatus? status = null)`
  * **Summary:** Creates a failed `Result<T>` instance from an `Exception`, with an optional value.
  * **Parameters:**
      * `value` (`T?`): An optional value to include even if the result is a failure.
      * `ex` (`Exception`): The exception to encapsulate.
      * `status` (`IResultStatus?`): Optional. The status for the result. Defaults to `ResultStatuses.Error` (HTTP 500 Internal Server Error).
  * **Return Value:** (`IResult<T>`): A new failed `Result<T>` instance with an `ErrorInfo` derived from the exception details.
  * **Behavior:** The exception's type name becomes the `ErrorInfo.Code`, its message becomes `ErrorInfo.Message`, and the exception itself is included in `ErrorInfo.Data` for deeper inspection.
  * **Example Usage:**
    ```csharp
    try
    {
        throw new DivideByZeroException("Cannot divide by zero.");
    }
    catch (Exception ex)
    {
        IResult<double> errorResult = Result<double>.FromException(0.0, ex);
        // errorResult.Error will be "Cannot divide by zero."
    }
    ```

-----

## 5. Operators

### 5.1. `implicit operator Result<T>(T value)`

  * **Signature:** `public static implicit operator Result<T>(T value)`
  * **Summary:** Allows implicit conversion of a value of type `T` directly into a successful `Result<T>` instance.
  * **Rationale:** Provides a highly ergonomic syntax for returning a successful result when only the value is available, reducing boilerplate.
  * **Behavior:** If the `value` is `null`, it converts to a `NoContent` result. Otherwise, it converts to a `Success` result with the provided `value`.
  * **Example Usage:**
    ```csharp
    User foundUser = new User { Name = "Jane" };
    IResult<User> result = foundUser; // Implicitly converts to Result<User>.Success(foundUser)

    IResult<string> emptyStringResult = null; // Implicitly converts to Result<string>.NoContent()
    ```

-----

## 6. Example Usage (ToString() Override)

### 6.1. `ToString()`

  * **Signature:** `public override string ToString()`
  * **Summary:** Provides a string representation of the `Result<T>` instance for debugging and logging purposes.
  * **Behavior:**
      * For successful results: `Result<TypeName>: Success (StatusCode) | Value: [Value.ToString() or "null"] | Message: [Optional Message]`
      * For failed results: `Result<TypeName>: Failure (StatusCode) | Error: [First Error Message] | All Errors: [All ErrorInfo.ToString() messages]`
  * **Example Usage:**
    ```csharp
    IResult<int> successResult = Result<int>.Success(123);
    Console.WriteLine(successResult.ToString()); // Output: Result<Int32>: Success (200) OK | Value: 123

    IResult<string> failedResult = Result<string>.Failure(
        default,
        new ErrorInfo(ErrorCategory.General, "Code", "Something went wrong!"),
        ResultStatuses.BadRequest);
    Console.WriteLine(failedResult.ToString()); // Output: Result<String>: Failure (400) Bad Request | Error: Something went wrong! | All Errors: [General:Code] Something went wrong!
    ```

-----

**Last Updated:** 2025-06-08 **Version:** 0.3.0
