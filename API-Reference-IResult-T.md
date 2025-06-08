# API Reference: IResult<T>

This document provides a detailed reference for `IResult<T>`, a core interface within the Zentient.Results library.

-----

## 1. IResult<T>

### 1.1. Overview

  * **Namespace:** `Zentient.Results`
  * **Type:** `Interface`
  * **Summary:** Extends `IResult` to define the contract for operations that produce a specific value of type `T` upon success, while still providing robust error handling capabilities. It ensures type-safe access to the successful value and enables functional composition patterns.

### 1.2. Design Philosophy / Rationale

`IResult<T>` is designed to clearly communicate that a method might return a value or a set of errors, making the potential outcomes explicit in the signature. By inheriting from `IResult`, it maintains consistency in error and status reporting, while adding a dedicated `Value` property and a suite of monadic-inspired methods (`Map`, `Bind`, `Match`) that promote a fluent, declarative style of programming, crucial for chaining operations that might fail.

### 1.3. Inheritance / Implementation

  * **Implements:** `IResult`
  * **Implemented by:** `Result<T>`

-----

## 2. Properties

### 2.1. `Value`

  * **Type:** `T?`
  * **Summary:** Gets the value produced by the operation if it was successful.
  * **Behavior:** This property will hold the successful `T` value if `IsSuccess` is `true`. If `IsFailure` is `true`, its value will be `default(T)`, which is `null` for reference types or the default value for value types.
  * **Remarks:** Always check `IsSuccess` before accessing `Value` to avoid `NullReferenceException` or unexpected default values, unless using methods like `GetValueOrDefault`.

-----

## 3. Methods

### 3.1. `Map<U>(Func<T, U> selector)`

  * **Signature:** `IResult<U> Map<U>(Func<T, U> selector)`
  * **Summary:** Transforms the successful value of the current `IResult<T>` into a new type `U` if the result is successful.
  * **Parameters:**
      * `selector` (`Func<T, U>`): A function to apply to the successful `Value` to produce a new value of type `U`.
  * **Return Value:** (`IResult<U>`): A new successful `IResult<U>` containing the transformed value, or a failed `IResult<U>` propagating the original errors and status if the current result was a failure.
  * **Behavior:** This method is a core functional operator. It applies the `selector` function only if the current result is successful. If the current result is a failure, the `selector` is never called, and the failure state (errors and status) is "mapped" directly to the new `IResult<U>`.
  * **Example Usage:**
    ```csharp
    IResult<int> intResult = Result<int>.Success(10);
    IResult<string> stringResult = intResult.Map(i => i.ToString()); // stringResult.Value will be "10"

    IResult<int> failedIntResult = Result<int>.Failure(default, new ErrorInfo(ErrorCategory.General, "Error", "Test"), ResultStatuses.BadRequest);
    IResult<string> failedStringResult = failedIntResult.Map(i => i.ToString()); // failedStringResult.IsFailure will be true
    ```
  * **Related APIs:** `Bind`, `OnSuccess`

### 3.2. `Bind<U>(Func<T, IResult<U>> binder)`

  * **Signature:** `IResult<U> Bind<U>(Func<T, IResult<U>> binder)`
  * **Summary:** Chains an operation that also returns an `IResult<U>`, effectively flattening nested results and propagating failures.
  * **Parameters:**
      * `binder` (`Func<T, IResult<U>>`): A function that takes the successful `Value` and returns a new `IResult<U>`.
  * **Return Value:** (`IResult<U>`): The result of the `binder` function if the current result was successful, or a failed `IResult<U>` propagating the original errors and status if the current result was a failure.
  * **Behavior:** The `binder` function is executed only if the current result is successful. If the current result is a failure, the `binder` is never called, and the failure state is propagated to the new `IResult<U>`. This method is crucial for sequencing operations where each step might introduce a failure.
  * **Example Usage:**
    ```csharp
    IResult<string> GetUserEmail(User user) => Result<string>.Success($"{user.Name.ToLower()}@example.com");

    IResult<User> userResult = Result<User>.Success(new User { Name = "Alice" });
    IResult<string> emailResult = userResult.Bind(user => GetUserEmail(user)); // emailResult.Value will be "alice@example.com"

    IResult<User> failedUserResult = Result<User>.NotFound(new ErrorInfo(ErrorCategory.NotFound, "UserNotFound", "User not found."));
    IResult<string> failedEmailResult = failedUserResult.Bind(user => GetUserEmail(user)); // failedEmailResult.IsFailure will be true
    ```
  * **Related APIs:** `Map`, `Then`

### 3.3. `Tap(Action<T> onSuccess)`

  * **Signature:** `IResult<T> Tap(Action<T> onSuccess)`
  * **Summary:** Executes a side-effecting action if the result is successful, then returns the original `IResult<T>`.
  * **Parameters:**
      * `onSuccess` (`Action<T>`): An action to perform on the successful `Value`.
  * **Return Value:** (`IResult<T>`): The original `IResult<T>` instance.
  * **Behavior:** Useful for logging, auditing, or other non-transforming operations that should only occur on success. The return type allows for fluent chaining.

### 3.4. `OnSuccess(Action<T> action)`

  * **Signature:** `IResult<T> OnSuccess(Action<T> action)`
  * **Summary:** Executes a side-effecting action if the result is successful, then returns the original `IResult<T>`. Functionally identical to `Tap` but semantically emphasizes handling the "on success" case.
  * **Parameters:**
      * `action` (`Action<T>`): An action to perform on the successful `Value`.
  * **Return Value:** (`IResult<T>`): The original `IResult<T>` instance.
  * **Behavior:** Provides a more descriptive name for handling success-specific side effects.

