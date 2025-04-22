Ever wondered how the request is processed before it hits a secured endpoint? What checks it must pass through to access the endpoint? <br>
In this 3 part series, we will dissect how ASP.NET Core processes an HTTP request through 3 critical middlewares: _Routing_, _Authentication_, and _Authorization_.

### [Part 1 — Routing](https://github.com/phougatv/phougatv/wiki/Part-1-%E2%80%94-Routing)
Routing is the GPS of our application. We will try to answer the following:
- How does routing maps the incoming requests to correct endpoints?
- How and why does it attaches endpoint specific metadata to the `HttpContext` of the request?

### [Part 2 — Authentication](https://github.com/phougatv/phougatv/wiki/Part-2-%E2%80%94-Authentication)
Authentication establishes the identity of the incoming requests. We will learn about:
- `AddAuthentication` extension method and its role in authentication?
- `UseAuthentication` extension method and how does it establishes identity and sets it in the `HttpContext` of the request?
- What happens if authentication fails?

### [Part 3 — Authorization](https://github.com/phougatv/phougatv/wiki/Part-3-%E2%80%94-Authorization)
Authorization enforces the policies/roles/claims on an incoming request to see if it is authorized to access the endpoint. We will learn about:
- Policies, Roles, and Claims based authorization
- `[Authorize]` attribute
- How it uses the endpoint metadata (set by Routing) and identity (set by Authentication) to authorize the request?
- `AddAuthorization` extension method and its role in authorization?
- `UseAuthorization` extension method and how to enforce the said policies/roles/claims on the request?

It is important to know that the order in which these middlewares executes is important:
```
Routing (first)
    |
Authentication (second)
    |
Authorization (third)
```


<!--
## 1. Introduction
### 1.1 Purpose
This blog post is a guide to understanding how ASP.NET Core keeps our application secure. It answers questions like:
- How does the app know **where** an incoming request is going? (_Routing_)
- How does it confirms **who** the user is? (_Authentication_)
- How does it decide **what** the user is allowed to do? (_Authorization_)

### 1.2 Scope
We’ll try to explain three key parts of ASP.NET Core security work together:
- **Routing:** How the app maps URLs to code (like finding a house using an address).
- **Authentication:** How the app verifies user identities (like checking an ID card).
- **Authorization:** How the app enforces rules like:
  - **Roles:** _“Only admins can access this page.”_
  - **Claims:** _“Users with a ‘SecurityClearance’ badge can view confidential data.”_
  - **Policies:** _“Access is allowed only on weekdays.”_

### 1.3 Example
Imagine an employee trying to access a company’s payroll system:
- **Routing:** The app directs the request to the `/payroll` endpoint.
- **Authentication:** The app checks the employee’s login token (like a digital ID card).
- **Authorization:** The app verifies:
  - **Role:** Is the user an _HR Manager_?
  - **Claim:** Do they have _SecurityClearance_?
  - **Policy:** Is the request made during work hours?

If all checks pass, access is granted. If not, the app blocks the request.

---

## 2. Routing
The routing middleware (`UseRouting`) directs incoming requests to the correct endpoint, e.g., a controller's action method or minimal API. It is added to the HTTP request pipeline in `Program.cs`.
```csharp
var builder = WebApplication.CreateBuilder(args);
// registration of service to the DI container is left out for simplicity

var app = builder.Build();
app.UseRouting();        // ← Routing middleware
app.Run();
```

### 2.a How routing works
When a request arrives, the routing middleware:
- **Matches the request URL to an endpoint:**
  - It casts a wide net, gathering all potentially matching registered endpoints and their route templates. For an incoming request with route `/users/list`, the following registered routes will be matched: `/users/list`, `/users/{id:int}`, and `/users/{name}`
  - Applies route constraints to filter out invalid matches.
    - `/users/list`: Remains ✅.
    - `/users/{id:int}`: Rejected ❌, because "list" isn't an integer.
    - `/users/{name}`: Remains ✅, because "list" is a valid string.
  - Selects the best match based on the precedence rules, in this case literal routes like `/users/list` are prioritized over parameterized routes like `/users/{name}`.
- **Attaches data to the `HttpContext`:** It stores the _matched-endpoint_ and _route-values_ in the request's `HttpContext` for later use.
  - **Matched endpoint**, accessed via `HttpContext.GetEndpoint()`.
  - **Route values**, accessed via `HttpContext.Request.RouteValues["route_key"]`.

As per MSDN and for people looking for more technical explanation:
> The routing middleware (`UseRouting`) **matches the request URL to an endpoint**. The URL matching occurs in phases and each phase returns a collection of matches, which is narrowed down further by the next phase.
> - _First phase_ processes the URL path against the set of endpoints and their route templates, collecting all of the matches.
> - _Second phase_ takes the preceding list and removes matches that fail with route constraints applied.
> - _Third phase_ takes the preceding list and removes matches that fail the set of [MatcherPolicy](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.routing.matcherpolicy) instances.
> - _Fourth phase_ uses the [EndpointSelector](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.routing.matching.endpointselector) to make a final decision from the preceding list.

