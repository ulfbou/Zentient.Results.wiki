# 📘 API Reference: `class` – `Zentient.Results.Result<T>`

> **Namespace:** `Zentient.Results`
> **Assembly:** `Zentient.Results.dll`
> **Available since:** `v0.1.0`

---

## 📖 Summary

Represents the **outcome of an operation returning a value of type `T`**, modeling success with an encapsulated value or failure with detailed structured errors and semantic status.

> Extends [`Result`](xref:Zentient.Results.Result), adding typed value support and functional monadic operations such as `Map`, `Bind`, and `Match`.

---

## 🔖 Type Signature

```csharp
public sealed class Result<T> : Result, IResult<T>, IEquatable<Result<T>>
```

---

## 🧩 Design Principles

* ✅ **Immutable and Thread-Safe:** All properties are readonly and internally backed by immutable collections.
* 🎯 **Semantic Outcome:** Uses `IResultStatus` to describe result intent independent of transport protocols.
* 🧱 **Error-Rich Failures:** Encapsulates structured failure details using `ErrorInfo`.
* 🔗 **Monadic Functional API:** Supports fluent composition with `Map`, `Bind`, `Match`, and side-effect methods like `Tap`.
* 📦 **Serialization-Ready:** Fully compatible with `System.Text.Json` and legacy WCF serialization.

---

## 🛠️ Constructor

```csharp
internal Result(
    T? value,
    IResultStatus status,
    IEnumerable<string>? messages = null,
    IEnumerable<ErrorInfo>? errors = null)
```

| Parameter  | Type                      | Description                                 |
| ---------- | ------------------------- | ------------------------------------------- |
| `value`    | `T?`                      | The encapsulated success value (nullable).  |
| `status`   | `IResultStatus`           | Semantic status describing the result.      |
| `messages` | `IEnumerable<string>?`    | Optional informational or success messages. |
| `errors`   | `IEnumerable<ErrorInfo>?` | Optional structured error collection.       |

---

## 📥 Static Factory Methods

| Method                                                                                 | Description                                                         |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `Success(T value, IResultStatus? status = null, IEnumerable<string>? messages = null)` | Creates a successful result encapsulating a value.                  |
| `Success(T value, string? message)`                                                    | Creates a success result with a single message.                     |
| `Created(...)`, `Accepted(...)`, `Ok(...)`, `NoContent(...)`                           | Semantically named success constructors aligned with HTTP statuses. |
| `Failure(T? value, ErrorInfo error, IResultStatus? status = null)`                     | Creates a failure with an optional value and single error.          |
| `Failure(ErrorInfo error, IResultStatus? status = null)`                               | Failure with no value and a single error.                           |
| `Failure(T? value, IEnumerable<ErrorInfo> errors, ...)`                                | Failure with multiple errors and optional value.                    |
| `Validation(...)`                                                                      | Failure with 422 Unprocessable Entity status.                       |
| `NotFound(...)`, `Unauthorized(...)`, `Forbidden(...)`, `Conflict(...)`                | Failure results with standard HTTP-aligned statuses.                |
| `FromException(...)`                                                                   | Creates a failure result from an exception.                         |

---

## 🔁 Functional and Monadic Methods

| Method      | Signature                                                                         | Description                                               |
| ----------- | --------------------------------------------------------------------------------- | --------------------------------------------------------- |
| `Map<U>`    | `IResult<U> Map<U>(Func<T, U> selector)`                                          | Projects successful value to a new result.                |
| `Bind<U>`   | `IResult<U> Bind<U>(Func<T, IResult<U>> binder)`                                  | Chains dependent result-producing operations.             |
| `Tap`       | `IResult<T> Tap(Action<T> onSuccess)`                                             | Executes side effect on success, returns original result. |
| `OnSuccess` | `IResult<T> OnSuccess(Action<T> action)`                                          | Executes action on success.                               |
| `OnFailure` | `IResult<T> OnFailure(Action<IReadOnlyList<ErrorInfo>> action)`                   | Executes action on failure.                               |
| `Match<U>`  | `U Match<U>(Func<T, U> onSuccess, Func<IReadOnlyList<ErrorInfo>, U> onFailure)`   | Transforms the result into a value.                       |
| `Finally`   | `IResult<T> Finally(Action onCompletion)`<br>`U Finally<U>(Func<U> onCompletion)` | Executes code regardless of result outcome.               |

---

## 📤 Value Access Methods

| Method                                     | Description                                 |
| ------------------------------------------ | ------------------------------------------- |
| `GetValueOrThrow()`                        | Returns the value or throws if failure.     |
| `GetValueOrThrow(string message)`          | Throws with a custom exception message.     |
| `GetValueOrThrow(Func<Exception> factory)` | Throws a custom exception.                  |
| `GetValueOrDefault(T fallback)`            | Returns the value or a fallback on failure. |

---

## ⚖️ Equality and Hashing

| Member                     | Description                             |
| -------------------------- | --------------------------------------- |
| `Equals(Result<T>? other)` | Performs structural equality check.     |
| `GetHashCode()`            | Computes a hash code based on state.    |
| `==` / `!=` operators      | Compares result instances structurally. |

---

## 📦 Implicit Conversion

```csharp
public static implicit operator Result<T>(T value)
```

Allows implicit conversion from a value of type `T` to a successful `Result<T>` instance.

---

## 🧪 Properties

| Name                    | Type                                                                     | Description                                               |
| ----------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------- |
| `Value`                 | `T?`                                                                     | The encapsulated success value.                           |
| Inherited from `Result` | `IsSuccess`, `IsFailure`, `Status`, `Errors`, `Messages`, `ErrorMessage` | See [`Result`](xref:Zentient.Results.Result) for details. |

---

## 🧾 ToString()

Returns a string representing the result state, including the value, status, and messages or errors.

---

## 🔁 Serialization

| Format       | Support Details                                                                         |
| ------------ | --------------------------------------------------------------------------------------- |
| JSON         | Fully compatible with `System.Text.Json` via `ResultJsonConverter`                      |
| DataContract | Supported for legacy WCF integration via `[DataContract]` and `[DataMember]` attributes |

---

## 🧪 Usage Example

```csharp
var result = Result<int>.Success(42, "Operation completed successfully.");

if (result.IsSuccess)
{
    Console.WriteLine($"Value: {result.Value}");
}

var stringResult = result.Map(x => x.ToString());
```

---

## 🧠 Remarks

* `Result<T>` is designed for **type-safe, functional result handling** in all layers of an application, including CQRS and distributed systems.
* Prefer `Match` or `Map` over direct `Value` access for safe error handling.
* All instances are immutable and thread-safe.
* Supports rich, composable error and status propagation.

---

## 📚 See Also

* [`Result`](xref:Zentient.Results.Result)
* [`IResult<T>`](xref:Zentient.Results.IResult{T})
* [`ErrorInfo`](xref:Zentient.Results.ErrorInfo)
* [`IResultStatus`](xref:Zentient.Results.IResultStatus)
* [Functional Result Patterns](link-to-docs/patterns-functional-result.md)

---

## 🏷️ Tags

`#API` `#GenericResult` `#FunctionalProgramming` `#ErrorHandling` `#Monadic` `#ZentientCore`
