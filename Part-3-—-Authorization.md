## 1. Role of authorization
The authorization answers "Is this user allowed to access this resource?". It works after authentication and relies on:
- `HttpContext.Endpoint`, data set by the routing middleware.
- `HttpContext.User`, data set by the authentication middleware.

## 2. Types of authorization
### 2.i Role-based authorization (for coarse-grained control)
Upon successful log in, we are assigned one or more roles (e.g., `Admin`, `Manager`, `Employee`), these roles are predefined and access to resources is granted based on them. Role-based authorization is ideal for _coarse-grained_ control in structured hierarchies.

Fixed roles and static permissions work better in corporate hierarchies such as `TeamMember`, `TeamLead`, `TeamManager`, `ProjectManager` etc.

Here are ways in which one can apply roles via `[Authorize]` attribute:
- Applying single role to the endpoint:
  ```csharp
  [Route("api/[controller]")]
  [ApiController]
  [Authorize(Roles = "Manager")]
  public class ManagerController : ControllerBase
  {
    [HttpGet]
    public IActionResult ManagerOnly() => Ok("To access this endpoint, the users must have at least 'Manager' role");
  }
  ```

- Specifying multiple roles in a single `[Authorize]` attribute (e.g., `Roles = "Hr, Manager"`) uses **`Logical OR`**—the user needs at least one role to access the endpoint:
  ```csharp
  [Route("api/[controller]")]
  [ApiController]
  [Authorize(Roles = "Hr,Manager")]
  public class SalaryController : ControllerBase
  {
    [HttpGet("salary-slip")]
    public IActionResult GetSalarySlip() => Ok("To access this endpoint, the users must have either 'Hr' or 'Manager' role");
  }
  ```

- Specifying a different role in multiple `[Authorize]` attribute uses **`Logical AND`**—the user needs both the roles to access the endpoint:
  ```csharp
  [Route("api/[controller]")]
  [ApiController]
  [Authorize(Roles = "Hr")]
  [Authorize(Roles = "Manager")]
  public class SalaryController : ControllerBase
  {
    [HttpGet("salary-slip")]
    public IActionResult GetSalarySlip() => Ok("To access this endpoint, the users must have both 'Hr' and 'Manager' role");
  }
  ```

### 2.ii Claim-based authorization (for fine-grained control)
A Claim is key-value pair (e.g., `Email: alice@example.com`, `Permission: DeleteUser`, `Department: Finance` etc.) representing a user’s attribute. Claims enable _fine-grained_ authorization by validating specific user properties.

- Add claims after successful login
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
      new Claim(ClaimTypes.Role, user.Role)      // Role claim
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

- Create a policy for the claim: In `Program.cs`, define a policy that requires the `Department` claim. The policy is applied to an endpoint via `[Authorize]` attribute and that endpoint is only accessible by the user that has been authenticated and has all the required claims and roles of the policy.
  ```csharp
  builder.Services.AddAuthorization(options =>
  {
    options.AddPolicy("FinanceOnly", policy =>
      policy.RequireClaim("Department", "Finance"));    // Requires Department = Finance
  });
  ```

- Apply the policy to an endpoint
  ```csharp
  [Authorize(Policy = "FinanceOnly")]
  // This endpoint is accessible by the user that has "Department = Finance" claim
  public IActionResult FinanceDashboard()
  {
    return Ok();
  }
  ```
### 2.iii Policy-based authorization
It combines roles, claims, and custom logic into reusable policies for granular control. The Policy-based authorization is highly flexible, making it ideal for complex applications like financial systems requiring multiple checks.

- Add claims after successful login
  ```csharp
  [HttpPost("login")]
  public IActionResult Login([FromBody] LoginRequest request)
  {
    // Code left out for simplicity

    // Create claims (including roles and custom claims)
    var claims = new List<Claim>
    {
      new Claim(ClaimTypes.Email, user.Email),
      new Claim("Department", user.Department),  // Department claim
      new Claim("IsExecutive", user.IsExecutive) // IsExecutive claim
      new Claim(ClaimTypes.Role, user.Role)      // Role claim
    };

    // Code left out for simplicity
    return Ok(new { Token = new JwtSecurityTokenHandler().WriteToken(token) });
  }
  ```

- Create multiple policies
  ```csharp
  builder.Services.AddAuthorization(options =>
  {
    // Combine claims and roles
    options.AddPolicy("FinanceEditor", policy => policy
      .RequireRole("Editor")
      .RequireClaim("Department", "Finance"));

    options.AddPolicy("IsExecutive", policy => policy
      .Requirements.Add(new IsExecutive(true));
  });
  ```

- Apply the policies to endpoints
  ```csharp
  [Authorize(Policy = "FinanceEditor")]
  // This endpoint is accessible by the user that has both "Department = Finance" claim as well as the "Editor" role
  public IActionResult EditFinanceDashboard()
  {
    return Ok();
  }

  // applying multiple `[Authorize]` attributes requires the user to satisfy all policies (`logical AND`)
  [Authorize(Policy = "IsExecutive")]
  [Authorize(Policy = "FinanceEditor")]
  public IActionResult DeleteFinanceDashboard()
  {
    return Ok();
  }
  ```

## 3. How authorization works
### 3.i Role of `[Authorize]` attribute
- **Specify Authentication Schemes:** It can specify authentication schemes (e.g., `[Authorize(AuthenticationSchemes = "Bearer")]`) that must be used to authenticate the user.
- **Attaches authorization metadata:** It marks the endpoints (`controllers/action-methods`) as requiring authorization
- **Specifies Policies/Roles/Claims:** Defines what requirements a request must satisfy (e.g., `[Authorize(Roles = "Admin")]`) to successfully access the requested endpoint.

