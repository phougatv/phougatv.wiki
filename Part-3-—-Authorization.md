## 1. Role of authorization
The authorization answers "Is this user allowed to access this resource?". It works after authentication and relies on:
- `HttpContext.Endpoint`, data set by the routing middleware.
- `HttpContext.User`, data set by the authentication middleware.

## 2. Types of authorization
### 2.i Role-based authorization (for coarse-grained control)
Upon successful log in, we are assigned one or more roles (e.g., `Admin`, `Manager`, `Employee`), these roles are predefined and access to resources is granted based on them. Roles are a _coarse-grained_ authorization mechanism.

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

- **`Logical OR`**, user is only authorized to access the API when it has at least one role:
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

- **`Logical AND`**, user is only authorized to access the API when it has both the roles:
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

- Create a policy for the claim: In `Program.cs`, define a policy that requires the `Department` claim. The policy is applied to an endpoint via `[Authorize]` attribute and that endpoint is only accessible by the user that has all the required claim and role of the policy.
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
It combines roles, claims, and custom logic into reusable policies for granular control. The policy-based authorization suits complex scenarios requiring multiple checks (e.g., financial systems).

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
      .RequireClaim("Department", "Finance");

    options.AddPolicy("IsExecutive", policy => policy
      .Requirement.Add(new IsExecutive(true));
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

  [Authorize(Policy = "IsExecutive")]
  [Authorize(Policy = "FinanceEditor")]
  // This endpoint is accessible by the user that has "Editor" role, "Department: Finance" claim, and custom "IsExecutive: true" claim
  public IActionResult DeleteFinanceDashboard()
  {
    return Ok();
  }
  ```

## 3. How authorization works
### 3.i Role of `[Authorize]` attribute
- Attaches authorization metadata: It marks the endpoints (`controllers/action-methods`) as requiring authorization
- Specifies Policies/Roles/Claims: Defines what requirements a request must satisfy (e.g., `[Authorize(Roles = "Admin")]`).


### 3.ii `AddAuthorization`—Configuring services
### 3.iii `UseAuthorization`—Middleware workflow

## 4. Learn more