Here is the visual flow of the request within the routing middleware:
```
🌐 Request → 🗺️ URL Matching → 🔍 Constraint Checks → ✅ Endpoint Selection → 📌 Attach to HttpContext
```

### 2.b Learn more
- [Routing basics](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing#routing-basics)
- [Best URL matching](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing#urlm)
- [Route template precedence and endpoint selection order](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing#route-template-precedence-and-endpoint-selection-order)

---

## 3. Authentication
In short, the job of authentication middleware (`UseAuthentication`), is to authenticate the incoming request using the `Authentication Service`, `Authentication Scheme`, and `Authentication Handler`. If the authentication is successful, then set the request's `HttpContext.User` property.

As per MSDN:
> _Authentication is the process of determining a user's identity_.
> - Authentication Service, `IAuthenticationService`, uses registered authentication handlers to complete authentication-related actions, such as:
>   - Authenticating a user.
>   - Responding when an unauthenticated user tries to access a restricted resources.
> - [Authentication Scheme](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/?view=aspnetcore-9.0#authentication-scheme), is a name such as, `"Bearer"` and `"Cookie"`, that corresponds to:
>   - An authentication handler such as, `JwtBearerHandler` and `CookieAuthenticationHandler`.
>   - Options for configuring that specific instance of the handler.
> - [Authentication Handler](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/?view=aspnetcore-9.0#authentication-handler)
>   - Has the primary responsibility to authenticate users.
>   - Is a type that implements the behavior of a scheme.
>   - Construct [AuthenticationTicket](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.authenticationticket) objects representing the user's identity if authentication is successful.
>   - Return 'no result' or 'failure' if authentication is unsuccessful.

### 3.1 Add authentication service to the container
```csharp
var builder = WebApplication.CreateBuilder(args);
// -------------- Configure services into the container -------------
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(JwtBearerDefaults.AuthenticationScheme,
        options => builder.Configuration.Bind("JwtSettings", options))
    .AddCookie(CookieAuthenticationDefaults.AuthenticationScheme,
        options => builder.Configuration.Bind("CookieSettings", options));

var app = builder.Build();
// -------------- Configure HTTP request pipeline ---------------
//app.UseAuthentication();        // ← Adding Authentication middleware to the HTTP request pipeline

app.Run();
```

- `AddAuthentication(JwtBearerDefaults.AuthenticationScheme)` is implemented in [`AuthenticationServiceCollectionExtensions`](https://github.com/dotnet/aspnetcore/blob/main/src/Security/Authentication/Core/src/AuthenticationServiceCollectionExtensions.cs#L42) class
  - It configures `JwtBearerDefaults.AuthenticationScheme` (`"Bearer"`) as the default scheme for the application.
  - Registers core authentication services into the dependency injection (DI) container, such as:
    - `IAuthenticationService`
      - Orchestrates authentication tasks such as `AuthenticateAsync`, `ChallengeAsync` etc.
      - Resolves handlers and delegates work to them.
    - `IAuthenticationHandlerProvider`
      - Creates instances of authentication handlers such as, `JwtBearerHandler`, `CookieAuthenticationHandler`.
      - Initializes handlers with their scheme-specific options such as, token validation parameters, cookie settings.
    - `IAuthenticationSchemeProvider`
      - Provides access to registered schemes such as, `"Bearer"`, `"Cookies"`.
      - Retrieves the default scheme, `GetDefaultAuthenticateSchemeAsync()`.
- **`AddJwtBearer`**
  - Registers the `JwtBearerHandler` under the `"Bearer"` scheme along with the `JwtBearerOptions`.
  - Maps settings from the `"JwtSettings"` configuration section (e.g., Issuer, Audience, SigningKey) to the `JwtBearerOptions` object.
- **`AddCookie`**
  - Registers the `CookieAuthenticationHandler` under the `"Cookie"` scheme.
  - Maps settings from the `"CookieSettings"` configuration section to `CookieAuthenticationOptions` object.

### 3.2 Add authentication middleware to the HTTP pipeline in `Program.cs`
```csharp
var builder = WebApplication.CreateBuilder(args);
// ------------------ Configure services ------------------
//builder.Services
//    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
//    .AddJwtBearer(JwtBearerDefaults.AuthenticationScheme,
//        options => builder.Configuration.Bind("JwtSettings", options))
//    .AddCookie(CookieAuthenticationDefaults.AuthenticationScheme,
//        options => builder.Configuration.Bind("CookieSettings", options));

var app = builder.Build();
// ------------------ Configure HTTP request pipeline ------------------

app.UseAuthentication();        // ← Adding Authentication middleware to the HTTP request pipeline

app.Run();
```

We will now walk through the source code of [Authentication Middleware (`UseAuthentication`)](https://github.com/dotnet/aspnetcore/blob/df0c4597422b0e7592118cb9c7e40fa820d2ce0a/src/Security/Authentication/Core/src/AuthenticationMiddleware.cs#L40) and see what it does.
- **Tracks original request path:** The middleware initializes the `IAuthenticationFeature` on the `HttpContext` to track the original request path. This is used for redirects (e.g., returning to the original URL after login).
  ```csharp
  context.Features.Set<IAuthenticationFeature>(new AuthenticationFeature {
      OriginalPath = context.Request.Path,
      OriginalPathBase = context.Request.PathBase
  });
  ```

- **Check for request-handling schemes:** The middleware checks if any registered schemes implement `IAuthenticationRequestHandler`. These handlers can _short-circuit the pipeline_ (e.g., redirect to a login page or handle OAuth callbacks).
  ```csharp
  var handlers = context.RequestServices.GetRequiredService<IAuthenticationHandlerProvider>();
  foreach (var scheme in await Schemes.GetRequestHandlerSchemesAsync()) {
      var handler = await handlers.GetHandlerAsync(context, scheme.Name) as IAuthenticationRequestHandler;
      if (handler != null && await handler.HandleRequestAsync()) {
          return; // Stop processing (e.g., redirect to login)
      }
  }
  ```

- **Authenticates using the default scheme**
  If no handler short-circuits the request, the middleware uses the _default authentication scheme_ (e.g., `"Bearer"`) to authenticate the request:
  ```csharp
  var defaultAuthenticate = await Schemes.GetDefaultAuthenticateSchemeAsync();
  if (defaultAuthenticate != null) {
      // Use IAuthenticationService to authenticate the request
      var result = await context.AuthenticateAsync(defaultAuthenticate.Name);
      if (result?.Principal != null) {
          context.User = result.Principal; // ← Set the authenticated user
      }
  }
  ```
  - `context.AuthenticateAsync()` internally uses `IAuthenticationService`, which:
    - Resolves the handler for the scheme such as, `JwtBearerHandler` for `"Bearer"` scheme.
    - Invokes the handler's `AuthenticateAsync()` method to validate the credentials, such as JWT token, cookie etc.
  - `context.AuthenticateAsync()` returns [AuthenticationTicket](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.authenticationticket) objects representing the user's identity if authentication is successful.

---

## 4. Authorization
In previous parts of this post we observed that
- Routing middleware stores the details of the endpoint, that will be accessed by the incoming request, in the `HttpContext` of the request.
- Authentication middleware sets the value of `HttpContext.User` once the request is authenticated.

In this part we will see how authorization middleware uses these details to authorize an incoming request. We will also see how `Roles` and `Claims` are assigned to the user and how `Policy` is used to combine multiple roles and/or claims to elevate the control. In this part we will use JWT token to demonstrate authorization.

### 4.1 Role-based authorization
A **Role** is a named group representing a set of permissions. Users are assigned roles such as `"Admin"`, `"Manager"`, to control access to resources based on their responsibilities. Roles are a **coarse-grained** authorization mechanism. For example:
- `Admin`: Full system access (e.g., manage users, delete data, change role for other users)
- `Editor`: Modify (e.g., edit articles, publish posts)
- `Viewer`: Read-only access (e.g. view articles or reports)

During login process, when a user logs in using username/password, the roles for that user are embedded in the token generated after successful authentication.
#### 4.1.1 Using `JwtTokenGenerator.cs`, a user-defined class to generate JWT tokens:
```csharp
public static class JwtTokenGenerator
{
    public static String GenerateToken(User user)
    {
        var claims = new List<Claim>
        {
            new Claim(ClaimTypes.Name, username),
            new Claim(ClaimTypes.Role, "Admin"),    // ← Add 'Admin' role claim
            new Claim(ClaimTypes.Role, "Manager"),  // ← Add 'Manager' role claim
        };

        var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);
        var token = new JwtSecurityToken(
            issuer: "your-issuer",
            audience: "your-audience",
            claims: claims,
            signingCredentials: creds
        );

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

#### 4.1.2 In `Program` class set `RoleClaimType = ClaimTypes.Role`, since we are using JWT token.
```csharp
var builder = WebApplication.CreateBuilder(args);
// ------------------ Configure services ------------------

// Authentication setup
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(
        RoleClaimType = ClaimTypes.Role  // ← Map the "role" claim in the JWT to ClaimsPrincipal.Roles
        //... set other properties
    )

// Authorization setup
builder.Services
    .AddAuthorization();

var app = builder.Build();
// ------------------ Configure HTTP request pipeline ------------------
//app.UseAuthentication();        // ← Adding Authentication middleware to the HTTP request pipeline

app.Run();
```

#### 4.1.3 Apply role-based authorization:
- Applying `Admin` role to the API:
  ```csharp
  [Authorize(Roles = "Admin")]    // Users must have 'Admin' role
  [HttpGet("salary-slip")]
  public IActionResult GetSalarySlip() => Ok("Accessible only by users with 'Admin' role");
  ```

- **Logical OR**, user is only authorized to access the API when it has at least one role:
  ```csharp
  [Authorize(Roles = "Admin,Manager")]    // Users must either be 'Admin' or 'Manager'
  ```

- **Logical AND**, user is only authorized to access the API when it has all the roles:
  ```csharp
  [Authorize(Roles = "Admin")]
  [Authorize(Roles = "Auditor")]
  public IActionResult DeleteSalaryInfo() => Ok("Deleted");  // User must have both `Admin` and `Auditor` roles to access this endpoint.
  ```

### 4.2 Claim-based authorization
A Claim is key-value pair (e.g., Email: "alice@example.com") representing a user’s attribute. Claims enable **fine-grained** authorization by validating specific user properties. For example:
- `DateOfBirth: "2000-01-01"` → Age verification.
- `Department: "Finance"` → Department-specific access.
- `EmailVerified: "true"` → Restrict unverified emails.

Similar to role assignment, the claims are also set in the token when user successfully login in using the correct username/password.
- **Add claims during login:** Claims are added to the user's identity when they log in.
  ```csharp
  [HttpPost("login")]
  public IActionResult Login([FromBody] LoginRequest request)
  {
      // Validate user credentials
      var user = _userService.Authenticate(request.Email, request.Password);
      if (user == null) return Unauthorized();

      // Create claims (including roles and custom claims)
      var claims = new List<Claim>
      {
          new Claim(ClaimTypes.Email, user.Email),
          new Claim("Department", user.Department),  // Custom claim
          new Claim(ClaimTypes.Role, "Editor")       // Role claim
      };

      // Generate JWT token with claims
      var token = new JwtSecurityToken(
          issuer: _config["Jwt:Issuer"],
          audience: _config["Jwt:Audience"],
          claims: claims,
          signingCredentials: /* ... */
      );

      return Ok(new { Token = new JwtSecurityTokenHandler().WriteToken(token) });
  }
  ```
- **Define a policy requiring the claim:** In `Program.cs`, define a policy that checks for the `Department` claim:
  ```csharp
  builder.Services.AddAuthorization(options =>
  {
      options.AddPolicy("FinanceOnly", policy =>
          policy.RequireClaim("Department", "Finance"));    // Requires Department = Finance

      // Combine claims and roles
      options.AddPolicy("FinanceEditor", policy =>
          policy.RequireClaim("Department", "Finance")
                .RequireRole("Editor"));
  });
  ```
- **Apply the policy to an endpoint:** Use the policy in the `[Authorize]` attribute.
  ```csharp
  [Authorize(Policy = "FinanceOnly")]
  public IActionResult FinanceDashboard()
  {
      // Only accessible if the user has the "Department = Finance" claim
      return Ok();
  }
  ```

### 4.3 Policy-based authorization


## References
- [Routing basics](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing?view=aspnetcore-9.0#routing-basics)
- [URL matching](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing?view=aspnetcore-9.0#urlm)
- [Overview of ASP.NET Core authentication](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/)
- [JwtBearerHandler](https://github.com/dotnet/aspnetcore/blob/main/src/Security/Authentication/JwtBearer/src/JwtBearerHandler.cs)
- [CookieAuthenticationHandler](https://github.com/dotnet/aspnetcore/blob/main/src/Security/Authentication/Cookies/src/CookieAuthenticationHandler.cs)
- Extension methods
  - [`AddAuthentication`](https://github.com/dotnet/aspnetcore/blob/df0c4597422b0e7592118cb9c7e40fa820d2ce0a/src/Security/Authentication/Core/src/AuthenticationServiceCollectionExtensions.cs#L19)
  - [`AddAuthenticationCore`](https://github.com/dotnet/aspnetcore/blob/main/src/Http/Authentication.Core/src/AuthenticationCoreServiceCollectionExtensions.cs#L19)
  - [`AddJwtBearer`](https://github.com/dotnet/aspnetcore/blob/df0c4597422b0e7592118cb9c7e40fa820d2ce0a/src/Security/Authentication/JwtBearer/src/JwtBearerExtensions.cs#L75)
  - [`AddCookie`](https://github.com/dotnet/aspnetcore/blob/df0c4597422b0e7592118cb9c7e40fa820d2ce0a/src/Security/Authentication/Cookies/src/CookieExtensions.cs#L77)
-->