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
- Adding routing middleware in the HTTP request pipeline in `Program.cs`
  ```csharp
  var builder = WebApplication.CreateBuilder(args);
  // ------------------ Configure services ------------------
  // Services left out for simplicity

  var app = builder.Build();
  // ------------------ Configure HTTP request pipeline ------------------

  app.UseRouting();        // ← Adding Routing middleware to the HTTP request pipeline
  ```
- When the request reaches the routing middleware (`UseRouting()`), it begins processing the request by:
  - **Matching the request to an endpoint:**
    - The middleware checks the request's URL path and HTTP method against all registered endpoints.
    - It validates route constraints (e.g., `{id:int}`) and discard routes with invalid constraints.
  - **Extracting route values:**
    - Upon successful matching, parameters are parsed and stored as route values.
  - **Attaching data to the request:**
    - The middleware stores 2 key pieces of information to [request feature](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/request-features?view=aspnetcore-9.0) on the request's `HttpContext`:
    - **Matched endpoint**, accessed via `HttpContext.GetEndpoint()`.
    - **Route values**, accessed via `HttpContext.Request.RouteValues`.

---

## 3. Authentication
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

In short
>💡 _The job of_ `UseAuthentication`, _is to authenticate the incoming request using the_ `Authentication Service`, `Authentication Scheme`, _and_ `Authentication Handler` _and if the authentication is successful, then set the request's_ `HttpContext.User` _property_.

### 3.1 Add authentication service to the container
```csharp
var builder = WebApplication.CreateBuilder(args);
// ------------------ Configure services ------------------
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(JwtBearerDefaults.AuthenticationScheme,
        options => builder.Configuration.Bind("JwtSettings", options))
    .AddCookie(CookieAuthenticationDefaults.AuthenticationScheme,
        options => builder.Configuration.Bind("CookieSettings", options));

var app = builder.Build();
// ------------------ Configure HTTP request pipeline ------------------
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