# Zentient.Results API Reference

Welcome to the definitive technical guide for **Zentient.Results**, a modern .NET library designed to revolutionize how you handle operation outcomes and errors in your applications. This documentation provides a comprehensive overview of every public-facing component, enabling developers to quickly understand, integrate, and leverage the full power of Zentient.Results.

## What is Zentient.Results?

Zentient.Results is a lightweight, immutable, and composable library that introduces a robust `Result` type to your .NET projects. Instead of relying on traditional exception handling for control flow, Zentient.Results promotes a more explicit and functional approach. It encapsulates the outcome of any operation into a single, predictable `IResult` (or `IResult<T>`) instance, which can represent either:

  * **Success:** The operation completed successfully, optionally carrying a value.
  * **Failure:** The operation encountered one or more errors, providing structured `ErrorInfo` detailing what went wrong.

This paradigm shift leads to code that is:

  * **More Readable:** Success and failure paths are clearly defined.
  * **More Predictable:** The return type explicitly states the possible outcomes.
  * **Easier to Test:** Error scenarios become first-class citizens, simplifying unit and integration testing.
  * **More Maintainable:** Reduces implicit control flow through exceptions, making code easier to reason about.

## Core Architectural Principles

Zentient.Results is built upon several foundational principles that drive its design and utility:

  * **Immutability:** All `Result` objects are immutable. Once created, their state cannot change, ensuring thread safety and predictable behavior across your application.
  * **Functional Composition:** Leverage powerful extension methods like `Map`, `Bind`, and `Tap` to chain operations fluently. This enables elegant composition of complex workflows, where each step can gracefully propagate success or failure.
  * **Predictable Error Modeling:** Failures are not just boolean flags. They are represented by structured `ErrorInfo` objects, allowing you to define specific error categories, codes, messages, and even hierarchical inner errors. This enables rich, actionable error reporting.
  * **First-Class Outcomes:** Success and failure are treated as equally valid outcomes of an operation, forcing developers to explicitly consider and handle both paths.
  * **Status-Driven Outcomes:** Beyond simple success/failure, `Zentient.Results` integrates a robust `IResultStatus` mechanism, allowing you to associate standard HTTP-like status codes and descriptions (e.g., `200 OK`, `400 Bad Request`, `404 Not Found`) directly with your results, which is particularly beneficial for API development.

## What You'll Find in This Reference

This API reference is meticulously organized to provide detailed information on all public members of the Zentient.Results library:

  * **Core Interfaces:** In-depth documentation for `IResult`, `IResult<T>`, and `IResultStatus`, explaining their purpose and contract.
  * **Concrete Implementations:** Details on the `Result` and `Result<T>` structs, including their properties, constructors, and the extensive set of static factory methods for creating various success and failure states (e.g., `Result.Success()`, `Result.Failure()`, `Result.Validation()`, `Result<T>.NotFound()`).
  * **Structured Error Handling:** A comprehensive guide to the `ErrorInfo` class and `ErrorCategory` enum, demonstrating how to define, aggregate, and propagate detailed error information.
  * **Result Statuses:** Explanation of the `ResultStatus` struct and the `ResultStatuses` static class, outlining the predefined status codes and how to create custom ones.
  * **Extension Methods:** Detailed explanations and examples for all functional composition and side-effecting extension methods such as `Map`, `Bind`, `Tap`, `OnSuccess`, `OnFailure`, `Then`, `GetValueOrThrow`, `Unwrap`, and more.
  * **JSON Serialization:** An in-depth look at `ResultJsonConverter` and its internal components, explaining how `Result` and `Result<T>` objects are seamlessly serialized to and deserialized from JSON, including the handling of status, messages, errors, and values.
  * **Integration Guides:** Practical guidance on integrating Zentient.Results into common .NET application patterns, including ASP.NET Core API error responses, application layer propagation, and CQRS workflows.

## Getting Started

To begin using Zentient.Results, explore the [Overview of the Library](%23overview-of-the-library) section, then dive into the [Core API Components](%23core-api-components) to understand the fundamental building blocks. Each member's documentation includes summaries, parameter and return value descriptions, practical code examples, and best practices to help you write robust and expressive code.

Let's build more resilient and maintainable .NET applications together!