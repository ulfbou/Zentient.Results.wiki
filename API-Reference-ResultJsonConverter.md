# 🧩 API Reference: `sealed class` – `Zentient.Results.Serialization.ResultJsonConverter`

```csharp
namespace Zentient.Results.Serialization
```

---

## 📖 Summary

Provides a polymorphic `System.Text.Json.Serialization.JsonConverterFactory` that serializes and deserializes `IResult`, `IResult<T>`, `Result`, and `Result<T>` instances with full fidelity, preserving status, messages, errors, and encapsulated values.

---

## 📌 Metadata

| Property      | Value                                                        |
| ------------- | ------------------------------------------------------------ |
| 📦 Assembly   | `Zentient.Results.dll`                                       |
| 👁 Visibility | `public sealed class`                                        |
| ⚙️ Base Type  | `System.Text.Json.Serialization.JsonConverterFactory`        |
| 🧱 Implements | Dynamic converter resolution for `IResult` and derived types |
| 🗂 Category   | JSON Serialization                                           |

---

## 🎯 Purpose

Enables `System.Text.Json` to:

* Serialize and deserialize `IResult` and `IResult<T>` preserving complete structure.
* Customize serialization details based on `JsonSerializerOptions`.
* Decouple serialization from concrete implementations such as `Result<T>`.
* Support transport-safe, protocol-agnostic JSON representations.

---

## 🔧 Usage

### Registering the Converter

```csharp
var options = new JsonSerializerOptions();
options.Converters.Add(new ResultJsonConverter());

string json = JsonSerializer.Serialize(Result<int>.Success(42, "OK"), options);
```

---

## 📂 Public API

### 🔹 `CanConvert(Type typeToConvert)`

```csharp
public override bool CanConvert(Type typeToConvert)
```

Determines if the converter supports the specified type.

| Parameter       | Type   | Description                   |
| --------------- | ------ | ----------------------------- |
| `typeToConvert` | `Type` | Type to verify for conversion |

| Returns | Description                             |
| ------- | --------------------------------------- |
| `true`  | If `typeToConvert` implements `IResult` |

---

### 🔹 `CreateConverter(Type typeToConvert, JsonSerializerOptions options)`

```csharp
public override JsonConverter? CreateConverter(Type typeToConvert, JsonSerializerOptions options)
```

Creates an appropriate `JsonConverter` instance for the specified result type.

| Parameter       | Type                    | Description                         |
| --------------- | ----------------------- | ----------------------------------- |
| `typeToConvert` | `Type`                  | Target type to create converter for |
| `options`       | `JsonSerializerOptions` | Serialization options               |

| Returns         | Description                                 |
| --------------- | ------------------------------------------- |
| `JsonConverter` | Converter instance or `null` if unsupported |

**Behavior:**

* Returns `ResultGenericJsonConverter<T>` for generic types (`Result<T>`, `IResult<T>`).
* Returns `ResultNonGenericJsonConverter` for non-generic types (`Result`, `IResult`).
* Returns `null` for unsupported types.

---

## 🔍 Internal Converters Overview

### 🧱 `ResultGenericJsonConverter<T> : JsonConverter<Result<T>>`

Supports full serialization/deserialization of `Result<T>` including fields:

* `value`
* `isSuccess`
* `isFailure`
* `status`
* `messages`
* `errors`
* `errorMessage` (optional)

---

### 🧱 `ResultNonGenericJsonConverter : JsonConverter<Result>`

Handles `Result` serialization excluding `value` property but including all other common fields.

---

## ⚠️ Important Notes

* Avoid multiple registrations of `ResultJsonConverter` in different `JsonSerializerOptions` instances.
* Honors camelCase naming via configured `PropertyNamingPolicy`.
* Gracefully handles partial or unknown fields during deserialization.

---

## 🧪 Example JSON Output

```json
{
  "value": 100,
  "isSuccess": true,
  "status": { "code": 0, "description": "Success" },
  "messages": ["Completed successfully"]
}
```

---

## ✅ Best Practices

| Scenario                    | Recommendation                                                |
| --------------------------- | ------------------------------------------------------------- |
| ASP.NET Core Serialization  | Add `ResultJsonConverter` to `JsonOptions.Converters`         |
| Polymorphic Deserialization | Use `IResult` as the contract/interface type                  |
| Custom Naming Policies      | Configure `PropertyNamingPolicy = JsonNamingPolicy.CamelCase` |
