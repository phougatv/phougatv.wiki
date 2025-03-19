## 1. Framework design guidelines
- [Naming guidelines](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines)
  - [Capitalization Conventions](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/capitalization-conventions)
  - [General Naming Conventions](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/general-naming-conventions)
  - [Names of Assemblies and DLLs](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/names-of-assemblies-and-dlls)
  - [Names of Namespaces](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/names-of-namespaces)
  - [Names of Classes, Structs, and Interfaces](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/names-of-classes-structs-and-interfaces)
  - [Names of Type Members](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/names-of-type-members)
  - [Naming Parameters](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-parameters)
  - [Naming Resources](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-resources)

- [Type design guidelines](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/type)
  - [Choosing Between Class and Struct](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/choosing-between-class-and-struct)
  - [Abstract Class Design](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/abstract-class)
  - [Static Class Design](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/static-class)
  - [Interface Design](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/interface)
  - [Struct Design](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/struct)
  - [Enum Design](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/enum)
  - [Nested Types](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/nested-types)

- [Member design guidelines](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/member)
  - [Member Overloading](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/member-overloading)
  - [Property Design](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/property)
  - [Constructor Design](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/constructor)
  - [Event Design](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/event)
  - [Field Design](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/field)
  - [Extension Methods](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/extension-methods)
  - [Operator Overloads](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/operator-overloads)
  - [Parameter Design](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/parameter-design)

- [Designing for Extensibility](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/designing-for-extensibility)
  - [Unsealed Classes](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/unsealed-classes)
  - [Protected Members](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/protected-members)
  - [Events and Callbacks](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/events-and-callbacks)
  - [Virtual Members](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/virtual-members)
  - [Abstraction(abstract types and interfaces)](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/abstractions-abstract-types-and-interfaces)
  - [Base Classes for Implementing Abstractions](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/base-classes-for-implementing-abstractions)
  - [Sealing](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/sealing)

- [Exception design guidelines](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/exceptions)
  - [Exception Throwing](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/exception-throwing)
  - [Using Standard Exception Types](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/using-standard-exception-types)
  - [Exceptions and Performance](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/exceptions-and-performance)

- [Usage guidelines](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/usage-guidelines)
  - [Arrays](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/arrays)
  - [Attributes](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/attributes)
  - [Collections](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/guidelines-for-collections)
  - [Serialization](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/serialization)
  - [`System.Xml` Usage](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/system-xml-usage)
  - [Equality Operators](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/equality-operators)

- [Common design patterns](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/common-design-patterns)
  - [Dependency Properties](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/dependency-properties)

## 2. `HttpClient` guidelines
- [`HttpClient` Guidance](https://github.com/davidfowl/AspNetCoreDiagnosticScenarios/blob/master/HttpClientGuidance.md)
- [HTTP client guidelines](https://learn.microsoft.com/en-us/dotnet/fundamentals/networking/http/httpclient-guidelines)
- [Issues with the original `HttpClient` class available in .NET](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/implement-resilient-applications/use-httpclientfactory-to-implement-resilient-http-requests)
- [`IHttpClientFactory` with .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory)
- [Common `IHttpClientFactory` Usage Issues](https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory-troubleshooting)
- [Keyed DI support in `IHttpClientFactory`](https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory-keyed-di)
- [Make HTTP requests with `HttpClient` class](https://learn.microsoft.com/en-us/dotnet/fundamentals/networking/http/httpclient)

## 3. `async/await` guidelines
- [Async Guidelines by David Fowler](https://github.com/davidfowl/AspNetCoreDiagnosticScenarios/blob/master/AsyncGuidance.md)
- [Best Practices in Asynchronous Programming](https://learn.microsoft.com/en-us/archive/msdn-magazine/2013/march/async-await-best-practices-in-asynchronous-programming)
- `Task.Run` Etiquette by Stephen Cleary
  - [Overview](https://blog.stephencleary.com/2013/10/taskrun-etiquette-and-proper-usage.html)
  - [`Task.Run` Etiquette Examples: Don't Use `Task.Run` for the Wrong Thing](https://blog.stephencleary.com/2013/11/taskrun-etiquette-examples-using.html)
  - [`Task.Run` Etiquette Examples: Don't Use `Task.Run` in the Implementation](https://blog.stephencleary.com/2013/11/taskrun-etiquette-examples-dont-use.html)
  - [`Task.Run` Etiquette Examples: Even in the Complex Case, Don't Use `Task.Run` in the Implementation](https://blog.stephencleary.com/2013/11/taskrun-etiquette-examples-even-in.html)

## 4. Memory management guidelines
- [Dispose Pattern](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/dispose-pattern)
- [`IDisposable`: What Your Mother Never Told You About Resource Deallocation](https://www.codeproject.com/KB/dotnet/IDisposable.aspx) by Stephen Cleary