# API Reference: ErrorInfo

This document provides a detailed reference for `ErrorInfo`, a core struct within the Zentient.Results library.

---

## 1. ErrorInfo

### 1.1. Overview

* **Namespace:** `Zentient.Results`
* **Type:** `readonly struct`
* **Summary:** An immutable, lightweight structure designed to encapsulate detailed information about a specific error or failure encountered during an operation. It provides categorized codes, human-readable messages, and extensible contextual data for robust error reporting.

### 1.2. Design Philosophy / Rationale

`ErrorInfo` is a `readonly struct` to ensure its immutability, promoting predictable behavior and thread-safety. It's designed to provide more context than a simple error message, enabling a structured and machine-readable way to communicate failures. This richer error context is crucial for effective debugging, logging, and building intelligent client-side error handling that can react to specific error categories, codes, or even custom data. The inclusion of `Detail` and `Extensions` aligns with modern API error standards like RFC 7807 Problem Details.

---

## 2. Constructors

### 2.1. Main Constructor

* **Signature:** `public ErrorInfo(ErrorCategory category, string code, string message, string? detail = null, object? data = null, IDictionary<string, object?>? extensions = null, IEnumerable<ErrorInfo>? innerErrors = null)`
* **Summary:** Initializes a new instance of the `ErrorInfo` struct with comprehensive details.
* **Parameters:**
    * `category` (`ErrorCategory`): The broad classification of the error (e.g., `Validation`, `NotFound`).
    * `code` (`string`): A specific, machine-readable code for the error (e.g., "InvalidEmailFormat"). Cannot be null.
    * `message` (`string`): A concise, human-readable summary of the error. Cannot be null.
    * `detail` (`string?`): Optional. A more extensive, human-readable explanation specific to this occurrence of the problem.
    * `data` (`object?`): Optional. Arbitrary contextual data related to the error (e.g., a problematic input value, an exception object).
    * `extensions` (`IDictionary<string, object?>?`): Optional. A dictionary for including custom, non-standard properties.
    * `innerErrors` (`IEnumerable<ErrorInfo>?`): Optional. A collection of nested or aggregated errors, useful for combining multiple validation failures.
* **Remarks:** The `code` and `message` parameters enforce non-null values to ensure basic error information is always present. `Extensions` and `InnerErrors` are automatically converted to `IReadOnlyDictionary` and `IReadOnlyList` respectively for immutability.
* **Example Usage:**
    ```csharp
    // Simple validation error
    ErrorInfo emailError = new ErrorInfo(ErrorCategory.Validation, "EmailInvalid", "The email address provided is not valid.");

    // Error with detail and custom data
    ErrorInfo userNotFound = new ErrorInfo(
        ErrorCategory.NotFound,
        "UserNotFound",
        "The requested user could not be found.",
        detail: "User with ID '123' does not exist in the system.",
        data: new { UserId = 123 }
    );

    // Aggregate error with inner errors (e.g., from multiple validation rules)
    List<ErrorInfo> specificValidationErrors = new List<ErrorInfo>
    {
        new ErrorInfo(ErrorCategory.Validation, "NameEmpty", "Name cannot be empty."),
        new ErrorInfo(ErrorCategory.Validation, "AgeNegative", "Age must be a positive number.")
    };
    ErrorInfo aggregateError = new ErrorInfo(
        ErrorCategory.Validation,
        "MultipleValidationErrors",
        "One or more validation errors occurred.",
        innerErrors: specificValidationErrors
    );

    // Error with extensions (e.g., for Problem Details)
    ErrorInfo apiRateLimit = new ErrorInfo(
        ErrorCategory.TooManyRequests,
        "RateLimitExceeded",
        "Too many requests have been sent in a given time frame.",
        extensions: new Dictionary<string, object?> { { "retryAfterSeconds", 60 } }
    );
    ```

---

## 3. Properties

### 3.1. `Category`

* **Type:** `ErrorCategory`
* **Summary:** Gets the broad classification of the error.
* **Behavior:** Provides a high-level categorization of the error's nature.
* **Remarks:** Uses the `ErrorCategory` enum for predefined classifications.

### 3.2. `Code`

* **Type:** `string`
* **Summary:** Gets a specific, machine-readable code identifying the error type.
* **Behavior:** Can be used programmatically by clients to identify and react to specific error conditions.
* **Remarks:** Should be unique enough within a `Category` to pinpoint the exact issue.

### 3.3. `Message`

