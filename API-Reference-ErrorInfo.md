# 📘 API Reference: `class` – `Zentient.Results.ErrorInfo`

> **Namespace:** `Zentient.Results`
> **Assembly:** `Zentient.Results.dll`
> **Available since:** `v0.1.0`

---

## 📖 Summary

Represents an **immutable, structured data model for error representation** within the Zentient Framework.

`ErrorInfo` encodes both human- and machine-readable error information, enabling precise diagnostics, structured transport adaptation (e.g., Problem Details, gRPC Metadata), and consistent programmatic handling across boundaries.

---

## 💡 Design Philosophy / Rationale

`ErrorInfo` is designed as a **sealed, immutable reference type** that provides a consistent and extensible structure for representing failure conditions across protocols and domains.

Key design goals:

* ✅ **Immutability:** Leveraging `init`-only properties and immutable collections (`IImmutableDictionary`, `IImmutableList`) guarantees that once created, an instance’s state never changes.
* 🌐 **Structured Error Composition:** Combines high-level semantics (`Category`), precise machine identifiers (`Code`), user-facing messages (`Message`, `Detail`), and extensibility (`Metadata`, `InnerErrors`).
* 🔄 **Serialization Friendly:** Supports both `System.Text.Json` and `[DataContract]`-based serializers for interoperability with legacy systems and modern APIs.
* 📊 **Observability-Aligned:** Integrates seamlessly with telemetry pipelines, correlation IDs, structured logging, and standards like RFC 7807 and OpenTelemetry.

---

## 🔖 Type Signature

```csharp
[DataContract]
public sealed class ErrorInfo : IEquatable<ErrorInfo>
```

---

## 📦 Properties

| Property      | Type                                    | Description                                                          |
| ------------- | --------------------------------------- | -------------------------------------------------------------------- |
| `Category`    | `ErrorCategory`                         | Broad semantic classification of the error.                          |
| `Code`        | `string`                                | Stable, machine-readable identifier for the error type.              |
| `Message`     | `string`                                | Concise, human-readable summary.                                     |
| `Detail`      | `string?`                               | Optional verbose description of this specific error occurrence.      |
| `Metadata`    | `IImmutableDictionary<string, object?>` | Optional structured key-value context for extensions.                |
| `InnerErrors` | `IImmutableList<ErrorInfo>`             | Optional nested errors representing multiple or hierarchical issues. |

All properties are initialized via constructor or static factory and are immutable after creation.

---

## 🏗️ Constructors

### 🧱 Full Constructor

```csharp
public ErrorInfo(
    ErrorCategory category,
    string code,
    string message,
    string? detail = null,
    IDictionary<string, object?>? metadata = null,
    IEnumerable<ErrorInfo>? innerErrors = null)
```

* **Purpose:** Explicit, low-level control for full initialization.
* **Immutability Guarantee:** Input `metadata` and `innerErrors` are copied into immutable equivalents.
* **Remarks:** `code` and `message` must be non-null and non-empty.

### 📎 Common Overloads

```csharp
public ErrorInfo(ErrorCategory category, string code, string message)
public ErrorInfo(ErrorCategory category, string code, string message, string detail)
```

Use these when no `metadata` or `innerErrors` are needed.

---

## 🏭 Static Factory Methods

### ⚙️ `General(...)`

```csharp
public static ErrorInfo General(
    string code,
    string message,
    string? detail = null,
    IDictionary<string, object?>? metadata = null,
    IEnumerable<ErrorInfo>? innerErrors = null)
```

Creates an error with `ErrorCategory.General`.

---

### 🧪 `Validation(...)`

```csharp
public static ErrorInfo Validation(
    string code,
    string message,
    string? detail = null,
    IDictionary<string, object?>? metadata = null,
    IEnumerable<ErrorInfo>? innerErrors = null)
```

Designed for single or aggregated validation errors.

---

### 🔍 `NotFound(...)`

```csharp
public static ErrorInfo NotFound(
    string code,
    string message,
    string? detail = null,
    IDictionary<string, object?>? metadata = null)
```

Indicates missing resources, typically mapped to 404 HTTP semantics.

---

### 🔐 `Authentication(...)`

```csharp
public static ErrorInfo Authentication(
    string code,
    string message,
    string? detail = null,
    IDictionary<string, object?>? metadata = null)
```

Handles identity verification failures (e.g., expired token).

---

### 🔒 `Authorization(...)`

```csharp
public static ErrorInfo Authorization(
    string code,
    string message,
    string? detail = null,
    IDictionary<string, object?>? metadata = null)
```

Handles permission-related errors (e.g., forbidden access).

---

### ⚔️ `Conflict(...)`

```csharp
public static ErrorInfo Conflict(
    string code,
    string message,
    string? detail = null,
    IDictionary<string, object?>? metadata = null)
```

Used to represent state or business rule conflicts.

---

### 🧨 `FromException(...)`

```csharp
public static ErrorInfo FromException(
    Exception exception,
    string? code = null,
    string? message = null,
    IDictionary<string, object?>? metadata = null,
    ErrorCategory category = ErrorCategory.Exception)
```

Creates a structured `ErrorInfo` from a .NET `Exception`, extracting relevant properties into metadata (e.g., `Type`, `Message`, `StackTrace`).

---

## 🧪 Examples

```csharp
// Basic construction
var error = new ErrorInfo(ErrorCategory.Validation, "MissingField", "The field is required.");

// Factory method for validation
var valError = ErrorInfo.Validation("InvalidFormat", "Email is not valid.");

// Aggregated validation
var compound = ErrorInfo.Validation("InvalidForm", "Multiple fields invalid.", innerErrors: new[] {
    ErrorInfo.Validation("FirstName", "First name required."),
    ErrorInfo.Validation("Age", "Age must be greater than 0.")
});

// From exception
try {
    throw new InvalidOperationException("Unexpected error!");
} catch (Exception ex) {
    var exError = ErrorInfo.FromException(ex, code: "Unexpected", message: "Operation failed.");
}
```

---

## ⚠️ Remarks

* **Immutability:** Guaranteed via `init`-only setters and immutable collections.
* **Serialization Support:** Compatible with `System.Text.Json` and `DataContractSerializer`.
* **Extensibility:** `Metadata` provides arbitrary contextual information (e.g., field errors, trace IDs).
* **Hierarchy Support:** `InnerErrors` enables aggregation for composite error scenarios.
* **Transport Mapping:** Designed to support ProblemDetails (HTTP), gRPC, messaging protocols, and telemetry enrichment.

---

## 🧩 Integration and Interoperability

| Domain            | Integration                                                         |
| ----------------- | ------------------------------------------------------------------- |
| 🔗 Results        | Implements `IError`, used by all `IResult` implementations.         |
| 🌐 HTTP Layer     | Used in `HttpErrorAdapter` to serialize errors into RFC 7807.       |
| 📊 Telemetry      | Injected into logs, spans, and metrics by `ITelemetryEnricher`.     |
| 🔌 Cross-Protocol | Compatible with gRPC Status.Metadata, REST APIs, and OpenTelemetry. |

---

## 📚 See Also

* [`ErrorCategory`](xref:Zentient.Results.ErrorCategory)
* [`IResult`](xref:Zentient.Results.IResult)
* [`ErrorCodes`](xref:Zentient.Results.ErrorCodes)
* [Error Architecture](link-to-docs/design-error-architecture.md)

---

## 🏷️ Tags

`#ErrorHandling` `#Immutable` `#TelemetryReady` `#JsonCompatible` `#RFC7807` `#IResultCore`

**Last Updated:** 2025-06-21 **Version:** 0.4.0
