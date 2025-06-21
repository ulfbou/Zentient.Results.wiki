# 📘 API Reference: `class` – `Zentient.Results.Result`

> **Namespace:** `Zentient.Results`
> **Assembly:** `Zentient.Results.dll`
> **Available since:** `v0.1.0`

---

## 📖 Summary

Represents the **outcome of a non-generic operation**, modeling either success with optional trace messages or failure with structured error information and semantic status.

> Implements [`IResult`](xref:Zentient.Results.IResult) as the canonical transport-neutral result abstraction for commands, workflow steps, or service actions that do not produce a return value.

---

## 🔖 Type Signature

```csharp
public sealed class Result : IResult, IEquatable<Result>
```

---

## 💡 Design Philosophy / Rationale

`Result` is the base implementation of `IResult`, purpose-built for:

* ✅ **Immutable Outcome Modeling:** All properties are read-only and safely shareable.
* 🚦 **Semantic Status Propagation:** Leverages `IResultStatus` to communicate result intent (e.g., `Success`, `Conflict`, `ValidationFailed`).
* 🧩 **Error-Centric Diagnostics:** All failure states are backed by a typed collection of `ErrorInfo` entries.
* 🧵 **Thread-Safe Construction:** Internally backed immutable collections ensure concurrency safety.
* 📦 **Serialization-Ready:** Supports `System.Text.Json`, WCF, and structured diagnostics via custom converters.

---

## 🏗️ Inheritance

```text
System.Object
   └── Zentient.Results.Result
```

---

## 📦 Properties

| Property       | Type                       | Description                                                                 |
| -------------- | -------------------------- | --------------------------------------------------------------------------- |
| `IsSuccess`    | `bool`                     | Indicates whether the result represents a successful operation.             |
| `IsFailure`    | `bool`                     | Indicates whether the operation failed (`!IsSuccess`).                      |
| `Errors`       | `IReadOnlyList<ErrorInfo>` | Immutable collection of structured errors; empty if successful.             |
| `Messages`     | `IReadOnlyList<string>`    | Optional developer-facing or trace messages.                                |
| `ErrorMessage` | `string?`                  | Message from the first error; `null` if successful.                         |
| `Status`       | `IResultStatus`            | Semantic status representing the outcome classification (e.g., `Conflict`). |

---

## 🛠️ Constructor

### `Result(IResultStatus status, IEnumerable<string>? messages = null, IEnumerable<ErrorInfo>? errors = null)`

Initializes a new instance of the `Result` class.

| Parameter  | Type                      | Description                                 |
| ---------- | ------------------------- | ------------------------------------------- |
| `status`   | `IResultStatus`           | Semantic status of the result.              |
| `messages` | `IEnumerable<string>?`    | Optional informational or success messages. |
| `errors`   | `IEnumerable<ErrorInfo>?` | Optional error list. Used in failure cases. |

---

## 🧪 Usage Example

```csharp
var result = Result.Success("User successfully registered.");

if (result)
{
    Console.WriteLine("✅ " + string.Join(", ", result.Messages));
}
else
{
    Console.WriteLine("❌ Error: " + result.ErrorMessage);
    foreach (var error in result.Errors)
        Console.WriteLine($" - {error.Code}: {error.Message}");
}
```

---

## 🧰 Static Factory Methods

| Method                    | Description                                                     |
| ------------------------- | --------------------------------------------------------------- |
| `Success(...)`            | Creates a generic success result with optional messages/status. |
| `Created(...)`            | Success result representing a resource creation.                |
| `Accepted(...)`           | Success result representing asynchronous acceptance.            |
| `NoContent(...)`          | Success result indicating no return data.                       |
| `Failure(...)`            | Failure result from one or more `ErrorInfo` instances.          |
| `Validation(...)`         | Failure with status `422 Unprocessable Entity`.                 |
| `FromException(...)`      | Converts an `Exception` into a structured failure result.       |
| `NotFound(...)`           | Failure with status `404 Not Found`.                            |
| `Unauthorized(...)`       | Failure with status `401 Unauthorized`.                         |
| `Forbidden(...)`          | Failure with status `403 Forbidden`.                            |
| `Conflict(...)`           | Failure with status `409 Conflict`.                             |
| `RequestTimeout(...)`     | Failure with status `408 Request Timeout`.                      |
| `Gone(...)`               | Failure with status `410 Gone`.                                 |
| `PreconditionFailed(...)` | Failure with status `412 Precondition Failed`.                  |
| `TooManyRequests(...)`    | Failure with status `429 Too Many Requests`.                    |
| `NotImplemented(...)`     | Failure with status `501 Not Implemented`.                      |
| `ServiceUnavailable(...)` | Failure with status `503 Service Unavailable`.                  |