### 3.ii `AddAuthorization`—Registering services and policies
The `AddAuthorization` method is called in the `ConfigureServices` method (or `Program.cs` in newer versions) to set up authorization services and register policies in `AuthorizationOptions` in the dependency injection (DI) container.
- **Registers authorization ervices:** Calling `services.AddAuthorization()` adds essential authorization services to the DI container.
- **Defines policies:** We can define named policies using `options.AddPolicy`. Policies are reusable sets of requirements (e.g., roles, claims, or custom logic) that incoming request must meet to access resources.

Here is how to register policies:
```csharp
builder.Services.AddAuthorization(options =>
{
  // Policy requiring the "Editor" role and "Department" claim with value "Finance"
  options.AddPolicy("FinanceEditor", policy => policy
    .RequireRole("Editor")
    .RequireClaim("Department", "Finance"));

  // Policy requiring a custom requirement (e.g., IsExecutive = true)
  options.AddPolicy("IsExecutive", policy => policy
    .Requirements.Add(new IsExecutive(true)));
});
```
- `FinanceEditor` policy combines role-based and claim-based authorization, requiring the `"Editor"` role and a `"Department"` claim with value `"Finance"`.
- `IsExecutive` policy uses a custom requirement (`IsExecutive`), which might involve a custom handler to verify executive status.

Policies registered with `AddAuthorization` are stored in [Authorization Options](https://github.com/dotnet/aspnetcore/blob/a452f87d89b0ca70f5850a0e433604874b3fd651/src/Security/Authorization/Core/src/AuthorizationOptions.cs#L14) in the DI container and can be referenced by name in `[Authorize]` attributes (see section 3.i).

### 3.iii `UseAuthorization`—Middleware workflow
The authorization middleware is where the actual authorization of the incoming request takes place. This middleware uses the metadata of the authorize attribute and policies & services registered during `AddAuthorization` extension method.

- The policies registered during the call to `AddAuthorization` extension method are fetch by [Authorization Policy Provider](https://github.com/dotnet/aspnetcore/blob/a452f87d89b0ca70f5850a0e433604874b3fd651/src/Security/Authorization/Core/src/DefaultAuthorizationPolicyProvider.cs#L15). This provider retrieves them from [Authorization Options](https://github.com/dotnet/aspnetcore/blob/a452f87d89b0ca70f5850a0e433604874b3fd651/src/Security/Authorization/Core/src/AuthorizationOptions.cs#L14) in the DI container during the [Authorization Middleware](https://github.com/dotnet/aspnetcore/blob/main/src/Security/Authorization/Policy/src/AuthorizationMiddleware.cs#L47C5-L53C6) constructor call:
  ```csharp
  public AuthorizationMiddleware(RequestDelegate next, IAuthorizationPolicyProvider policyProvider)
  {
    _next = next ?? throw new ArgumentNullException(nameof(next));
    _policyProvider = policyProvider ?? throw new ArgumentNullException(nameof(policyProvider));
    _canCache = false;
  }
  ```

- The metadata of `[Authorize]` attribute, applied to the endpoints, is fetched as follows: `var authorizeData = endpoint?.Metadata.GetOrderedMetadata<IAuthorizeData>() ?? Array.Empty<IAuthorizeData>();`

- This step combines all the authorization data (`[Authorize]` attributes) and explicit policies into a single [Authorization Policy](https://github.com/dotnet/aspnetcore/blob/main/src/Security/Authorization/Core/src/AuthorizationPolicy.cs#L17) using:
```csharp
//All requirements must be satisfied (logical AND)
policy = await AuthorizationPolicy.CombineAsync(_policyProvider, authorizeData, policies);
```

- The following code handles [Authorization Requirement Data](https://github.com/dotnet/aspnetcore/blob/main/src/Security/Authorization/Core/src/IAuthorizationRequirementData.cs#L11), which allows adding custom requirements e.g., `IsExecutive = true`:
  ```csharp
  var requirementData = endpoint?.Metadata?.GetOrderedMetadata<IAuthorizationRequirementData>() ?? Array.Empty<IAuthorizationRequirementData>();
  if (requirementData.Count > 0)
  {
    var reqPolicy = new AuthorizationPolicyBuilder();
    foreach (var rd in requirementData)
    {
      foreach (var r in rd.GetRequirements())
      {
        reqPolicy.AddRequirements(r);
      }
    }

    // Combine policy with requirements or just use requirements if no policy
    policy = (policy is null)
      ? reqPolicy.Build()
      : AuthorizationPolicy.Combine(policy, reqPolicy.Build());
  }
  ```

- In this step, it checks if the endpoint is marked with `[AllowAnonymous]` attribute and if it is, then it skips authorization (_but authentication still runs to populate the_ `HttpContext.User`) and allows the request to pass through to the next middleware:
  ```csharp
  // Allow Anonymous still wants to run authorization to populate the User but skips any failure/challenge handling
  if (endpoint?.Metadata.GetMetadata<IAllowAnonymous>() != null)
  {
    await _next(context);
    return;
  }
  ```

- Finally, If all requirements are met, the user is authorized, and the request proceeds to the next middleware. If any requirement fails, the middleware returns an appropriate response (e.g., 401 Unauthorized or 403 Forbidden), handled by [Authorization Middleware Result Handler](https://github.com/dotnet/aspnetcore/blob/main/src/Security/Authorization/Policy/src/AuthorizationMiddlewareResultHandler.cs#L12):
  ```csharp
  await authorizationMiddlewareResultHandler.HandleAsync(_next, context, policy, authorizeResult);
  ```

## 4. Learn more