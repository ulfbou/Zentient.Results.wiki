# 📘 API Reference: `interface` – `IResult<T>`

> **Namespace:** `Zentient.Results`
> **Assembly:** `Zentient.Results.dll`
> **Available since:** `v0.1.0`

---

## 📖 Summary

Represents a **generic result type** that combines binary success/failure semantics with an optional **typed value** for successful outcomes, alongside structured errors, messages, and semantic status.

> *`IResult<T>` is the standard abstraction for returning value-rich results while preserving error-awareness, observability, and transport-agnostic semantics.*

---

## 💡 Design Philosophy / Rationale

`IResult<T>` builds upon the `IResult` interface by introducing a **typed success value** (`T`). It enables **pure functional result composition** while allowing full propagation of structured error information and status metadata.

Key principles include:

* 🧰 **Composability with Typed Values** — Enables fluent `Map`, `Bind`, and monadic operations.
* 📦 **Structured Failure Modeling** — Inherits all capabilities of `IResult`.
* 🧪 **Observability-Ready** — Includes `Messages` for diagnostics and telemetry pipelines.
* 🔗 **Interoperability** — Compatible with transport adapters and protocol-mapped status models.
* 🔒 **Immutability by Contract** — Result objects are intended to be read-only after creation.

---

## 🔖 Type Signature

```csharp
public interface IResult<T> : IResult
```

---

## 📦 Properties

### 1. `Value`

* **Type:** `T`
* **Summary:** The value returned by the operation if it succeeded.
* **Behavior:** Only populated when `IsSuccess` is `true`. May throw if accessed when `IsFailure` is `true`.
* **Remarks:** Safe extraction should use `.Unwrap()` or `.GetValueOrDefault(...)` extension methods.

### Inherited Properties from `IResult`

Refer to [`IResult`](xref:Zentient.Results.IResult) for:

* `IsSuccess` (`bool`)
* `IsFailure` (`bool`)
* `Errors` (`IReadOnlyList<ErrorInfo>`)
* `Messages` (`IReadOnlyList<string>`)
* `ErrorMessage` (`string?`)
* `Status` (`IResultStatus`)

---

## 🔧 Methods (Extension-Based Functional API)

Extension methods available for `IResult<T>` (see `ResultTransformationExtensions`):

| Method                   | Description                                                                   |
| ------------------------ | ----------------------------------------------------------------------------- |
| `Map<TIn, TOut>(...)`    | Transforms the value of a successful result to a new type.                    |
| `Bind<TIn, TOut>(...)`   | Applies a result-returning function to a successful result.                   |
| `Then<TIn>(...)`         | Executes an action if the result is successful; otherwise propagates failure. |
| `GetValueOrDefault(...)` | Returns the result's value or a fallback default.                             |
| `Unwrap()`               | Extracts the value or throws if the result is a failure.                      |

---

## 🧪 Usage Examples

```csharp
IResult<User> result = userService.GetUserById(id);

if (result.IsSuccess)
{
    var user = result.Value;
    Console.WriteLine($"Welcome, {user.FullName}!");
}
else
{
    logger.LogError("User fetch failed: {0}", result.ErrorMessage);
}
```

Composition example:

```csharp
var userDisplayResult = userService.GetUserById(id)
    .Map(user => user.FullName)
    .Bind(name => emailService.SendWelcomeEmail(name));
```

---

## 🧭 Semantic Layers

| Layer               | Member(s)                | Purpose                                                     |
| ------------------- | ------------------------ | ----------------------------------------------------------- |
| **Outcome Flag**    | `IsSuccess`, `IsFailure` | Primary success/failure indicator.                          |
| **Value**           | `Value`, `Map`, `Bind`   | Access and transformation of typed results.                 |
| **Error Context**   | `Errors`, `ErrorMessage` | Structured diagnostics and failure analysis.                |
| **Semantic Status** | `Status`                 | Status-driven protocol interoperability (e.g., HTTP, gRPC). |
| **Trace Messages**  | `Messages`               | Hints, logs, and audit trail data.                          |

---

## 🔁 Implementations

| Type                                                          | Description                                       |
| ------------------------------------------------------------- | ------------------------------------------------- |
| [`Result<T>`](xref:Zentient.Results.Result{T})                | Default generic result implementation.            |
| [`HttpResult<T>`](xref:Zentient.Endpoints.Http.HttpResult{T}) | HTTP-specific typed result using ProblemDetails.  |
| [`GrpcResult<T>`](xref:Zentient.Endpoints.Grpc.GrpcResult{T}) | Typed result with gRPC code and trailer metadata. |

---

## ⚠️ Remarks

* Always check `IsSuccess` before accessing `Value`.
* Use `.Unwrap()` with caution: it throws on failure.
* Supports **fluent error-aware pipelines** in CQRS, service layers, and adapters.
* Suitable for **async-first design** using `Task<IResult<T>>` or `ValueTask<IResult<T>>`.

---

## 🧩 Integration and Interoperability

| Layer               | Role                                                                 |
| ------------------- | -------------------------------------------------------------------- |
| **CQRS Handlers**   | Used as a return type for queries and commands with typed outputs.   |
| **Adapters**        | Adapted via `HttpResultAdapter<T>`, `GrpcResultAdapter<T>`.          |
| **Observability**   | Messages enriched by `Zentient.Telemetry.ITelemetryEnricher`.        |
| **Functional APIs** | Consumed by `Map`, `Bind`, `Then`, and other transformation methods. |

---

## 📚 See Also

* [`IResult`](xref:Zentient.Results.IResult)
* [`Result<T>`](xref:Zentient.Results.Result{T})
* [`ErrorInfo`](xref:Zentient.Results.ErrorInfo)
* [`ResultTransformationExtensions`](xref:Zentient.Results.ResultTransformationExtensions)
* [`IResultStatus`](xref:Zentient.Results.IResultStatus)

---

## 🏷️ Tags

`#API` `#GenericResult` `#FunctionalCore` `#Immutable` `#FluentAPI` `#ErrorHandling` `#TypedResults` `#ZentientCore`

---

**Last Updated:** 2025-06-21
**Version:** 0.4.0
