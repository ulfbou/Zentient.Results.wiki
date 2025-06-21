# 📘 API Reference — `ResultStatuses`

> **Namespace:** `Zentient.Results`
> **Assembly:** `Zentient.Results.dll`
> **Status:** ✅ Stable
> **Thread-Safe:** ✅ Yes

---

## 🧩 Overview

`ResultStatuses` is a static registry class providing standardized, predefined `IResultStatus` instances representing common outcome codes and semantic meanings. It includes complete mappings for HTTP status codes, custom application statuses, and supports efficient lookup and reuse through a thread-safe internal cache.

This registry ensures consistent and transport-agnostic classification of all `IResult` and `IResult<T>` instances within the Zentient Framework.

---

## 🧱 Static Fields

| Field                 | Type            | Description                                                   |
| --------------------- | --------------- | ------------------------------------------------------------- |
| `Ok`                  | `IResultStatus` | Represents success (`200 OK`).                                |
| `Success`             | `IResultStatus` | Alias for `Ok`.                                               |
| `Created`             | `IResultStatus` | New resource created (`201 Created`).                         |
| `Accepted`            | `IResultStatus` | Request accepted for processing (`202 Accepted`).             |
| `NoContent`           | `IResultStatus` | Successful with no content (`204 No Content`).                |
| `BadRequest`          | `IResultStatus` | Client error (`400 Bad Request`).                             |
| `Unauthorized`        | `IResultStatus` | Authentication required (`401 Unauthorized`).                 |
| `Forbidden`           | `IResultStatus` | Access denied (`403 Forbidden`).                              |
| `NotFound`            | `IResultStatus` | Resource not found (`404 Not Found`).                         |
| `Conflict`            | `IResultStatus` | Conflict occurred (`409 Conflict`).                           |
| `TooManyRequests`     | `IResultStatus` | Rate limit exceeded (`429 Too Many Requests`).                |
| `Error`               | `IResultStatus` | Generic internal error (`500 Internal Server Error`).         |
| `InternalServerError` | `IResultStatus` | Alias for `Error`.                                            |
| `ServiceUnavailable`  | `IResultStatus` | Server unavailable (`503 Service Unavailable`).               |
| ...                   | ...             | *(Complete mapping for HTTP 3xx, 4xx, 5xx statuses included)* |

> ℹ️ See `ResultStatusConstants` for raw numeric codes and descriptions.

---

## 🛠 Methods

### 🔹 `GetStatus(int code, string? description = null)`

```csharp
public static IResultStatus GetStatus(int code, string? description = null)
```

Retrieves a cached or newly created `IResultStatus` for the specified code. Returns predefined status if known; otherwise, creates and caches a custom status.

| Parameter     | Type      | Description                                                  |
| ------------- | --------- | ------------------------------------------------------------ |
| `code`        | `int`     | Status code to retrieve or define.                           |
| `description` | `string?` | Optional description; defaults to `"Custom Status: {code}"`. |

\| Returns    | `IResultStatus`              | The canonical or custom status instance.       |

**Thread Safety:**
✅ Thread-safe via internal `ConcurrentDictionary` cache.

---

## 🧪 Internal Types

| Type                 | Description                                                   |
| -------------------- | ------------------------------------------------------------- |
| `ResultStatus`       | Internal sealed class implementing known statuses.            |
| `CustomResultStatus` | Internal sealed class encapsulating runtime-defined statuses. |

---

## 📌 Design Notes

* Registry is preloaded with all relevant HTTP status codes.
* Caching minimizes allocations and guarantees reference equality for comparisons.
* Utilized by `ResultStatus.FromHttpStatusCode(...)` and throughout the framework for consistent status handling.

---

## 🔗 Related

* `IResultStatus`
* `ResultStatus`
* `Result`
* `Result<T>`
* `ResultStatusConstants`