### 3.5. `OnFailure(Action<IReadOnlyList<ErrorInfo>> action)`

  * **Signature:** `IResult<T> OnFailure(Action<IReadOnlyList<ErrorInfo>> action)`
  * **Summary:** Executes a side-effecting action if the result is a failure, then returns the original `IResult<T>`.
  * **Parameters:**
      * `action` (`Action<IReadOnlyList<ErrorInfo>>`): An action to perform on the `Errors` collection if the result is a failure.
  * **Return Value:** (`IResult<T>`): The original `IResult<T>` instance.
  * **Behavior:** Useful for logging errors, displaying error messages to the user, or other side effects specific to failure. The return type allows for fluent chaining.

### 3.6. `U Match<U>(Func<T, U> onSuccess, Func<IReadOnlyList<ErrorInfo>, U> onFailure)`

  * **Signature:** `U Match<U>(Func<T, U> onSuccess, Func<IReadOnlyList<ErrorInfo>, U> onFailure)`
  * **Summary:** Executes one of two provided functions based on whether the result is successful or a failure, returning a unified value of type `U`.
  * **Parameters:**
      * `onSuccess` (`Func<T, U>`): A function to execute if the result is successful, receiving the `Value`.
      * `onFailure` (`Func<IReadOnlyList<ErrorInfo>, U>`): A function to execute if the result is a failure, receiving the `Errors`.
  * **Return Value:** (`U`): The result of either the `onSuccess` or `onFailure` function.
  * **Behavior:** This method provides a powerful way to handle both success and failure paths explicitly and return a single, consistent type, `U`. It eliminates the need for `if/else` checks on `IsSuccess`/`IsFailure` for final processing logic.
  * **Example Usage:**
    ```csharp
    IResult<int> operationResult = GetSomeNumber(); // Could be success or failure

    string message = operationResult.Match(
        onSuccess: value => $"Operation succeeded with value: {value}",
        onFailure: errors => $"Operation failed: {errors[0].Message}"
    );
    Console.WriteLine(message);
    ```

### 3.7. `T GetValueOrThrow()`

  * **Signature:** `T GetValueOrThrow()`
  * **Summary:** Retrieves the successful `Value` or throws an `InvalidOperationException` if the result is a failure.
  * **Return Value:** (`T`): The successful value.
  * **Exceptions Thrown:** `InvalidOperationException` (If `IsFailure` is `true`, with a default error message).
  * **Behavior:** Use with caution, primarily when you are absolutely certain the operation will succeed, or at the "edge" of your application where unhandled failures should escalate to exceptions.

### 3.8. `T GetValueOrThrow(string message)`

  * **Signature:** `T GetValueOrThrow(string message)`
  * **Summary:** Retrieves the successful `Value` or throws an `InvalidOperationException` with a custom message if the result is a failure.
  * **Parameters:**
      * `message` (`string`): The message to include in the `InvalidOperationException` if the result is a failure.
  * **Return Value:** (`T`): The successful value.
  * **Exceptions Thrown:** `InvalidOperationException` (If `IsFailure` is `true`, with the provided custom message).
  * **Behavior:** Allows for more context-specific error messages when forcibly unwrapping a failed result.

### 3.9. `T GetValueOrThrow(Func<Exception> exceptionFactory)`

  * **Signature:** `T GetValueOrThrow(Func<Exception> exceptionFactory)`
  * **Summary:** Retrieves the successful `Value` or throws a custom exception created by the provided factory function if the result is a failure.
  * **Parameters:**
      * `exceptionFactory` (`Func<Exception>`): A function that returns the `Exception` to throw if the result is a failure.
  * **Return Value:** (`T`): The successful value.
  * **Exceptions Thrown:** The `Exception` produced by the `exceptionFactory` (If `IsFailure` is `true`).
  * **Behavior:** Provides maximum flexibility for throwing domain-specific or more specialized exceptions when a `Result<T>` fails.

### 3.10. `T GetValueOrDefault(T fallback)`

  * **Signature:** `T GetValueOrDefault(T fallback)`
  * **Summary:** Retrieves the successful `Value` or returns a specified fallback value if the result is a failure or the value is `null`.
  * **Parameters:**
      * `fallback` (`T`): The value to return if the result is a failure or its `Value` is `null`.
  * **Return Value:** (`T`): The successful value, or the `fallback` value.
  * **Behavior:** Useful when you need to ensure a non-null or default value is always available, gracefully handling failures without throwing exceptions.

-----

## 7. Remarks / Additional Notes

  * **Monadic Qualities:** `IResult<T>` is a key component for implementing a "Railway-Oriented Programming" style in .NET. The `Map` and `Bind` methods ensure that operations either stay on the "success track" or switch to the "failure track," propagating errors automatically.
  * **Type Safety:** By strongly typing the success `Value`, `IResult<T>` leverages the compiler to ensure that you are working with the expected data type when an operation succeeds.
  * **Flexibility:** The combination of `OnSuccess`, `OnFailure`, and `Match` provides powerful options for handling results declaratively, separating business logic from error handling concerns.

-----

**Last Updated:** 2025-06-08 **Version:** 0.3.0
