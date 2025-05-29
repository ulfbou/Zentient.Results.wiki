# Zentient.Results API Reference

## Table of Contents

1.  [Overview of the Library](#overview-of-the-library)
2.  [Core API Components](#core-api-components)
      * [`IResult<T>`](#iresult-t)
      * [Factory Methods (`Result.Success()`, `Result.Failure()`)](#factory-methods-resultsuccess-resultfailure)
      * [Extension Methods](#extension-methods)
          * [`Map`](#map)
          * [`Bind`](#bind)
          * [`Tap`](#tap)
          * [`OnSuccess`](#onsuccess)
          * [`OnFailure`](#onfailure)
          * [`Then`](#then)
          * [`Unwrap` and `GetValueOrThrow`](#unwrap-and-getvalueorthrow)
          * [`GetValueOrDefault`](#getvalueordefault)
          * [`HasErrorCategory` & `HasErrorCode`](#haserrorcategory--haserrorcode)
          * [`ToErrorString` & `FirstErrorMessage`](#toerrorstring--firsterrormessage)
          * [`ToBoolResult`](#toboolresult)
          * [`ThrowIfFailure`](#throwiffailure)
3.  [Detailed Member Documentation](#detailed-member-documentation)
      * [`IResult` Interface](#iresult-interface)
      * [`IResult<T>` Interface](#iresult-t-interface)
      * [`IResultStatus` Interface](#iresultstatus-interface)
      * [`ErrorInfo` Struct](#errorinfo-struct)
      * [`ErrorCategory` Enum](#errorcategory-enum)
      * [`ResultStatus` Struct](#resultstatus-struct)
      * [`ResultStatuses` Static Class](#resultstatuses-static-class)
      * [`Result` Struct](#result-struct)
      * [`Result<T>` Struct](#result-t-struct)
      * [`ResultExtensions` Class](#resultextensions-class)
      * [`ResultJsonConverter` Class](#resultjsonconverter-class)
4.  [Integration Scenarios](#integration-scenarios)
      * [ASP.NET Core Integration](#aspnet-core-integration)
      * [Application Layer Propagation](#application-layer-propagation)
      * [CQRS Workflows](#cqrs-workflows)
5.  [Cross-References & Additional Resources](#cross-references--additional-resources)

-----

## 1. Overview of the Library

Zentient.Results is a sophisticated .NET 9.0 library meticulously engineered to provide a robust, functional, and explicit approach to handling operation outcomes and errors. It moves beyond traditional exception-based control flow, introducing a **Result** type that clearly communicates whether an operation succeeded with a value or failed with structured error information.

### Purpose and Role

The primary purpose of Zentient.Results is to enhance the **predictability and maintainability** of your codebase by making success and failure explicit parts of your method signatures and control flow. Instead of relying on exceptions for routine error conditions, which can lead to hard-to-trace bugs and verbose `try-catch` blocks, Zentient.Results empowers you to:

  * **Model Outcomes Clearly:** A method that returns an `IResult<T>` immediately tells callers that it might produce a `T` *or* a failure.
  * **Encourage Handling:** Developers are prompted to explicitly handle both success and failure paths, leading to more resilient applications.
  * **Propagate Errors Effectively:** Failures, encapsulated in **ErrorInfo** objects, can be effortlessly propagated through layers of your application, carrying rich contextual data.

### Why Developers Should Use Zentient.Results

  * **Enhanced Code Clarity:** Your business logic becomes cleaner and easier to read as success and error paths are declared and handled transparently.
  * **Predictable API Contracts:** Method signatures explicitly communicate potential outcomes, improving API usability and reducing surprises.
  * **Robust Error Management:** Centralized and structured error objects (`ErrorInfo`) allow for consistent error reporting, logging, and client-side handling.
  * **Simplified Testing:** Isolating and testing both successful and erroneous code paths becomes straightforward, leading to higher test coverage and confidence.
  * **Reduced Exception Overhead:** Reserve exceptions for truly exceptional, unrecoverable situations, improving performance and reducing the overhead associated with exception handling for control flow.
  * **Functional Programming Paradigms:** Aligns with functional programming principles, enabling fluent composition of operations using **Map**, **Bind**, and **Tap**, promoting a more declarative coding style.

### Architectural Principles

Zentient.Results is built on a foundation of key architectural principles:

  * **Immutability:** All **Result** and **Result<T>** instances are immutable. Once a result is created, its state (whether it's a success or a failure, its value, errors, or status) cannot be changed. This simplifies reasoning about concurrent operations and eliminates potential side-effects.
  * **Composability (Functional Composition):** The library heavily leverages extension methods (**Map**, **Bind**, **Then**, **Tap**) that enable developers to chain operations in a declarative, fluent manner. This allows for constructing complex workflows from simpler, independent result-returning functions, where errors gracefully short-circuit the chain.
  * **Predictable Error Modeling:** Failures are not just `bool` flags or generic `Exception` types. They are rich, structured objects (**ErrorInfo**) that contain a **Code**, **Message**, **Category**, and optional **Data** and **InnerErrors**. This structured approach provides invaluable context for debugging, logging, and displaying user-friendly error messages.
  * **Status-Driven Outcomes:** Beyond a simple success/failure dichotomy, Zentient.Results incorporates an **IResultStatus** to represent the overall status of an operation, often mirroring HTTP status codes (e.g., 200 OK, 404 Not Found, 422 Unprocessable Entity, 500 Internal Server Error). This provides a granular and standardized way to categorize outcomes, especially useful in API contexts.
  * **Separation of Concerns:** Zentient.Results clearly separates the "what happened" (the result) from the "what to do about it" (the handling logic). This promotes cleaner architectures by decoupling business logic from error reporting and recovery.

By adhering to these principles, Zentient.Results provides a robust, elegant, and highly effective solution for managing operational outcomes in your .NET applications.