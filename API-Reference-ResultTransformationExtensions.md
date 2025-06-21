# 🔄 API Reference — `ResultTransformationExtensions`

> **Namespace:** `Zentient.Results`
> **Assembly:** `Zentient.Results.dll`
> **Status:** ✅ Stable
> **Thread-Safe:** ☑️ Yes (stateless, extension-based)

---

## 🧩 Overview

`ResultTransformationExtensions` provides fluent, functional-style transformation and binding methods for `IResult` and `IResult<T>`. These extensions enable safe, expressive chaining and projection of computations, supporting null-safe value mapping (`Map`), monadic composition (`Bind`), and semantic continuation (`Then`).

This promotes consistent, immutable, and composable workflows in synchronous and asynchronous scenarios, especially suited for CQRS pipelines, handlers, and protocol abstractions.

---

## 🛠 Extension Methods

### 🔹 `Map<TIn, TOut>`

```csharp
public static IResult<TOut> Map<TIn, TOut>(
    this IResult<TIn> result,
    Func<TIn, TOut> selector)
```

Projects a successful `IResult<TIn>` into `IResult<TOut>` by applying `selector`. If the source is a failure, propagates the failure without invoking `selector`.

| Parameter  | Type              | Description           |
| ---------- | ----------------- | --------------------- |
| `result`   | `IResult<TIn>`    | Source result to map. |
| `selector` | `Func<TIn, TOut>` | Projection function.  |

\| Returns | `IResult<TOut>` |

---

### 🔹 `Bind<TIn, TOut> (async)`

```csharp
public static async Task<IResult<TOut>> Bind<TIn, TOut>(
    this IResult<TIn> result,
    Func<TIn, Task<IResult<TOut>>> next)
```

Monadic bind chaining for asynchronous functions. Invokes `next` if `result` is success; otherwise, returns failure.

\| Returns | `Task<IResult<TOut>>` |

---

### 🔹 `Bind (async, non-generic)`

```csharp
public static async Task<IResult> Bind(
    this IResult result,
    Func<Task<IResult>> next)
```

Asynchronous bind for non-generic `IResult`.

\| Returns | `Task<IResult>` |

---

### 🔹 `Bind<TIn> (sync, to IResult)`

```csharp
public static IResult Bind<TIn>(
    this IResult<TIn> result,
    Func<TIn, IResult> binder)
```

Synchronously binds from `IResult<T>` to `IResult`.

---

### 🔹 `Bind<TOut> (sync, from IResult to IResult<T>)`

```csharp
public static IResult<TOut> Bind<TOut>(
    this IResult result,
    Func<IResult<TOut>> binder)
```

Synchronously transforms non-generic `IResult` to generic `IResult<TOut>` upon success.

---

### 🔹 `Bind (sync, non-generic)`

```csharp
public static IResult Bind(
    this IResult result,
    Func<IResult> binder)
```

Synchronous bind on non-generic results.

---

### 🔹 `Then<TIn>`

```csharp
public static IResult Then<TIn>(
    this IResult<TIn> result,
    Func<TIn, IResult> func)
```

Semantic alias for `Bind<TIn>` to `IResult`, clarifying continuation intent.

---

### 🔹 `Then`

```csharp
public static IResult Then(
    this IResult result,
    Func<IResult> func)
```

Semantic alias for `Bind` on non-generic results.

---

### 🔹 `Then<TIn, TOut>`

```csharp
public static IResult<TOut> Then<TIn, TOut>(
    this IResult<TIn> result,
    Func<TIn, IResult<TOut>> func)
```

Alias for generic `Bind`.

---

### 🔹 `Then<TOut> (non-generic input)`

```csharp
public static IResult<TOut> Then<TOut>(
    this IResult result,
    Func<IResult<TOut>> func)
```

Continuation from non-generic `IResult` to generic.

---

## 💡 Design Notes

* Implements functional programming patterns: immutable, no side effects.
* `Bind` corresponds to `flatMap` or `SelectMany` in LINQ.
* `Then` serves as a semantically clearer alias for command or CQRS pipelines.
* Supports both sync and async workflows seamlessly.

---

## 📌 Related Types

* `IResult`
* `IResult<T>`
* `Result`
* `Result<T>`
* `ResultSideEffectExtensions`
* `ResultExceptionThrowingExtensions`
