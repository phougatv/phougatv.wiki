## C# .NET
### Generics
- **What fundamental problems do generics solve in .NET?**
  - How do non-generic collections (e.g., `ArrayList`) compromise type safety and performance?
  - What role do generics play in eliminating runtime casting and type checks?
  - How do generics enable code reusability without sacrificing type-specific behavior?
- **How does the JIT compiler handle generics for value types vs. reference types?**
  - Why does the JIT generate unique machine code for each value type used in a generic (e.g., `List<int>` vs. `List<long>`)?
  - Why can reference types (e.g., `List<string>`, `List<FileStream>`) share the same JIT-compiled code?
  - What memory layout differences exist between a generic collection storing `int` versus `string`?
- **How do generic constraints enhance type safety and expressiveness?**
  - What operations become possible when applying `where T : IComparable` that aren't allowed without constraints?
  - How does the new() constraint prevent runtime errors when invoking new T()?
  - Why would a `where T : struct` constraint be incompatible with `class`-based types?
- **Why are generic collections superior to non-generic alternatives?**
  - How does `Dictionary<TKey, TValue>` prevent `InvalidCastException` compared to `Hashtable`?
  - Why does adding an int to `List<int>` avoid heap allocations, while `ArrayList` causes boxing?
  - How do generic collections optimize memory usage for large datasets of value types?
- **How do generics unify type-safe patterns across interfaces, delegates, and methods?**
  - How does `IEnumerable<T>` enable compile-time validation of collection processing?
  - Why is `Func<TResult>` more efficient than a custom delegate for return-type polymorphism?
  - How can a generic method like `Swap<T>(ref T a, ref T b)` operate on both int and string without overloads?

## ASP.NET Core

## SQL Server

## Microservice Architecture
- Core question: **What problems do microservices solve that monoliths can't, and what new problems do they create?**
  - Define microservices vs monoliths using Amazon/Netflix case studies.
  - Explain "bounded context" with your past project example.
  - List 3 business consequences of getting boundaries wrong.
- Core question: **When do microservices actually ADD business value, and when are they overkill?**
  - Identify 5 red flags indicating microservices would hurt a project.
  - Describe 3 green flags where they shine.
  - Analyze a failed case study.
- Core Question: **What hidden operational costs do microservices introduce, and how do we mitigate them?**
  - Map 5 new infrastructure requirements (service mesh, distributed tracing) to $$$ impacts.
  - Explain 3 anti-patterns that destroy benefits of microservices (e.g.: nano-services, chatty interfaces).
  - How would the total cost of ownership ([TCO](https://media.amazonwebservices.com/AWS_TCO_Web_Applications.pdf)) realistically compare between a monolith and microservices? Is there any rule of thumb?
- Core Question: **How do microservices communicate without creating fragile distributed monoliths?**
  - Contrast synchronous (REST/gRPC) vs asynchronous (events/queues) approaches
  - Diagnose 3 real-world failures: "When DoorDash had payment service outages, why did orders still process?"
  - Sketch solutions using patterns: Circuit Breaker, Saga, Dead Letter Queue
- Core Question: **How do we manage data without shared databases while avoiding insanity?**
  - Explain the "Database per Service" rule with boundaries
  - Solve 3 real consistency issues: "How does Amazon handle cart inventory across 10 services?"
  - Evaluate tradeoffs: Eventual Consistency vs Distributed Transactions
- Core Question: **Why do microservices force changes to team structure and delivery pipelines?**
  - Connect Conway's Law to service boundaries ("If teams own services, how does Spotify organize squads?")
  - Design DevOps requirements for safe deployments (feature flags, canary releases)
  - Plan team topology: When to use stream-aligned vs platform teams
- Core Question: **How would I architect a solution and convince stakeholders it's right/wrong?**
  - Build a decision tree: "Choose monolith/microservices based on these 7 factors"
  - Create a stakeholder presentation: "3 slides to explain why our project needs microservices (or doesn't)"
  - Defend against objections: "But what about debugging/transactions/team skills?

## Docker
- What is a container? What is containerization?
- What is an image? What are 2 important principles of image?
- What is a registry? What is repository and how it is different from registry
- What is Docker Compose?

## GitHub Actions