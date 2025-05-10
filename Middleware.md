# Table of content
- [Questions and Answers](#questions-and-answers)
  - [1. Explain the middleware pipeline in ASP.NET Core. How does the order of middleware registration affect request processing, and what happens if middleware components are registered in the wrong order (e.g., error handling after authentication)?](#1-explain-the-middleware-pipeline-in-aspnet-core-how-does-the-order-of-middleware-registration-affect-request-processing-and-what-happens-if-middleware-components-are-registered-in-the-wrong-order-eg-error-handling-after-authentication)
- [Real-world scenarios]()

## Questions and Answers

### 1. Explain the middleware pipeline in ASP.NET Core. How does the order of middleware registration affect request processing, and what happens if middleware components are registered in the wrong order (e.g., error handling after authentication)?

In ASP.NET Core, the middleware pipeline is a sequence of components, arranged in pre-defined order, that processes HTTP requests and responses. These components that are chained together to make up the pipeline are called _middleware components/middleware_, each powered by a _request delegate_.

The middleware registration is significant because the order in which middlewares are added is the order in which they will be invoked on requests and the reverse order for the responses. For example:
> [!NOTE]
> Middleware A → Middleware B → Middleware C (_request flow_)<br>
> Middleware C → Middleware B → Middleware A (_response flow_)

There are scenarios where middleware often depends on the state of `HttpContext` set by the previous middleware. For example:
> [!NOTE]
> Authentication (`UseAuthentication`) sets `HttpContext.User`, which authorization (`UseAuthorization`) requires.<br>
> If reversed, authorization has no user identity to evaluate.

If the order, in which the middlewares are registered, is not correct, then it could lead to security, performance, and functionality issues.
- **Security**—When `UseExceptionHandler` is not the first middleware in the pipeline. Any middleware before it, upon encountering an error, may return raw response exposing sensitive data like stack traces, especially in production.
- **Performance**—If `UseStaticFiles` is placed after `UseAuthorization`, this impacts performance degradation because `UseAuthorization` performs costly operations like token validation and DB queries (in some cases). This is also functional issue, because static files which were meant to be accessed without any restrictions, now could not be served to users who are unauthorized.
- **Functionality**—In a SPA (Single-page application) if `UseCors` is added after `UseStaticFiles`, static files responses lack CORS headers, causing browsers to block cross-origin JS requests. This breaks SPA's ability to load assets like scripts or images.

If error-handling middleware (`UseExceptionHandler`) is placed after authentication middleware (`UseAuthentication`), exceptions during authentication (e.g., token validation failures) won't be caught by the error handler. This results in raw errors being returned to the client, risking exposure of highly sensitive data like DB connection strings in stack traces.

As per Microsoft's recommendation, error handling should always come first and here is how various middlewares are added to the pipeline, recommended by Microsoft.
```csharp
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
using WebMiddleware.Data;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseMigrationsEndPoint();
}
else
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();
// app.UseCookiePolicy();

app.UseRouting();
// app.UseRateLimiter();
// app.UseRequestLocalization();
// app.UseCors();

app.UseAuthentication();
app.UseAuthorization();
// app.UseSession();
// app.UseResponseCompression();
// app.UseResponseCaching();

app.MapRazorPages();
app.MapDefaultControllerRoute();

app.Run();
```

<!--
### Middleware component
It is a software unit, which could be a reusable class or an in-line anonymous method, that processes HTTP request and response. It can inspect, performs a specific task (e.g., logging, authentication, etc.), and decides whether to pass the request to the next component in the sequence or terminate it and return the response. The process of terminating the request is called _short-circuiting the request_ and the middleware that terminates the request is called _terminating middleware_. Let's think of a task in our application that might require a custom middleware component?

Here are the questions designed to cover the breadth and depth of ASP.NET Core middleware concepts, including nuances and advanced scenarios:
-->

### 2. Demonstrate three different ways to create custom middleware (e.g., inline with `Use`, class-based with convention, and `IMiddleware`). When would you prefer `IMiddleware` over convention-based middleware, and why?

### 3. How does the `Map` extension method differ from `MapWhen`? Write a code snippet showing how to branch the pipeline for requests starting with "/admin" using both methods. What are the performance implications of each?

### 4. What is the difference between `app.Use()` and `app.Run()`? How does `Run` affect the middleware pipeline's termination, and when would you use it instead of `Use`?

### 5. How would you short-circuit the middleware pipeline and immediately return a response from a middleware component? What precautions should be taken to ensure subsequent middleware is bypassed correctly?

### 6. Explain how to modify the response after it has been processed by subsequent middleware. For example, how would you append a footer to the response HTML or log response details after the response is generated?

### 7. Describe how to handle exceptions globally using middleware. How does `UseExceptionHandler` work under the hood, and when would you create a custom exception-handling middleware instead?

### 8. How do you access scoped services (e.g., a DbContext) within middleware? Why can’t you inject them directly into the middleware constructor, and what is the correct approach?

### 9. What is the purpose of `IApplicationBuilder` in configuring middleware? How does it build the middleware pipeline during application startup?

### 10. How would you conditionally execute middleware for specific routes (e.g., apply CORS only to "/api/** endpoints) without using `Map`? Can you achieve this with `UseWhen`? Provide an example.

### 11. Compare and contrast middleware with MVC filters. When would you choose middleware over an action filter for cross-cutting concerns like logging or authorization?

### 12. Explain the role of `UseRouting` and `UseEndpoints` in the middleware pipeline. Why is it critical to place authentication (`UseAuthentication`) and authorization (`UseAuthorization`) middleware between them?

### 13. How does the `HttpContext.Items` collection facilitate data sharing between middleware components? What are the lifetime and scope of data stored in this collection?

### 14. What are the performance pitfalls to avoid when writing custom middleware? Discuss scenarios like blocking calls, excessive allocations, or improper use of DI.

### 15. How would you dynamically reconfigure the middleware pipeline at runtime based on configuration settings (e.g., enabling/disabling a middleware in development vs production)?

### 16. Describe the process of unit testing a middleware component. How would you mock `HttpContext`, `RequestDelegate`, and other dependencies to verify middleware behavior?

### 17. What is the difference between `UseDeveloperExceptionPage` and `UseExceptionHandler`? Under what circumstances would you use both in the same pipeline?

### 18. How do the `UseStaticFiles` and `UseFileServer` middlewares work? Why might you place `UseStaticFiles` before `UseRouting` in the pipeline?

### 19. Explain how health checks are implemented as middleware. How does `UseHealthChecks` integrate with endpoints, and how would you customize the response format?

### 20. In a modular application, how would you encapsulate middleware into a reusable library? What interfaces or patterns would you use to make it configurable?

### 21. What happens if a middleware throws an exception after the response has already started (e.g., headers sent)? How does ASP.NET Core handle this, and how can you mitigate it?

### 22. How does the `IMiddleware` interface resolve the limitation of convention-based middleware regarding dependency injection? Provide an example of middleware with dependencies injected via `IMiddleware`.

### 23. When using terminal middleware (e.g., `Run`), how do you ensure it doesn’t interfere with other middleware that needs to handle specific routes or conditions?

### 24. Discuss the role of middleware in implementing security headers (e.g., HSTS, CSP). How would you create a middleware to add custom security headers to every response?

### 25. What is the significance of the `Invoke` or `InvokeAsync` method in middleware? How does the `RequestDelegate` parameter facilitate the pipeline’s continuation?

---

## Real-world scenarios where middleware would be a good fit

Here are real-world scenarios followed by questions to probe your understanding of middleware design and implementation in ASP.NET Core:

### **Scenario 1: Request Logging & Correlation ID**
Your team needs to log every incoming request and its corresponding response, including a unique `X-Correlation-ID` header for tracing. The middleware should:  
- Generate a correlation ID if not provided in the request.  
- Log the request path, method, and correlation ID.  
- Log the response status code and duration.  

**Question**:  
How would you design this middleware to ensure async logging (e.g., using `ILogger` with Serilog) without blocking the pipeline? How do you guarantee the correlation ID is accessible in subsequent middleware and controllers? What pitfalls might arise with `HttpContext.Items` vs. `HttpContext.Response.Headers`?  

---

### **Scenario 2: Rate Limiting for API Endpoints**  
A public API is being abused by clients making too many requests. You need to enforce rate limiting (e.g., 100 requests/minute per IP) for all `/api/**` endpoints.  

**Question**:  
How would you implement rate-limiting middleware that tracks IP-based request counts? How do you handle concurrent requests from the same IP (e.g., thread safety)? Would you use `MemoryCache` or a distributed cache like Redis, and why? How would you short-circuit requests with a `429 Too Many Requests` response?  

---

### **Scenario 3: Custom Authentication for Internal Microservices**  
Microservices in a private network use a custom `X-Api-Key` header for authentication. You need middleware to validate the key against a database and reject unauthorized requests.  

**Question**:  
Where in the pipeline should this middleware be placed relative to routing, authentication, and authorization? How would you avoid repeated database lookups (e.g., caching valid keys)? How do you handle token validation failures (e.g., custom JSON error response vs. ChallengeResult)?  

---

### **Scenario 4: Request/Response Transformation**  
Legacy clients send XML requests, but your API expects JSON. You need middleware to:  
- Convert XML request bodies to JSON before reaching the controller.  
- Convert JSON responses back to XML for specific clients (based on `Accept` header).  

**Question**:  
How would you modify the request/response body streams without breaking the pipeline? Why is enabling `EnableBuffering` critical here? How do you ensure proper encoding and handle malformed XML?  

---

### **Scenario 5: A/B Testing Feature Toggles**  
You need to route users to different controller actions based on a feature flag (e.g., `X-Feature-Version: v2` cookie). The middleware should rewrite the request path (e.g., `/home` → `/home-v2`) if the flag is active.  

**Question**:  
How would you integrate feature-flag middleware with routing (`UseRouting`/`UseEndpoints`)? How do you preserve the original request path for logging? What are the risks of path rewriting after authentication middleware?  

---

### **Scenario 6: Health Check & Maintenance Mode**  
During deployments, you want to return a `503 Service Unavailable` response for all requests except `/health` and `/status`.  

**Question**:  
How would you design middleware to short-circuit non-healthcheck requests during maintenance? How do you ensure this middleware runs early in the pipeline? What conflicts could arise with other terminal middleware like `UseStaticFiles`?  

---

### **Scenario 7: GDPR Compliance**  
To comply with GDPR, you need middleware that:  
- Adds `Secure`, `SameSite`, and `HttpOnly` flags to all cookies.  
- Removes the `Server` header from responses.  
- Validates that no sensitive data (e.g., PII) is logged.  

**Question**:  
How would you intercept and modify outgoing response headers/cookies? How do you sanitize logging output without impacting performance? Should this middleware run before or after exception handling?  

---

### **Scenario 8: Websocket Authentication**  
WebSocket endpoints (`/ws/**`) require JWT authentication. You need middleware to validate the token before upgrading the connection.  

**Question**:  
How does middleware handle WebSocket requests differently from HTTP? How do you extract the JWT from the WebSocket request (e.g., query string vs. headers)? Why is it critical to authenticate before calling `AcceptWebSocketAsync`?  

---

### **Scenario 9: Localization & Culture Handling**  
Users can select a language preference via a cookie or `Accept-Language` header. The middleware should set `CultureInfo.CurrentCulture` for the request.  

**Question**:  
Where in the pipeline should culture middleware run? How do you handle fallback cultures (e.g., `en-US` → `en`)? Why is thread-safe culture setting important, and how is it achieved?  

---

### **Scenario 10: Response Compression for Mobile Clients**  
Mobile clients with slow connections require compressed responses (gzip/Brotli) for large JSON payloads.  

**Question**:  
How does `UseResponseCompression` work under the hood? When would you place it relative to middleware like `UseRouting` or `UseStaticFiles`? How do you conditionally disable compression for small responses?