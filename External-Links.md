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

## PROFILING GUIDE
- [PerfView Tutorial](https://learn.microsoft.com/en-us/shows/perfview-tutorial/)
- [dotnet-monitor Fundamentals](https://www.youtube.com/playlist?list=PLdo4fOcmZ0oUrIpaRjU9gG1fKb64izSF-)
- Overview
  - [First look at profiling tools](https://learn.microsoft.com/en-us/visualstudio/profiling/profiling-feature-tour)
  - [What is a code profiler?](https://learn.microsoft.com/en-us/visualstudio/profiling/what-is-a-profiler)
  - [Which performance tool should I use?](https://learn.microsoft.com/en-us/visualstudio/profiling/choose-performance-tool)
  - [Run profiling tools on release or debug builds](https://learn.microsoft.com/en-us/visualstudio/profiling/running-profiling-tools-with-or-without-the-debugger)
  - Case Study
    - [Beginner's guide to optimizing code and reducing compute costs](https://learn.microsoft.com/en-us/visualstudio/profiling/optimize-code-using-profiling-tools)
    - [Isolate a performance issue](https://learn.microsoft.com/en-us/visualstudio/profiling/isolate-performance-issue)
- Tutorials
  - [Measure application performance by analyzing CPU utilization](https://learn.microsoft.com/en-us/visualstudio/profiling/beginners-guide-to-performance-profiling)
  - [Measure memory usage in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/profiling/memory-usage)
- Concepts
  - [Understand profiler performance collection methods](https://learn.microsoft.com/en-us/visualstudio/profiling/understanding-performance-collection-methods-perf-profiler)
  - [Optimizing Profiler settings](https://learn.microsoft.com/en-us/visualstudio/profiling/optimize-profiler-settings)
  - [Using multiple profiler tools simultaneously](https://learn.microsoft.com/en-us/visualstudio/profiling/use-multiple-profiler-tools-simultaneously)
- How-to Guides
  - CPU Usage
    - [Analyze performance by using CPU profiling in the Performance Profiler](https://learn.microsoft.com/en-us/visualstudio/profiling/cpu-usage)
    - [Identify hot paths with a flame graph](https://learn.microsoft.com/en-us/visualstudio/profiling/flame-graph)
    - [Understanding the call tree](https://learn.microsoft.com/en-us/visualstudio/profiling/understand-call-tree-data)
    - [Diagnose high latency with CPU Insights](https://learn.microsoft.com/en-us/visualstudio/profiling/cpu-insights)
  - Memory Usage
    - [Choose a memory analysis tool in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/profiling/analyze-memory-usage)
    - [Analyze memory usage by using the .NET Object Allocation tool](https://learn.microsoft.com/en-us/visualstudio/profiling/dotnet-alloc-tool)
    - Performance Insights
      - [Excessive LOH allocations triggering Gen2 GCs](https://learn.microsoft.com/en-us/visualstudio/profiling/perf-insights-loh-allocations)
      - [Excessive induced GCs](https://learn.microsoft.com/en-us/visualstudio/profiling/perf-insights-excessive-induced-gcs)
      - [High LOH Fragmentation](https://learn.microsoft.com/en-us/visualstudio/profiling/perf-insights-high-loh-fragmentation)
      - [Zero-length array allocations](https://learn.microsoft.com/en-us/visualstudio/profiling/performance-insights-zero-length-array-allocations)
    - [Analyze memory usage in release builds](https://learn.microsoft.com/en-us/visualstudio/profiling/memory-usage-without-debugging2)
    - [Custom native ETW heap events](https://learn.microsoft.com/en-us/visualstudio/profiling/custom-native-etw-heap-events)
    - [Analyze hot path to root in the Memory Usage tool](https://learn.microsoft.com/en-us/visualstudio/profiling/hot-path-to-root)

## VISUAL STUDIO TOOLBOX
- [Basics of Debugging](https://learn.microsoft.com/en-us/shows/visual-studio-toolbox/basics-of-debugging)
- [Getting Started with GitHub Copilot (The Redo)](https://learn.microsoft.com/en-us/shows/visual-studio-toolbox/getting-started-with-github-copilot-the-redo)
- [Coding Standards Made Easy](https://learn.microsoft.com/en-us/shows/visual-studio/coding-standards-made-easy-in-visual-studio)
- [Master Advanced Breakpoints](https://learn.microsoft.com/en-us/shows/visual-studio/master-advanced-breakpoints-in-visual-studio)

## ADVANCED C# .NET
- [Deep .NET Playlist](https://www.youtube.com/playlist?list=PLdo4fOcmZ0oX8eqDkSw4hH9cSehrGgdr1)
- [C# Advanced](https://learn.microsoft.com/en-us/shows/c-advanced/)
- Security and Identity
  - [.NET Security](https://www.youtube.com/playlist?list=PLdo4fOcmZ0oVIWiDzzwzOo8-Om_ew-Fi-)
  - [Microsoft Identity for .NET](https://www.youtube.com/playlist?list=PLdo4fOcmZ0oV59kcZm0sHAEGSz0qKnt27)
- `Memory<T>` and `Span<T>`
  - [`Memory<T>` and `Span<T>` usage guidelines](https://learn.microsoft.com/en-us/dotnet/standard/memory-and-spans/memory-t-usage-guidelines)
  - [All About Span: Exploring a New .NET Mainstay](https://learn.microsoft.com/en-us/archive/msdn-magazine/2018/january/csharp-all-about-span-exploring-a-new-net-mainstay)
  - [A Complete .NET Developer's Guide to Span](https://www.youtube.com/watch?v=5KdICNWOfEQ)
  - [C# 7.2: Understanding Span](https://learn.microsoft.com/en-in/shows/visual-studio-connect-event-2017/t125)
  - [Working with Spans and Strings](https://learn.microsoft.com/en-us/shows/visual-studio-toolbox/working-with-spans-and-strings)
  - [Span by Adam Sitnik](https://adamsitnik.com/Span/)
  - [Span by Krzysztof Cwalina](https://github.com/dotnet/corefxlab/blob/archive/docs/specs/span.md)
  - [An Introduction to Optimizing Code Using `Span<T>`](https://www.stevejgordon.co.uk/an-introduction-to-optimising-code-using-span-t)
- `System.IO.Pipeline`
  - [High performance IO with `System.IO.Pipelines`](https://learn.microsoft.com/en-us/shows/on-dotnet/high-performance-io-with-systemiopipelines)
  - [`System.IO.Pipelines`: High performance IO in .NET](https://devblogs.microsoft.com/dotnet/system-io-pipelines-high-performance-io-in-net/)
  - [`System.IO.Pipelines` in .NET](https://learn.microsoft.com/en-us/dotnet/standard/io/pipelines)
  - [C# for High-Performance Systems](https://www.codemag.com/Article/2403091/C#-for-High-Performance-Systems) by Oren Eini
  - [Writing High-performance C# and .NET code](https://www.youtube.com/watch?v=g8MYUfplpt8) by Steve Gordon
  - [Pipelines - a guided tour of the new IO API in .NET, part 1](https://blog.marcgravell.com/2018/07/pipe-dreams-part-1.html)
  - [Exploring Spans and Pipelines](https://timiskhakov.github.io/posts/exploring-spans-and-pipelines)
  - [Exploring Spans and Pipelines Revisited](https://timiskhakov.github.io/posts/exploring-spans-and-pipelines-revisited)

## ASP.NET Core
- [ASP.NET Core Architecture Series](https://www.youtube.com/playlist?list=PLdo4fOcmZ0oUDW57sHWGT9Cfp9lAEx3lU)

## EF CORE
- [.NET Data and EF Core](https://www.youtube.com/playlist?list=PLdo4fOcmZ0oX0ObHwBrJ0vJpZ7PiYMqeA)

## CLOUD
- [Enterprise App Patterns: Reliable Web App Pattern - .NET](https://learn.microsoft.com/en-us/shows/enterprise-app-patterns-reliable-web-app-pattern-dotnet/)

## DEVOPS
- [DevOps Fundamentals](https://learn.microsoft.com/en-us/shows/devops-fundamentals/)

## BASH & POWERSHELL
- [Bash for Beginners](https://learn.microsoft.com/en-us/shows/bash-for-beginners/)
- [Advanced Powershell Scripts](https://learn.microsoft.com/en-us/shows/gurupowershell/)

## OTHER

---
