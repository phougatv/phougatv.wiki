# Q&A

## 1. Explain the middleware pipeline in ASP.NET Core. How does the order of middleware registration affect request processing, and what happens if middleware components are registered in the wrong order (e.g., error handling after authentication)?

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

## 2. Demonstrate three different ways to create custom middleware (e.g., inline with `Use`, class-based with convention, and `IMiddleware`). When would you prefer `IMiddleware` over convention-based middleware, and why?

## 3. How does the `Map` extension method differ from `MapWhen`? Write a code snippet showing how to branch the pipeline for requests starting with "/admin" using both methods. What are the performance implications of each?

## 4. What is the difference between `app.Use()` and `app.Run()`? How does `Run` affect the middleware pipeline's termination, and when would you use it instead of `Use`?

## 5. How would you short-circuit the middleware pipeline and immediately return a response from a middleware component? What precautions should be taken to ensure subsequent middleware is bypassed correctly?

## 6. Explain how to modify the response after it has been processed by subsequent middleware. For example, how would you append a footer to the response HTML or log response details after the response is generated?

## 7. Describe how to handle exceptions globally using middleware. How does `UseExceptionHandler` work under the hood, and when would you create a custom exception-handling middleware instead?

## 8. How do you access scoped services (e.g., a DbContext) within middleware? Why can’t you inject them directly into the middleware constructor, and what is the correct approach?

## 9. What is the purpose of `IApplicationBuilder` in configuring middleware? How does it build the middleware pipeline during application startup?

## 10. How would you conditionally execute middleware for specific routes (e.g., apply CORS only to "/api/** endpoints) without using `Map`? Can you achieve this with `UseWhen`? Provide an example.

## 11. Compare and contrast middleware with MVC filters. When would you choose middleware over an action filter for cross-cutting concerns like logging or authorization?

## 12. Explain the role of `UseRouting` and `UseEndpoints` in the middleware pipeline. Why is it critical to place authentication (`UseAuthentication`) and authorization (`UseAuthorization`) middleware between them?

## 13. How does the `HttpContext.Items` collection facilitate data sharing between middleware components? What are the lifetime and scope of data stored in this collection?

## 14. What are the performance pitfalls to avoid when writing custom middleware? Discuss scenarios like blocking calls, excessive allocations, or improper use of DI.

## 15. How would you dynamically reconfigure the middleware pipeline at runtime based on configuration settings (e.g., enabling/disabling a middleware in development vs production)?

## 16. Describe the process of unit testing a middleware component. How would you mock `HttpContext`, `RequestDelegate`, and other dependencies to verify middleware behavior?

## 17. What is the difference between `UseDeveloperExceptionPage` and `UseExceptionHandler`? Under what circumstances would you use both in the same pipeline?

## 18. How do the `UseStaticFiles` and `UseFileServer` middlewares work? Why might you place `UseStaticFiles` before `UseRouting` in the pipeline?

## 19. Explain how health checks are implemented as middleware. How does `UseHealthChecks` integrate with endpoints, and how would you customize the response format?

## 20. In a modular application, how would you encapsulate middleware into a reusable library? What interfaces or patterns would you use to make it configurable?

## 21. What happens if a middleware throws an exception after the response has already started (e.g., headers sent)? How does ASP.NET Core handle this, and how can you mitigate it?

## 22. How does the `IMiddleware` interface resolve the limitation of convention-based middleware regarding dependency injection? Provide an example of middleware with dependencies injected via `IMiddleware`.

## 23. When using terminal middleware (e.g., `Run`), how do you ensure it doesn’t interfere with other middleware that needs to handle specific routes or conditions?

## 24. Discuss the role of middleware in implementing security headers (e.g., HSTS, CSP). How would you create a middleware to add custom security headers to every response?

## 25. What is the significance of the `Invoke` or `InvokeAsync` method in middleware? How does the `RequestDelegate` parameter facilitate the pipeline’s continuation?

---

# Real-world scenarios where middleware would be a good fit

## 