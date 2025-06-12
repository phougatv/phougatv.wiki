This page contains important links to various blogs, articles and videos. These external links cover a wide range of topics, such as:
- C#
- .NET and its performance and memory efficiency
- ASP.NET Core
- SQL Server
- REST APIs / Web APIs
- Design Patterns
- Data Structures and Algorithms
- Azure
- AWS

## C#
- [Avoid C# 9 Record Gotchas](https://khalidabuhakmeh.com/avoid-csharp-9-record-gotchas)

## .NET — PERFORMANCE & MEMORY
- [Sasha Goldshtein — Making .NET applications faster](https://www.youtube.com/watch?v=jz3SvJhdtEw)
- 📺[Sasha Goldshtein — Profiling and Debugging .NET Core Apps on Linux](https://www.youtube.com/watch?v=OSNL_d11Igc)
- 📺[Sasha Goldshtein — Automating Problem Analysis and Triage](https://www.youtube.com/watch?v=ROC7dojVM7M)

### Benchmark .NET (library)
- [Benchmark .NET — Good Practices](https://benchmarkdotnet.org/articles/guides/good-practices.html)
- [Benchmark .NET — How it works?](https://benchmarkdotnet.org/articles/guides/how-it-works.html)
- [Benchmark DotNet](https://github.com/VSadov/performance/blob/master/docs/benchmarkdotnet.md)
- [Microbenchmark Design Guidelines](https://github.com/VSadov/performance/blob/master/docs/microbenchmark-design-guidelines.md)

### PerfView
- [Vance Morrison's Blog](https://learn.microsoft.com/en-us/archive/blogs/vancem/)
- 📺[Sasha Goldshtein — The Ultimate .NET Performance Tool](https://www.youtube.com/watch?v=qGEeZZBwVp4)
- 📺[Sasha Goldshtein — PerfView: Measure and Improve Your App's Performance](https://www.youtube.com/watch?v=eX644hod65s)
- 📺[Petabridge — Performance Profiling .NET Applications with PerfView](https://www.youtube.com/watch?v=sFVgOdxCr1s)
- [PerfView vs TraceEvent](https://github.com/microsoft/perfview/blob/main/documentation/Scenarios.md)
- [PerfView Tutorial](https://learn.microsoft.com/en-in/shows/perfview-tutorial/)
- Tutorial for GC Heap Memory Analysis
  - [Collecting GC Heap Data](https://htmlpreview.github.io/?https://github.com/Microsoft/perfview/blob/main/src/PerfView/SupportFiles/UsersGuide.htm#CollectingDataGCHeap)
  - [Understanding GC Heap Data](https://htmlpreview.github.io/?https://github.com/Microsoft/perfview/blob/main/src/PerfView/SupportFiles/UsersGuide.htm#UnderstandingPerfDataGCHeap)
  - [Starting a GC Heap Analysis](https://htmlpreview.github.io/?https://github.com/Microsoft/perfview/blob/main/src/PerfView/SupportFiles/UsersGuide.htm#StartingAnAnalysisGCHeap)
  - [Collecting Stacks at GC Allocation](https://htmlpreview.github.io/?https://github.com/Microsoft/perfview/blob/main/src/PerfView/SupportFiles/UsersGuide.htm#GCHeapNetMemStacks)
- [Understanding Perf Data](https://htmlpreview.github.io/?https://github.com/Microsoft/perfview/blob/main/src/PerfView/SupportFiles/UsersGuide.htm#UnderstandingPerfData)

## AZURE
### Messaging Service
- [Choosing the right Azure messaging service for your data](https://azure.microsoft.com/en-us/blog/events-data-points-and-messages-choosing-the-right-azure-messaging-service-for-your-data/)
- [Choose between Azure messaging services — Event Grid, Event Hubs, and Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/compare-messaging-services)
- [Unsure if I should use Event Hubs or Event Grid](https://learn.microsoft.com/en-us/answers/questions/1864568/im-unsure-if-i-should-use-azure-event-hub-or-azure)
- [Azure Event Hub and Azure Event Grid](https://www.linkedin.com/pulse/azure-event-hub-grid-sandeep-rastogi/)

## SQL SERVER
- Execution Plan Series
  - [Overview](https://www.sqlshack.com/sql-server-execution-plans-overview/)
  - [Types](https://www.sqlshack.com/sql-server-execution-plans-types/)
  - [How to Analyze SQL Execution Plan Graphical Components](https://www.sqlshack.com/how-to-analyze-sql-execution-plan-graphical-components/)
  - [Operators – Part 1](https://www.sqlshack.com/sql-server-execution-plan-operators-part-1/)
  - [Operators – Part 2](https://www.sqlshack.com/sql-server-execution-plan-operators-part-2/)
  - [Operators – Part 3](https://www.sqlshack.com/sql-server-execution-plan-operators-part-3/)
  - [Operators – Part 4](https://www.sqlshack.com/sql-server-execution-plan-operators-part-4/)
  - [Enhancements in SSMS 18.0](https://www.sqlshack.com/sql-execution-plan-enhancements-in-ssms-18-0/)
  - [A new SQL Execution Plan viewer](https://www.sqlshack.com/a-new-sql-execution-plan-viewer/)
  - [Using the SQL Execution Plan for Query Performance Tuning](https://www.sqlshack.com/using-the-sql-execution-plan-for-query-performance-tuning/)
  - [Saving your SQL Execution Plan](https://www.sqlshack.com/saving-your-sql-execution-plan/)
- [How to read an execution plan with all details](https://www.sqlshack.com/how-to-read-an-execution-plan-with-all-details/)
- Indexes Series
  - [Table structure overview](https://www.sqlshack.com/sql-server-table-structure-overview/)
  - [Index structure and concepts](https://www.sqlshack.com/sql-server-index-structure-and-concepts/)
  - [Index design basics and guidelines](https://www.sqlshack.com/sql-server-index-design-basics-and-guidelines/)
  - [Index operations](https://www.sqlshack.com/sql-server-index-operations/)
  - [Designing effective clustered indexes](https://www.sqlshack.com/designing-effective-sql-server-clustered-indexes/)
  - [Designing effective non-clustered indexes](https://www.sqlshack.com/designing-effective-sql-server-non-clustered-indexes/)
  - [Working with different indexes types](https://www.sqlshack.com/working-with-different-sql-server-indexes-types/)
  - [Tracing and tuning queries using indexes](https://www.sqlshack.com/tracing-and-tuning-queries-using-sql-server-indexes/)
  - [Gathering indexes statistics and usage information](https://www.sqlshack.com/gathering-sql-server-indexes-statistics-and-usage-information/)
  - [Maintaining indexes](https://www.sqlshack.com/maintaining-sql-server-indexes/)
- [Query Optimization for beginners](https://www.sqlshack.com/query-optimization-in-sql-server-for-beginners/)
- [SQL Performance Tuning tips for newbies](https://www.sqlshack.com/sql-performance-tuning-tips-for-newbies/)
- [Clustered Indexes internals with examples](https://www.sqlshack.com/sql-server-clustered-indexes-internals-with-examples/)
- [Top 50 collection of articles on SQL interview questions](https://www.sqlshack.com/top-50-collection-of-articles-on-sql-interview-questions/)
- [SQL Server Execution Plan Interview Questions](https://www.sqlshack.com/sql-server-execution-plans-interview-questions/)
- [Top 10 questions and answers about SQL Server Indexes](https://www.sqlshack.com/top-10-questions-answers-sql-server-indexes/)
- [Top 25 SQL interview questions and answers about indexes](https://www.sqlshack.com/top-25-sql-interview-questions-and-answers-about-indexes/)