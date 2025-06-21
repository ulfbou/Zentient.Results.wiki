# 📘 API Reference: `interface` – `Zentient.Results.IResult<T>`

> **Namespace:** `Zentient.Results`
> **Assembly:** `Zentient.Results.dll`
> **Available since:** `v0.1.0`

---

## 📖 Summary

Represents the **typed result of an operation**, encapsulating either a successful value of type `T` or a structured failure described by one or more `ErrorInfo` instances.

> `IResult<T>` extends [`IResult`](xref:Zentient.Results.IResult), enriching it with a strongly-typed success payload and fluent composition capabilities (`Map`, `Bind`, `Match`), enabling powerful functional workflows and transport-agnostic result modeling.

---

## 🔖 Type Signature

```csharp
public interface IResult<T> : IResult
```

---

## 💡 Design Philosophy / Rationale

`IResult<T>` provides a **type-safe, immutable contract** for expressing success with a value or failure with detailed error context. It is optimized for use across domain logic, CQRS, service boundaries, and transport adapters.

### Key Principles:

* 🧱 **Composable Abstraction:** Enables fluent chaining and transformation via functional methods (`Map`, `Bind`, `Tap`, `Match`).
* 🔐 **Safe Value Access:** Avoids nullable ambiguity with `GetValueOrThrow()` and fallback strategies like `GetValueOrDefault()`.
* ⚠️ **Explicit Failure Modeling:** All errors are structured and machine-readable (`ErrorInfo`), avoiding exceptions for control flow.
* 📦 **Separation of Concerns:** Combines error semantics, messages, and value into a single, cohesive model.
* 📈 **Observability-Ready:** Integrates with telemetry, trace enrichment, and CQRS pipelines.

---

## 📦 Members

### 1. `Value`

* **Type:** `T?`
* **Summary:** Gets the successful result value, or `null` if the result represents a failure.
* **Remarks:** Prefer using `GetValueOrThrow()` to avoid null-safety risks.

---

### 2. `GetValueOrThrow()`

* **Signature:** `T GetValueOrThrow()`
* **Summary:** Returns the value if the result is successful; otherwise throws an exception with the first error message.

---

### 3. `GetValueOrThrow(string message)`

* **Signature:** `T GetValueOrThrow(string message)`
* **Summary:** Same as above, but allows specifying a custom exception message.

---

### 4. `GetValueOrThrow(Func<Exception> exceptionFactory)`

* **Signature:** `T GetValueOrThrow(Func<Exception> exceptionFactory)`
* **Summary:** Throws a custom exception provided by the factory if the result is a failure.

---

### 5. `GetValueOrDefault(T fallback)`

* **Signature:** `T GetValueOrDefault(T fallback)`
* **Summary:** Returns the value if present; otherwise returns the specified fallback.

---

### 6. `Map<U>(Func<T, U> selector)`

* **Signature:** `IResult<U> Map<U>(Func<T, U> selector)`
* **Summary:** Projects the success value into a new result type if successful; propagates errors otherwise.

---

### 7. `Bind<U>(Func<T, IResult<U>> binder)`

* **Signature:** `IResult<U> Bind<U>(Func<T, IResult<U>> binder)`
* **Summary:** Performs monadic composition by chaining a result-producing operation on success.

---

### 8. `Tap(Action<T> onSuccess)`

* **Signature:** `IResult<T> Tap(Action<T> onSuccess)`
* **Summary:** Executes an action if successful, returning the original result unchanged.

---

### 9. `OnSuccess(Action<T> action)`

* **Signature:** `IResult<T> OnSuccess(Action<T> action)`
* **Summary:** Alias of `Tap`. Executes the action only if the result is successful.

---

### 10. `OnFailure(Action<IReadOnlyList<ErrorInfo>> action)`

* **Signature:** `IResult<T> OnFailure(Action<IReadOnlyList<ErrorInfo>> action)`
* **Summary:** Executes the action only if the result is a failure.

