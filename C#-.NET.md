## GUIDELINES
### Framework design guidelines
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

### `HttpClient` guidelines
- [`HttpClient` Guidance](https://github.com/davidfowl/AspNetCoreDiagnosticScenarios/blob/master/HttpClientGuidance.md)
- [HTTP client guidelines](https://learn.microsoft.com/en-us/dotnet/fundamentals/networking/http/httpclient-guidelines)
- [Issues with the original `HttpClient` class available in .NET](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/implement-resilient-applications/use-httpclientfactory-to-implement-resilient-http-requests)
- [`IHttpClientFactory` with .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory)
- [Common `IHttpClientFactory` Usage Issues](https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory-troubleshooting)
- [Keyed DI support in `IHttpClientFactory`](https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory-keyed-di)
- [Make HTTP requests with `HttpClient` class](https://learn.microsoft.com/en-us/dotnet/fundamentals/networking/http/httpclient)

### `async/await` guidelines
- [Async Guidelines by David Fowler](https://github.com/davidfowl/AspNetCoreDiagnosticScenarios/blob/master/AsyncGuidance.md)
- [Best Practices in Asynchronous Programming](https://learn.microsoft.com/en-us/archive/msdn-magazine/2013/march/async-await-best-practices-in-asynchronous-programming)
- `Task.Run` Etiquette by Stephen Cleary
  - [Overview](https://blog.stephencleary.com/2013/10/taskrun-etiquette-and-proper-usage.html)
  - [`Task.Run` Etiquette Examples: Don't Use `Task.Run` for the Wrong Thing](https://blog.stephencleary.com/2013/11/taskrun-etiquette-examples-using.html)
  - [`Task.Run` Etiquette Examples: Don't Use `Task.Run` in the Implementation](https://blog.stephencleary.com/2013/11/taskrun-etiquette-examples-dont-use.html)
  - [`Task.Run` Etiquette Examples: Even in the Complex Case, Don't Use `Task.Run` in the Implementation](https://blog.stephencleary.com/2013/11/taskrun-etiquette-examples-even-in.html)

### Memory management guidelines
- [Dispose Pattern](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/dispose-pattern)
- [`IDisposable`: What Your Mother Never Told You About Resource Deallocation](https://www.codeproject.com/KB/dotnet/IDisposable.aspx) by Stephen Cleary

---

## TOOLs AND DIAGNOSTICs
### Diagnostics and instrumentation
- [Overview](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/)
- [`ILogger` Logging](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging)
- [Observability with OpenTelemetry](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-with-otel)
  - [Example: Use OpenTelemetry with OTLP and the standalone Aspire Dashboard](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-otlp-example)
  - [Example: Use OpenTelemetry with Prometheus, Grafana, and Jaeger](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-prgrja-example)
  - [Example: Use OpenTelemetry with Azure Monitor and Application Insights](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-applicationinsights)
- [Resource Monitoring](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/diagnostic-resource-monitoring)
- [App Health Checks](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/diagnostic-health-checks)
- [Metrics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/metrics)
  - [Collect Metrics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/metrics-collection)
  - [Built-in Metrics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/built-in-metrics)
     - [.NET Runtime Metrics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/built-in-metrics-runtime)
     - [.NET Extensions Metrics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/built-in-metrics-diagnostics)
     - [ASP.NET Core Metrics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/built-in-metrics-aspnetcore)
     - [System.NET Metrics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/built-in-metrics-system-net)
- [Event Counters](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/event-counters)
  - [Well-Known Counters](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/available-counters)
  - [Tutorial: Measure Performance using `EventCounters` in .NET Core](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/event-counter-perf)

### Distributed tracing
- [Overview](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/distributed-tracing)
- [.NET Distributed Tracing Concepts](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/distributed-tracing-concepts)
- [Adding Distributed Tracing Intrumentation](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/distributed-tracing-instrumentation-walkthroughs)
- [Collect A Distributed Trace](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/distributed-tracing-collection-walkthroughs)
  - [Getting Started with OpenTelemetry .NET Trace - Console App](https://github.com/open-telemetry/opentelemetry-dotnet/blob/main/docs/trace/getting-started-console/README.md)
- [Built-in Activities in .NET](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/distributed-tracing-builtin-activities)

### .NET CLI global tools
- [Overview](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/tools-overview)
- [dotnet-counters](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-counters)
- [dotnet-coverage](https://learn.microsoft.com/en-us/dotnet/core/additional-tools/dotnet-coverage)
- [dotnet-dump](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-dump)
- [dotnet-gcdump](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-gcdump)
- [dotnet-monitor](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-monitor)
- [dotnet-trace](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-trace)
- [dotnet-stack](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-stack)
- [dotnet-symbol](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-symbol)
- [dotnet-debugger-extensions](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-debugger-extensions)
- [dotnet-sos](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-sos)
- [dotnet-dsrouter](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-dsrouter)

### .NET diagnostics tutorials
- [Collect Performance Trace in Linux with PerfCollect](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/trace-perfcollect-lttng)
- [Debug a Memory Leak](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/debug-memory-leak)
- [Debug High CPU Usage](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/debug-highcpu)
- [Debug Deadlock](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/debug-deadlock)
- [Debug ThreadPool Starvation](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/debug-threadpool-starvation)
- [Debug a Stack Overflow](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/debug-stackoverflow)

---

## TUTORIALS
### Profiling tools
- [PerfView Tutorial](https://learn.microsoft.com/en-us/shows/perfview-tutorial/)
- [dotnet-monitor Fundamentals](https://www.youtube.com/playlist?list=PLdo4fOcmZ0oUrIpaRjU9gG1fKb64izSF-)

### Visual Studio toolbox
- [Basics of Debugging](https://learn.microsoft.com/en-us/shows/visual-studio-toolbox/basics-of-debugging)
- [Getting Started with GitHub Copilot (The Redo)](https://learn.microsoft.com/en-us/shows/visual-studio-toolbox/getting-started-with-github-copilot-the-redo)
- [Coding Standards Made Easy](https://learn.microsoft.com/en-us/shows/visual-studio/coding-standards-made-easy-in-visual-studio)
- [Master Advanced Breakpoints](https://learn.microsoft.com/en-us/shows/visual-studio/master-advanced-breakpoints-in-visual-studio)

### Advanced C# .NET
- [A Complete .NET Developer's Guide to Span](https://www.youtube.com/watch?v=5KdICNWOfEQ&list=PLdo4fOcmZ0oX8eqDkSw4hH9cSehrGgdr1&index=5)
- [Working with Spans and Strings](https://learn.microsoft.com/en-us/shows/visual-studio-toolbox/working-with-spans-and-strings)
- [Deep .NET Playlist](https://www.youtube.com/playlist?list=PLdo4fOcmZ0oX8eqDkSw4hH9cSehrGgdr1)

### Cloud
- [Enterprise App Patterns: Reliable Web App Pattern - .NET](https://learn.microsoft.com/en-us/shows/enterprise-app-patterns-reliable-web-app-pattern-dotnet/)

### Others
- [C# Advanced](https://learn.microsoft.com/en-us/shows/c-advanced/)
- [.NET Security](https://www.youtube.com/playlist?list=PLdo4fOcmZ0oVIWiDzzwzOo8-Om_ew-Fi-)
- [Microsoft Identity for .NET](https://www.youtube.com/playlist?list=PLdo4fOcmZ0oV59kcZm0sHAEGSz0qKnt27)
- [.NET Data and EF Core](https://www.youtube.com/playlist?list=PLdo4fOcmZ0oX0ObHwBrJ0vJpZ7PiYMqeA)
- [DevOps Fundamentals](https://learn.microsoft.com/en-us/shows/devops-fundamentals/)
- [Bash for Beginners](https://learn.microsoft.com/en-us/shows/bash-for-beginners/)
- [Advanced Powershell Scripts](https://learn.microsoft.com/en-us/shows/gurupowershell/)

---
