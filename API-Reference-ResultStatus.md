# 🧩 `ResultStatus` API Reference

```csharp
namespace Zentient.Results
```

---

## 📘 Summary

`ResultStatus` is the default, immutable implementation of `IResultStatus`. It encapsulates an integer `Code` and a descriptive `Description` representing the outcome of a result operation. Supports equality, comparisons, HTTP status translation, and custom status creation.

---

## 📌 Metadata

| Property      | Value                                       |
| ------------- | ------------------------------------------- |
| 📦 Assembly   | `Zentient.Results.dll`                      |
| 👁 Visibility | `public readonly struct`                    |
| 🧱 Implements | `IResultStatus`, `IEquatable<ResultStatus>` |
| 📌 Namespace  | `Zentient.Results`                          |

---

## 🧾 Properties

| Name          | Type     | Description                         |
| ------------- | -------- | ----------------------------------- |
| `Code`        | `int`    | Numeric identifier of the status.   |
| `Description` | `string` | Human-readable textual description. |

---

## 🛠️ Constructors

### `ResultStatus(int code, string description)`

| Parameter     | Type     | Description                    |
| ------------- | -------- | ------------------------------ |
| `code`        | `int`    | Numeric status code.           |
| `description` | `string` | Textual description of status. |

> Initializes a new `ResultStatus` instance with the specified code and description.

---

## 🧪 Static Methods

### `ResultStatus.Custom(int code, string description)`

Creates a custom user-defined status.

| Parameter     | Type     | Description         |
| ------------- | -------- | ------------------- |
| `code`        | `int`    | Custom status code. |
| `description` | `string` | Custom description. |

| Returns                                                  | `ResultStatus` |
| -------------------------------------------------------- | -------------- |
| New status instance with specified code and description. |                |

---

### `IResultStatus.FromHttpStatusCode(int statusCode)`

Maps an HTTP status code to an `IResultStatus`.

| Parameter    | Type  | Description              |
| ------------ | ----- | ------------------------ |
| `statusCode` | `int` | HTTP status code to map. |

| Returns                                 | `IResultStatus` |
| --------------------------------------- | --------------- |
| Corresponding `IResultStatus` instance. |                 |

> Uses `HttpStatusCode.ToString()` for description and delegates to `ResultStatuses.GetStatus`.

---

## 🔁 Overridden Members

| Method                 | Returns  | Description                                        |
| ---------------------- | -------- | -------------------------------------------------- |
| `ToString()`           | `string` | Returns `(Code) Description` format.               |
| `Equals(object?)`      | `bool`   | Compares with an object for equality.              |
| `Equals(ResultStatus)` | `bool`   | Compares with another `ResultStatus`.              |
| `GetHashCode()`        | `int`    | Generates hash code from `Code` and `Description`. |

---

## ⚖️ Operators

| Operator | Returns | Description                            |
| -------- | ------- | -------------------------------------- |
| `==`     | `bool`  | Equality comparison between instances. |
| `!=`     | `bool`  | Inequality comparison.                 |

> Both operators are null-safe.

---

## 📙 Best Practices

| Scenario                   | Recommendation                                          |
| -------------------------- | ------------------------------------------------------- |
| Creating custom statuses   | Use `ResultStatus.Custom` or implement `IResultStatus`. |
| HTTP status translation    | Use `FromHttpStatusCode(int)` for API error mapping.    |
| Consistency across results | Reuse shared instances from `ResultStatuses` registry.  |

---

## 🧪 Example

```csharp
var status = ResultStatus.Custom(1001, "BusinessRuleViolation");

var result = Result.Failure(status, "You cannot delete this entity.");
```

---

## 🔗 Related

* `IResultStatus`
* `ResultStatuses` (factory and registry)
* `Result`
* `HttpStatusCode`
