# 📘 API Reference: `interface` – `Zentient.Results.IResult`

> **Namespace:** `Zentient.Results`
> **Assembly:** `Zentient.Results.dll`
> **Available since:** `v0.1.0`

---

## 📖 Summary

Represents the **contract for a non-generic operation result**, describing the binary outcome of an operation—**success or failure**—along with a structured list of errors, semantic result status, and diagnostic messages.

> `IResult` is the base abstraction for failure-aware pipelines across the Zentient Framework. It enables structured error propagation, traceability, and composability in functional and protocol-oriented workflows.

---

## 🔖 Type Signature

```csharp
public interface IResult
```

---

## 💡 Design Philosophy / Rationale

`IResult` is designed to be a **transport-agnostic, failure-aware contract** that captures operational outcomes without assuming a return value. It supports cross-cutting concerns such as diagnostics, telemetry, and protocol adaptation.

### Key Principles:

* ✅ **Binary Outcome Modeling:** Separates success/failure via `IsSuccess` and `IsFailure` for intuitive branching.
* 📦 **Structured Error Representation:** Uses `ErrorInfo` to encode machine-readable and human-understandable errors.
* 🔄 **Protocol Independence:** `IResultStatus` enables mapping outcomes to HTTP, gRPC, or messaging status codes.
* 📑 **Message Separation:** General-purpose `Messages` are kept distinct from semantic `Errors` to serve logging, hints, and audits.
* 🧱 **Foundation for Composition:** Designed to support functional operations such as `Map`, `Bind`, and `Match` via implementing types.

---

## 📦 Properties

All properties in `IResult` are **read-only** and implementation-dependent. They reflect the immutable state of a result after it has been created.

### 1. `IsSuccess`

* **Type:** `bool`
* **Summary:** Indicates whether the result represents a successful outcome.
* **Behavior:** Returns `true` if no errors are present. Typically used to control branching logic.

### 2. `IsFailure`

* **Type:** `bool`
* **Summary:** Indicates whether the result represents a failure.
* **Behavior:** Inverse of `IsSuccess`. Returns `true` when one or more errors are present.

### 3. `Errors`

* **Type:** `IReadOnlyList<ErrorInfo>`
* **Summary:** Gets a structured list of errors associated with this result.
* **Behavior:** Empty if the result is successful. Each `ErrorInfo` represents a semantically meaningful failure.

### 4. `Messages`

* **Type:** `IReadOnlyList<string>`
* **Summary:** Supplementary messages describing internal actions, trace outputs, or hints.
* **Behavior:** Always present, even on success. These messages are non-semantic and not intended for automated error handling.

### 5. `ErrorMessage`

* **Type:** `string?`
* **Summary:** A shortcut to the first error’s `Message`, or `null` if the result is successful.
* **Behavior:** Often used for UI display, logs, or minimal diagnostics when the full error list is not required.

### 6. `Status`

* **Type:** `IResultStatus`
* **Summary:** Represents the semantic status of the result (e.g., `Success`, `ValidationFailed`, `Unauthorized`).
* **Behavior:** Designed for adapter use (e.g., HTTP 400, gRPC code 3) and standardized failure classification.

---

## 🧪 Usage Example

```csharp
IResult result = userService.DeleteUser(id);

if (result.IsSuccess)
{
    logger.LogInformation("User deleted successfully.");
}
else
{
    logger.LogWarning("Delete failed: {Error}", result.ErrorMessage);
    foreach (var error in result.Errors)
        logger.LogWarning(" - [{0}] {1}", error.Code, error.Message);
}
```

---

## 🧭 Semantic Layers

`IResult` supports **multi-layered semantics**, enabling flexible handling strategies depending on the consumer context:

| Layer               | Mechanism                  | Purpose                                                               |
| ------------------- | -------------------------- | --------------------------------------------------------------------- |
| **Outcome Flag**    | `IsSuccess`, `IsFailure`   | Primary binary indicator of success or failure.                       |
| **Error Context**   | `Errors`, `ErrorMessage`   | Structured, extensible metadata-rich error reporting.                 |
| **Semantic Status** | `Status` (`IResultStatus`) | Protocol-agnostic classification for mapping and telemetry.           |
| **Trace Messages**  | `Messages`                 | Logging, debugging, and UI hints not intended for control flow logic. |

---

## 🔁 Implementations

| Type                                                    | Description                                                              |
| ------------------------------------------------------- | ------------------------------------------------------------------------ |
| [`Result`](xref:Zentient.Results.Result)                | Standard non-generic implementation supporting success/failure outcomes. |
| [`Result<T>`](xref:Zentient.Results.Result{T})          | Generic version carrying a typed value alongside error context.          |
| [`HttpResult`](xref:Zentient.Endpoints.Http.HttpResult) | Transport-specific implementation for HTTP with ProblemDetails mapping.  |
| [`GrpcResult`](xref:Zentient.Endpoints.Grpc.GrpcResult) | gRPC-adapted implementation including trailers and metadata.             |

---

## ⚠️ Remarks

* `IResult` is non-generic. For value-carrying results, use [`IResult<T>`](xref:Zentient.Results.IResult{T}).
* Errors are always expressed as structured `ErrorInfo` objects—never plain strings or exceptions.
* `Messages` are **optional** but highly encouraged for traceability in CQRS, observability pipelines, or user hints.
* Implementing types should preserve immutability, thread-safety, and deterministic behavior once created.

---

## 🧩 Integration and Interoperability

`IResult` is consumed across all major Zentient Framework modules and integrates seamlessly with protocols and tooling:

| Integration Layer    | Role                                                                                            |
| -------------------- | ----------------------------------------------------------------------------------------------- |
| **Error Modeling**   | Backed by [`ErrorInfo`](xref:Zentient.Results.ErrorInfo) for complete structured error support. |
| **HTTP Adapters**    | Translated to HTTP ProblemDetails via `Zentient.Endpoints.Http.HttpResultAdapter`.              |
| **gRPC Integration** | Transformed into `Status`/`Metadata` using `GrpcResultAdapter`.                                 |
| **CQRS Pipelines**   | Used in handlers and middlewares for command/query result propagation.                          |
| **Telemetry**        | Enriched and observed via `Zentient.Telemetry.ITelemetryEnricher`.                              |

---

## 📚 See Also

* [`IResult<T>`](xref:Zentient.Results.IResult{T})
* [`ErrorInfo`](xref:Zentient.Results.ErrorInfo)
* [`Result`](xref:Zentient.Results.Result)
* [`IResultStatus`](xref:Zentient.Results.IResultStatus)
* [Result Handling Patterns](link-to-docs/patterns-result-pipelines.md)
* [Zentient Error Architecture](link-to-docs/design-error-architecture.md)

---

## 🏷️ Tags

`#API` `#ResultModel` `#FunctionalCore` `#ErrorHandling` `#Immutable` `#TransportReady` `#ZentientCore`
