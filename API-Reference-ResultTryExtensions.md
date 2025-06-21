# 🛡️ API Reference — `ResultTryExtensions`

> **Namespace:** `Zentient.Results`
> **Assembly:** `Zentient.Results.dll`
> **Status:** ✅ Stable
> **Thread-Safe:** ☑️ Yes (pure, side-effect free)
> **Purpose:** Structured exception-to-result bridging

---

## 🧩 Overview

`ResultTryExtensions` provides standardized extension methods to encapsulate imperative `try/catch` logic into functional `IResult` and `IResult<T>` constructs. These methods enable consistent exception capture and error modeling while preserving fluent composability within the Zentient result pipeline.

Ideal for wrapping legacy APIs, external libraries, or side-effecting operations to safely integrate with a `Result`-centric workflow.

---

## 🛠 Extension Methods

### 🔹 `Try(Action)`

```csharp
public static IResult Try(this Action action)
```

Executes a void-returning action, returning:

* `Result.Success()` if no exception is thrown.
* `Result.Failure(...)` populated from the thrown exception otherwise.

| Parameter | Type     | Description                 |
| --------- | -------- | --------------------------- |
| `action`  | `Action` | Delegate to execute safely. |

\| Returns | `IResult` |

> Throws `ArgumentNullException` if `action` is `null`.

---

### 🔹 `Try<T>(Func<T>)`

```csharp
public static IResult<T> Try<T>(this Func<T> func)
```

Executes a value-returning function, returning:

* `Result<T>.Success(value)` if successful.
* `Result<T>.Failure(default, exception)` if an exception is thrown.

| Type Parameter | Description                  |
| -------------- | ---------------------------- |
| `T`            | Return type of the function. |

| Parameter | Type      | Description                 |
| --------- | --------- | --------------------------- |
| `func`    | `Func<T>` | Delegate to execute safely. |

\| Returns | `IResult<T>` |

> Throws `ArgumentNullException` if `func` is `null`.

---

## 🧠 Use Cases

| Scenario             | Example                                |
| -------------------- | -------------------------------------- |
| Legacy code bridging | `(() => Legacy.DoWork()).Try()`        |
| File I/O safety      | `(() => File.ReadAllText(path)).Try()` |
| Defensive execution  | `(() => ComputeCriticalValue()).Try()` |

---

## 🔗 Related

* [`Result.FromException`](./Result.FromException.md)
* [`Result<T>.FromException`](./Result-T-FromException.md)
* [`ResultTransformationExtensions`](./ResultTransformationExtensions.md)
* [`ResultSideEffectExtensions`](./ResultSideEffectExtensions.md)
