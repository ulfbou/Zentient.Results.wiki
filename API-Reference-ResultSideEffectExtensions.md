# 🔁 `ResultSideEffectExtensions` API Reference

```csharp
namespace Zentient.Results
```

---

## 📘 Summary

Provides fluent, expressive side-effect extension methods for `IResult` and `IResult<T>`. These enable conditional execution of actions—such as logging, metrics, or notifications—without mutating the result or disrupting the functional chain.

---

## 📌 Metadata

| Property      | Value                       |
| ------------- | --------------------------- |
| 📦 Assembly   | `Zentient.Results.dll`      |
| 👁 Visibility | `public static class`       |
| 🧱 Category   | Result Extensions           |
| 🎯 Purpose    | Tap-style side-effect hooks |

---

## 🔧 Usage

### ✨ Fluent Tap Example

```csharp
var result = DoSomething()
    .OnSuccess(() => Log.Information("Success!"))
    .OnFailure(errors => Log.Error("Failure: {Errors}", errors));
```

```csharp
var result = GetUser()
    .OnSuccess(user => Audit(user))
    .OnFailure(errs => AlertAdmin(errs));
```

---

## 🧩 Extension Methods

### 🔹 `OnSuccess(this IResult result, Action onSuccess)`

Executes `onSuccess` **only if** the non-generic `IResult` is successful.

| Parameter   | Type      | Description                   |
| ----------- | --------- | ----------------------------- |
| `result`    | `IResult` | The result to inspect.        |
| `onSuccess` | `Action`  | Action to execute on success. |

| Returns                           | `IResult` |
| --------------------------------- | --------- |
| The original result (unmodified). |           |

> 🔒 Throws `ArgumentNullException` if `result` or `onSuccess` is `null`.

---

### 🔹 `OnSuccess<TValue>(this IResult<TValue> result, Action<TValue> onSuccess)`

Executes `onSuccess` **only if** the generic result is successful, passing the success value.

| Parameter   | Type              | Description                       |
| ----------- | ----------------- | --------------------------------- |
| `result`    | `IResult<TValue>` | The result to inspect.            |
| `onSuccess` | `Action<TValue>`  | Action to execute with the value. |

| Returns                           | `IResult<TValue>` |
| --------------------------------- | ----------------- |
| The original result (unmodified). |                   |

> 🔒 Throws `ArgumentNullException` if any argument is `null`.

---

### 🔹 `OnFailure(this IResult result, Action<IReadOnlyList<ErrorInfo>> onFailure)`

Executes `onFailure` **only if** the result indicates failure, passing the full error list.

| Parameter   | Type                               | Description                   |
| ----------- | ---------------------------------- | ----------------------------- |
| `result`    | `IResult`                          | The result to inspect.        |
| `onFailure` | `Action<IReadOnlyList<ErrorInfo>>` | Action to execute on failure. |

| Returns                           | `IResult` |
| --------------------------------- | --------- |
| The original result (unmodified). |           |

> 🔒 Throws `ArgumentNullException` if any argument is `null`.

---

### 🔹 `OnFailure<TValue>(this IResult<TValue> result, Action<IReadOnlyList<ErrorInfo>> onFailure)`

Executes `onFailure` **only if** the generic result is failure, passing the error list.

| Parameter   | Type                               | Description                   |
| ----------- | ---------------------------------- | ----------------------------- |
| `result`    | `IResult<TValue>`                  | The result to inspect.        |
| `onFailure` | `Action<IReadOnlyList<ErrorInfo>>` | Action to execute on failure. |

| Returns                           | `IResult<TValue>` |
| --------------------------------- | ----------------- |
| The original result (unmodified). |                   |

> 🔒 Throws `ArgumentNullException` if any argument is `null`.

---

## 📙 Best Practices

| Scenario                      | Recommendation                                          |
| ----------------------------- | ------------------------------------------------------- |
| Logging result outcomes       | Use `OnSuccess` / `OnFailure` for non-intrusive logging |
| Adding metrics or telemetry   | Inject counters or traces inside tap callbacks          |
| Maintaining functional purity | Avoid mutating shared state inside side-effect actions  |
| Fluent method chaining        | All methods return the original result for chaining     |

---

## 🧪 Example Usage

```csharp
return SomeOperation()
    .OnSuccess(() => logger.Log("All good"))
    .OnFailure(errors => logger.Warn("Failed: {0}", string.Join(", ", errors)));
```