---

## ⚙️ Instance Methods

| Method Signature                                                               | Description                                                    |
| ------------------------------------------------------------------------------ | -------------------------------------------------------------- |
| `GetFirstError() : IResult`                                                    | Returns a failure result containing only the first error.      |
| `OnSuccess(Action onSuccess) : IResult`                                        | Invokes action if the result is successful.                    |
| `OnFailure(Action<IReadOnlyList<ErrorInfo>> onFailure) : IResult`              | Invokes action if the result is a failure.                     |
| `Match<T>(Func<T> onSuccess, Func<IReadOnlyList<ErrorInfo>, T> onFailure) : T` | Pattern-matching API for transforming result based on outcome. |
| `Finally(Action onCompletion) : IResult`                                       | Executes finalization logic regardless of outcome.             |
| `Finally<T>(Func<T> onCompletion) : T`                                         | Returns a computed value after unconditional finalization.     |
| `MapError(Func<IReadOnlyList<ErrorInfo>, IReadOnlyList<ErrorInfo>>) : IResult` | Transforms the error list (no-op on success).                  |
| `ToString() : string`                                                          | Returns a diagnostic string representation of the result.      |
| `Equals(Result? other) : bool`                                                 | Compares two results for deep equality.                        |
| `GetHashCode() : int`                                                          | Computes a hash code based on structural members.              |
| `operator ==(Result? left, Result? right) : bool`                              | Compares two results for equality.                             |
| `operator !=(Result? left, Result? right) : bool`                              | Compares two results for inequality.                           |
| `implicit operator bool(Result result)`                                        | Allows `if (result)` syntax; true if `IsSuccess`.              |

---

## 🔐 Thread Safety

All `Result` instances are immutable and safe for concurrent use in multithreaded applications.

---

## 🧱 Immutability

* Internally backed by `readonly` fields and `init`-only collections.
* Guaranteed immutability post-construction.

---

## 📤 Serialization

| Format             | Support Details                                                              |
| ------------------ | ---------------------------------------------------------------------------- |
| `System.Text.Json` | Fully supported via custom `ResultJsonConverter`.                            |
| WCF                | Annotated with `[DataContract]` and `[DataMember]` for legacy compatibility. |

---

## 🧩 Integration and Interoperability

| Layer               | Role                                                                                   |
| ------------------- | -------------------------------------------------------------------------------------- |
| **Core Result API** | Primary non-generic implementation of `IResult`.                                       |
| **Error Model**     | Uses `ErrorInfo` for failure semantics.                                                |
| **Adapters**        | Returned by adapters in `Zentient.Endpoints.Http`, `Grpc`, and messaging transports.   |
| **Telemetry**       | Captured by `ITelemetryObserver`, supports span tagging and structured trace metadata. |
| **CQRS Pipelines**  | Returned by command handlers or middleware pipelines that do not return values.        |

---

## 📚 See Also

* [`IResult`](xref:Zentient.Results.IResult)
* [`ErrorInfo`](xref:Zentient.Results.ErrorInfo)
* [`IResultStatus`](xref:Zentient.Results.IResultStatus)
* [`Result<T>`](xref:Zentient.Results.Result{T})
* [`ResultStatuses`](xref:Zentient.Results.ResultStatuses)
* [Error and Result Architecture](link-to-docs/design-error-architecture.md)

---

## 🏷️ Tags

`#API` `#ResultModel` `#FunctionalComposition` `#Outcome` `#ErrorHandling` `#Immutable` `#TransportReady` `#ZentientCore`





























































































































































































