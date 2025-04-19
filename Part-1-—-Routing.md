## 1. Role of routing
The routing middleware (`UseRouting`) performs 2 tasks:
- **Endpoint matching:** Directs incoming requests to the correct endpoint (`controller/action-method`)
- **Metadata attachment:** Attaches endpoint-specific metadata (e.g. authorization policies) to `HttpContext` for later use by authorization middleware.

It is added to the HTTP request pipeline in `Program` class as follows:
```csharp
var builder = WebApplication.CreateBuilder(args);
// ---------- Configure services to the container ----------
// Services left out for simplicity

var app = builder.Build();
// ------------ Configure HTTP request pipeline ------------
app.UseRouting();        // ← Routing middleware
app.Run();
```

## 2. How routing works
When a request arrives, the routing middleware executes these phases:
- **URL matching:**
  - _Gathers all endpoints with templates that potentially match the request path_. Example, for an incoming request with route `/users/list`, the following registered routes will be matched: `/users/list`, `/users/{id:int}`, and `/users/{name}`
  - _Applies route constraints to filter out invalid matches_.
    - `/users/list`: Remains ✅.
    - `/users/{id:int}`: Rejected ❌, because "list" isn't an integer.
    - `/users/{name}`: Remains ✅, because "list" is a valid string.
  - _Selects the best match based on the precedence rules_, in this case literal routes like `/users/list` are prioritized over parameterized routes like `/users/{name}`.
- **Attaches data to the `HttpContext`:** It stores the matched-endpoint and route-values in the request's `HttpContext` for later use.
  - Matched endpoint, accessed via `HttpContext.GetEndpoint()`.
  - Route values, accessed via `HttpContext.Request.RouteValues["route_key"]`.
  - Metadata: Authorization policies (`[Authorize]`), CORS rules, etc. are attached to the endpoint.

As per MSDN:
> The routing middleware (`UseRouting`) _matches the request URL to an endpoint_. The URL matching occurs in phases and each phase returns a collection of matches, which is narrowed down further by the next phase.
> - First phase processes the URL path against the set of endpoints and their route templates, collecting all of the matches.
> - Second phase takes the preceding list and removes matches that fail with route constraints applied.
> - Third phase takes the preceding list and removes matches that fail the set of [MatcherPolicy](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.routing.matcherpolicy) instances.
> - Fourth phase uses the [EndpointSelector](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.routing.matching.endpointselector) to make a final decision from the preceding list.

The visual flow of the request within the routing middleware:
```
🌐 Request Enters the Routing Middleware
            |
🗺️ URL Matching
            |
🔍 Constraint Checks
            |
✅ Endpoint Selection
            |
📌 Attach Endpoint and its metadata and Route-Values to HttpContext
```

## 3. Routing's role in authorization
Routing in ASP.NET Core isn't just about directing requests—it's the first step in the security chain that sets the stage for authorization middleware.
From previous section, we know that routing matches the incoming request URL to the app's registered endpoints. When a successful match occurs, it stores that endpoint along with the endpoint's metadata in the `HttpContext` of the request. `UseAuthorization` middleware reads this metadata to determine what rules to enforce.

**In short:** Routing tells authorization "Here's where the request is going and what rules apply." Authorization then enforces those rules.

Consider the following code snippet:
```csharp
public class SalaryController
{
  [Authorize(Roles = "Employee")]
  public IActionResult GetSalarySlip() => Ok("Get");
}
```
Routing attaches all attributes (`[Authorize(Roles = "Employee")]`, `[AllowAnonymous]`) as the metadata to the endpoint (`controller/action-method`). This metadata is then used by authorization middleware to authorize the request. That's why order matters:
```csharp
app.UseRouting();  
app.UseAuthorization();  // ← Reads endpoint metadata set by routing
```

## 4. Learn more
- [Routing basics](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing#routing-basics)
- [Best URL matching](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing#urlm)
- [Route template precedence and endpoint selection order](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing#route-template-precedence-and-endpoint-selection-order)