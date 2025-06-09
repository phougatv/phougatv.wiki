## Multi-threading
- During a high-volume SWIFT payment batch, two concurrent threads read an account balance as $10,000. One initiates a $9,000 corporate payment while the other processes a $8,000 transfer. Both succeed, leaving a negative balance. How would you:
  - Reproduce this using a unit test with `Parallel.For`
  - Fix it using both `Interlocked.CompareExchange` and pessimistic locking
  - Prevent it through database-level concurrency control?
- 

<!--
#### 1. What is the purpose of the `Program.cs` file in an ASP.NET Core application, and how does it set up the application host?
#### 2. How does the ASP.NET Core request pipeline work, and what role do middleware components play?
#### 3. What is the difference between IHost and IWebHost in ASP.NET Core?
#### 4. How do you configure an ASP.NET Core application to run on a specific port?
#### 5. What is the Startup.cs file (or its equivalent in newer versions), and what are its key responsibilities?
#### 6. How does dependency injection work in ASP.NET Core, and why is it built into the framework?
#### 7. What is the purpose of the appsettings.json file, and how can you access its values in code?
-->

<!--
- How would you add a custom middleware to log incoming requests and their response times? What considerations ensure it doesn’t impact performance?
- What are the differences between AddScoped, AddTransient, and AddSingleton when registering services in ASP.NET Core?
- How does the ASP.NET Core hosting model support cross-platform deployment (e.g., Windows vs. Linux)?
- What is the role of IApplicationBuilder in configuring the request pipeline, and how do you conditionally add middleware based on the environment?
- How would you handle configuration changes in appsettings.json without restarting the application?
- What is the purpose of the Kestrel web server, and how does it integrate with ASP.NET Core?
- How do you enable HTTPS redirection in an ASP.NET Core application, and what security considerations apply?
- How does ASP.NET Core’s middleware pipeline handle exceptions, and how would you implement a global exception handler middleware?
- What are the performance implications of synchronous vs. asynchronous middleware, and how would you optimize a middleware-heavy pipeline?
- How would you configure ASP.NET Core to run behind a reverse proxy like Nginx, including handling forwarded headers?
- What is the role of IHostBuilder in advanced scenarios, such as integrating with third-party IoC containers?
- How would you implement a custom hosting model for an ASP.NET Core application running in a specialized environment (e.g., serverless)?
- How does ASP.NET Core’s dependency injection system handle circular dependencies, and what strategies can you use to resolve them?
- What are the implications of using IHostedService for background tasks, and how would you manage long-running tasks in a financial application?
- How would you profile and optimize the startup time of an ASP.NET Core application with a complex dependency graph?
-->