* **Type:** `string`
* **Summary:** Gets a concise, human-readable summary of the error.
* **Behavior:** Intended for display to end-users or for high-level logging.

### 3.4. `Detail`

* **Type:** `string?`
* **Summary:** Gets a more extensive, human-readable explanation specific to this occurrence of the problem.
* **Behavior:** Provides additional context beyond the summary `Message`, useful for deeper understanding or debugging.
* **Remarks:** Often used in conjunction with the `Message` for layered error information.

### 3.5. `Data`

* **Type:** `object?`
* **Summary:** Gets arbitrary contextual data related to the error.
* **Behavior:** Can hold any object, providing flexible extensibility for including error-specific payload.
* **Remarks:** Boxing/unboxing may occur for value types.

### 3.6. `Extensions`

* **Type:** `IReadOnlyDictionary<string, object?>`
* **Summary:** Gets a read-only dictionary of custom, non-standard properties that can be included with the error.
* **Behavior:** Allows for flexible extension of `ErrorInfo` with domain-specific or protocol-specific (e.g., Problem Details) metadata that doesn't fit standard properties.
* **Remarks:** Keys are strings, and values can be any object. Automatically converted to an immutable dictionary upon construction.

### 3.7. `InnerErrors`

* **Type:** `IReadOnlyList<ErrorInfo>`
* **Summary:** Gets a read-only list of nested or aggregated `ErrorInfo` instances.
* **Behavior:** Supports hierarchical error reporting, allowing a single `ErrorInfo` to represent a collection of related failures (e.g., multiple validation errors from a single request).
* **Remarks:** Provides a powerful way to represent complex failure scenarios while maintaining a structured format. Automatically converted to an immutable list upon construction.

---

## 4. Methods

### 4.1. `Aggregate(string code, string message, IEnumerable<ErrorInfo> innerErrors, object? data = null)`

* **Signature:** `public static ErrorInfo Aggregate(string code, string message, IEnumerable<ErrorInfo> innerErrors, object? data = null)`
* **Summary:** Creates an `ErrorInfo` instance specifically for aggregating multiple inner errors, typically used for validation failures.
* **Parameters:**
    * `code` (`string`): The overall code for the aggregate error.
    * `message` (`string`): The overall message for the aggregate error.
    * `innerErrors` (`IEnumerable<ErrorInfo>`): The collection of individual errors to be aggregated.
    * `data` (`object?`): Optional. Additional contextual data for the aggregate error.
* **Return Value:** (`ErrorInfo`): A new `ErrorInfo` instance with `ErrorCategory.Validation` and the specified inner errors.
* **Example Usage:**
    ```csharp
    ErrorInfo specificError1 = new ErrorInfo(ErrorCategory.Validation, "FieldA", "Field A is invalid.");
    ErrorInfo specificError2 = new ErrorInfo(ErrorCategory.Validation, "FieldB", "Field B is missing.");
    List<ErrorInfo> errors = new List<ErrorInfo> { specificError1, specificError2 };

    ErrorInfo combinedError = ErrorInfo.Aggregate("ValidationFailed", "Multiple fields had validation issues.", errors);
    // combinedError.Category is ErrorCategory.Validation
    // combinedError.InnerErrors will contain specificError1 and specificError2
    ```

### 4.2. `ToString()`

* **Signature:** `public override string ToString()`
* **Summary:** Returns a string representation of the current `ErrorInfo` instance.
* **Behavior:** Formats the error as `[Category:Code] Message`.
* **Example Usage:**
    ```csharp
    ErrorInfo error = new ErrorInfo(ErrorCategory.NotFound, "ProductNotFound", "Product with ID 123 was not found.");
    Console.WriteLine(error.ToString()); // Output: [NotFound:ProductNotFound] Product with ID 123 was not found.
    ```

---

## 7. Remarks / Additional Notes

* **Immutability:** As a `readonly struct`, `ErrorInfo` instances are guaranteed not to change after creation, ensuring predictable state and simplifying debugging.
* **Serialization:** `ErrorInfo` is designed for JSON serialization via `System.Text.Json`, with properties correctly marked (`[JsonPropertyName]`, `[JsonInclude]`, `[DataMember]`) for consistent JSON output.
* **Comprehensive Error Context:** The combination of `Category`, `Code`, `Message`, `Detail`, `Data`, `Extensions`, and `InnerErrors` provides a powerful toolkit for conveying precise and actionable error information throughout your application and to external consumers.

---

**Last Updated:** 2025-06-08 **Version:** 0.3.0