---

### 11. `Match<U>(Func<T, U> onSuccess, Func<IReadOnlyList<ErrorInfo>, U> onFailure)`

* **Signature:** `U Match<U>(Func<T, U> onSuccess, Func<IReadOnlyList<ErrorInfo>, U> onFailure)`
* **Summary:** Reduces the result into a unified output based on success or failure.

---

## 🧪 Usage Example

```csharp
IResult<User> result = userService.TryGetUser(userId);

var displayName = result
    .Map(user => user.FullName)
    .GetValueOrDefault("Anonymous");

result.OnFailure(errors =>
{
    foreach (var error in errors)
        Console.WriteLine($"Error: {error.Code} - {error.Message}");
});
```

---

## 🧭 Semantic Layers

`IResult<T>` builds on `IResult` by adding a **fourth semantic layer** for value propagation:

| Layer               | Mechanism                       | Purpose                                                         |
| ------------------- | ------------------------------- | --------------------------------------------------------------- |
| **Outcome Flag**    | `IsSuccess`, `IsFailure`        | High-level boolean indicator of operational success or failure. |
| **Error Context**   | `Errors`, `ErrorMessage`        | Structured, extensible semantic errors (`ErrorInfo`).           |
| **Semantic Status** | `Status` (`IResultStatus`)      | Protocol-neutral classification for mapping and observability.  |
| **Value**           | `Value`, `Map`, `Bind`, `Match` | Typed payload and functional composition on success.            |

---

## ⚠️ Remarks

* `IResult<T>` should always be **treated as immutable**—implementations must not mutate once created.
* Avoid accessing `Value` directly; prefer `GetValueOrThrow()` or the `Match()` pattern to ensure safety.
* Use `Bind` for safe chaining of dependent operations that may fail.
* `Match` is ideal for transforming the result into a final output (e.g., HTTP response, DTO, view model).

---

## 🔁 Implementations

| Type                                                       | Description                                                             |
| ---------------------------------------------------------- | ----------------------------------------------------------------------- |
| [`Result<T>`](xref:Zentient.Results.Result{T})             | Standard immutable implementation for typed success/failure.            |
| [`HttpResult<T>`](xref:Zentient.Endpoints.Http.HttpResult) | Adapter for HTTP transport, including automatic ProblemDetails mapping. |
| [`GrpcResult<T>`](xref:Zentient.Endpoints.Grpc.GrpcResult) | gRPC-compatible variant carrying trailers and status metadata.          |

---

## 🧩 Integration and Interoperability

| Layer               | Role                                                                                         |
| ------------------- | -------------------------------------------------------------------------------------------- |
| **Error Semantics** | Backed by [`ErrorInfo`](xref:Zentient.Results.ErrorInfo) for detailed and structured errors. |
| **CQRS Pipelines**  | Used in Zentient-compatible `IRequestHandler<T, IResult<T>>` patterns for predictable flow.  |
| **HTTP & gRPC**     | Adapted into status responses with structured payloads (e.g., ProblemDetails, gRPC Status).  |
| **Telemetry**       | Enriched via `Zentient.Telemetry.ITelemetryEnricher` for spans, metrics, and diagnostics.    |

---

## 📚 See Also

* [`IResult`](xref:Zentient.Results.IResult)
* [`Result<T>`](xref:Zentient.Results.Result{T})
* [`ErrorInfo`](xref:Zentient.Results.ErrorInfo)
* [`IResultStatus`](xref:Zentient.Results.IResultStatus)
* [Functional Result Composition](link-to-docs/patterns-functional-result.md)
* [Zentient Error Architecture](link-to-docs/design-error-architecture.md)

---

## 🏷️ Tags

`#API` `#GenericResult` `#FunctionalCore` `#Composable` `#ErrorModel` `#TransportReady` `#ZentientCore`
