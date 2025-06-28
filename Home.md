# Welcome to the Zentient.Results Wiki!

This wiki serves as the comprehensive documentation hub for **Zentient.Results**, a modern, lightweight, and extensible .NET library for structured result handling. Whether you're a developer evaluating the framework, an architect designing robust systems, or a contributor looking to dive deeper, you'll find the information you need here.

-----

## What is Zentient.Results?

**Zentient.Results** empowers .NET developers to build more reliable, maintainable, and observable applications by providing a standardized, explicit, and immutable way to represent the outcome of any operation. It helps you move beyond traditional exception-based control flow for expected outcomes, offering a clear and consistent pattern for success, failure, and rich error propagation.

-----

## Why Use Zentient.Results?

  * **Clarity & Predictability:** Explicitly communicate success or failure and associated data in your method signatures.
  * **Structured Errors:** Get rich, categorized error information (codes, messages, data, nested errors) instead of just generic exceptions.
  * **Functional Composability:** Chain operations fluently with `Map`, `Bind`, `OnSuccess`, and `OnFailure` for clean, readable code.
  * **Clean Architecture Alignment:** Seamlessly integrate with Clean Architecture, CQRS, and Domain-Driven Design principles by separating business logic from error handling mechanics.
  * **Enhanced Observability:** Facilitate better logging, tracing, and diagnostics with standardized error contexts.
  * **Testability:** Write more robust unit and integration tests by explicitly asserting expected result states and error details.

-----

## Getting Started

To begin using Zentient.Results in your project, install it via NuGet:

```bash
dotnet add package Zentient.Results
```

**Basic Usage Example:**

```csharp
using Zentient.Results;
using System;
using System.Linq; // For .FirstOrDefault()

public class DataService
{
    public IResult<string> FetchData(int id)
    {
        if (id <= 0)
        {
            return Result<string>.BadRequest(
                ErrorInfo.Validation("InvalidId", "ID must be positive.")
            );
        }

        if (id == 404)
        {
            return Result<string>.NotFound(
                ErrorInfo.NotFound("DataNotFound", $"Data with ID {id} not found.")
            );
        }

        return Result<string>.Success($"Data for ID: {id}");
    }
}

// In your application logic:
var service = new DataService();

// Handle success
IResult<string> successResult = service.FetchData(123);
if (successResult.IsSuccess)
{
    Console.WriteLine($"Success: {successResult.Value}"); // Output: Success: Data for ID: 123
}

// Handle failure (e.g., ID <= 0)
IResult<string> failureResult = service.FetchData(-5);
if (failureResult.IsFailure)
{
    Console.WriteLine($"Failure ({failureResult.Status.Code}): {failureResult.ErrorMessage}"); // Output: Failure (400): ID must be positive.
    // Access full error details: failureResult.Errors.FirstOrDefault()?.Detail
}

// Chaining operations
IResult<int> parsedIdResult = service.FetchData(500)
    .Map(data => int.Parse(data.Replace("Data for ID: ", "")));
    
if (parsedIdResult.IsSuccess)
{
    Console.WriteLine($"Parsed ID: {parsedIdResult.Value}"); // Output: Parsed ID: 500
}

// Handle another failure case (e.g., ID == 404)
IResult<string> notFoundResult = service.FetchData(404);
if (notFoundResult.IsFailure)
{
    Console.WriteLine($"Not Found ({notFoundResult.Status.Code}): {notFoundResult.ErrorMessage}"); // Output: Not Found (404): Data with ID 404 not found.
}
```

For more examples and detailed usage instructions, visit:

  * **[[Quick Start Guide](https://www.google.com/search?q=Quick-Start-Guide)](https://www.google.com/search?q=Quick-Start-Guide)**
  * **[[Basic Usage Patterns](https://www.google.com/search?q=Basic-Usage-Patterns)](https://www.google.com/search?q=Basic-Usage-Patterns)**

-----

## Wiki Contents

Explore the wiki to deepen your understanding of Zentient.Results:

### Core Concepts

  * **[Understanding `IResult` and `IResult<T>`](https://www.google.com/search?q=Understanding-IResult-and-IResult-T)**
  * **[Structured Error Handling with `ErrorInfo` and `ErrorCategory`](https://www.google.com/search?q=Structured-Error-Handling-with-ErrorInfo-and-ErrorCategory)**
  * **[Managing Operation Status with `IResultStatus` and `ResultStatuses`](https://www.google.com/search?q=Managing-Operation-Status-with-IResultStatus-and-ResultStatuses)**

### How-To Guides

  * **[Chaining and Composing Operations (`Map`, `Bind`, `Then`)](https://www.google.com/search?q=Chaining-and-Composing-Operations)**
  * **[[Integrating with ASP.NET Core Controllers and Minimal APIs](https://www.google.com/search?q=Integrating-with-ASP.NET-Core)](https://www.google.com/search?q=Integrating-with-ASP.NET-Core)**
  * **[[Customizing Result Statuses and Error Information](https://www.google.com/search?q=Customizing-Result-Statuses-and-Error-Information)](https://www.google.com/search?q=Customizing-Result-Statuses-and-Error-Information)**
  * **[Serialization and Deserialization with `System.Text.Json`](https://www.google.com/search?q=Serialization-and-Deserialization)**

### Architectural Deep Dive

  * **[[Architecture Overview](https://github.com/ulfbou/Zentient.Results/blob/main/Docs/Zentient.Results/ARCHITECTURE.md)](https://github.com/ulfbou/Zentient.Results/blob/main/Docs/Zentient.Results/ARCHITECTURE.md)**
  * **[[Key Design Decisions](https://github.com/ulfbou/Zentient.Results/blob/main/Docs/Zentient.Results/DESIGN_DECISIONS.md)](https://github.com/ulfbou/Zentient.Results/blob/main/Docs/Zentient.Results/DESIGN_DECISIONS.md)**

-----

## Contributing

We welcome contributions from the community! If you're interested in helping us improve Zentient.Results, please refer to:

  * **[[Contributing Guidelines](https://github.com/ulfbou/Zentient.Results/blob/main/CONTRIBUTING.md)](https://github.com/ulfbou/Zentient.Results/blob/main/CONTRIBUTING.md)**
  * **[[Code of Conduct](https://github.com/ulfbou/Zentient.Results/blob/main/CODE_OF_CONDUCT.md)](https://github.com/ulfbou/Zentient.Results/blob/main/CODE_OF_CONDUCT.md)**

-----

## Support & Community

  * **Report an Issue:** If you find a bug or have a feature request, please open an issue on our [[GitHub Issues page](https://github.com/ulfbou/Zentient.Results/issues)](https://github.com/ulfbou/Zentient.Results/issues).
  * **[Discussions](https://github.com/ulfbou/Zentient.Results/discussions):** Join our [Discussions](https://github.com/ulfbou/Zentient.Results/discussions) to ask questions or share ideas.

-----

Thank you for your interest in Zentient.Results! We hope it helps you build more robust and maintainable .NET applications.
