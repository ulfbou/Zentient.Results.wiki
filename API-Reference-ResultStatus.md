# API Reference: ResultStatus

This document provides a detailed reference for `ResultStatus`, a core struct within the Zentient.Results library.

---

## 1. ResultStatus

### 1.1. Overview

* **Namespace:** `Zentient.Results`
* **Type:** `readonly struct`
* **Summary:** A concrete, immutable implementation of `IResultStatus` that represents the high-level status of an operation's outcome. It encapsulates a numerical code (often aligning with HTTP status codes) and a human-readable description.

### 1.2. Design Philosophy / Rationale

`ResultStatus` is designed as a `readonly struct` to guarantee immutability, ensuring that once a status is created, its code and description cannot change. This enhances predictability and thread-safety. By implementing `IEquatable<ResultStatus>`, it supports reliable value-based comparisons, which is crucial for consistently checking and reacting to different operation outcomes within an application.

### 1.3. Inheritance / Implementation

* **Implements:** `IResultStatus`, `IEquatable<ResultStatus>`

---

## 2. Constructors

### 2.1. Main Constructor

* **Signature:** `public ResultStatus(int code, string description)`
* **Summary:** Initializes a new instance of the `ResultStatus` struct.
* **Parameters:**
    * `code` (`int`): The numerical code for the status.
    * `description` (`string`): The human-readable description of the status.
* **Example Usage:**
    ```csharp
    ResultStatus customStatus = new ResultStatus(1000, "ProcessingAccepted");
    ```

---

## 3. Properties

### 3.1. `Code`

* **Type:** `int`
* **Summary:** Gets the numerical code representing the status of the operation.
* **Behavior:** This value is set during construction and is immutable. It's used to define the nature of the status, particularly whether a `Result` is considered `IsSuccess` (typically 2xx codes) or `IsFailure`.

### 3.2. `Description`

* **Type:** `string`
* **Summary:** Gets a human-readable description of the status.
* **Behavior:** Provides a concise textual explanation corresponding to the `Code`. This value is set during construction and is immutable.

---

## 4. Methods / Factory Methods

### 4.1. `Custom(int code, string description)`

* **Signature:** `public static ResultStatus Custom(int code, string description)`
* **Summary:** Creates a new custom `ResultStatus` instance.
* **Parameters:**
    * `code` (`int`): The custom numerical code.
    * `description` (`string`): The custom human-readable description.
* **Return Value:** (`ResultStatus`): A new `ResultStatus` instance with the specified custom code and description.
* **Example Usage:**
    ```csharp
    IResultStatus fileLockedStatus = ResultStatus.Custom(8001, "FileLockedByAnotherProcess");
    ```

### 4.2. `FromHttpStatusCode(int statusCode)`

* **Signature:** `public static IResultStatus FromHttpStatusCode(int statusCode)`
* **Summary:** Creates or retrieves an `IResultStatus` instance corresponding to a given HTTP status code.
* **Parameters:**
    * `statusCode` (`int`): The HTTP status code (e.g., 200, 404, 500).
* **Return Value:** (`IResultStatus`): An `IResultStatus` instance. If a predefined status matching the `statusCode` exists in `ResultStatuses`, that instance is returned. Otherwise, a new `CustomResultStatus` is created with the provided `statusCode` and its standard HTTP description.
* **Example Usage:**
    ```csharp
    IResultStatus notFoundStatus = ResultStatus.FromHttpStatusCode(404); // Equivalent to ResultStatuses.NotFound
    IResultStatus serverErrorStatus = ResultStatus.FromHttpStatusCode(500); // Equivalent to ResultStatuses.Error
    IResultStatus tempRedirect = ResultStatus.FromHttpStatusCode(307); // Creates a new custom status for 307
    ```

### 4.3. `ToString()`

* **Signature:** `public override string ToString()`
* **Summary:** Returns a string representation of the current `ResultStatus` instance.
* **Behavior:** Formats the status as `(Code) Description`.
* **Example Usage:**
    ```csharp
    ResultStatus status = new ResultStatus(200, "OK");
    Console.WriteLine(status.ToString()); // Output: (200) OK
    ```

---

## 5. Operators

### 5.1. `==` Operator

* **Signature:** `public static bool operator ==(ResultStatus? left, ResultStatus? right)`
* **Summary:** Compares two `ResultStatus` instances for equality.
* **Behavior:** Returns `true` if both instances are `null`, or if both instances are not `null` and their `Code` and `Description` properties are equal.

### 5.2. `!=` Operator

* **Signature:** `public static bool operator !=(ResultStatus? left, ResultStatus? right)`
* **Summary:** Compares two `ResultStatus` instances for inequality.
* **Behavior:** Returns `true` if the `==` operator returns `false`.

---

## 7. Remarks / Additional Notes

* **Value Equality:** `ResultStatus` explicitly implements `IEquatable<ResultStatus>`, ensuring that two `ResultStatus` objects are considered equal if their `Code` and `Description` are identical, regardless of their reference in memory. This is crucial for reliable comparisons.
* **Integration with `ResultStatuses`:** While `ResultStatus` can be instantiated directly, it's often more convenient and consistent to use the predefined static instances provided by the `ResultStatuses` class (e.g., `ResultStatuses.Success`, `ResultStatuses.BadRequest`). The `FromHttpStatusCode` method bridges dynamic HTTP status codes with the static `ResultStatuses` registry.

---

**Last Updated:** 2025-06-08 **Version:** 0.3.0
