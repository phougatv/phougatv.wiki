## 1. Role of authentication
The authentication works in 2 parts,
- First, we use `AddAuthentication` extension method, in the `Startup` class which,
  - adds default schemes for various authentication actions (e.g., `Authenticate`, `Challenge`, `Forbid`, etc.) and
  - register core authentication services to the DI container.
- Second, we add the authentication middleware by using `UseAuthentication`. The middleware is invoked for every incoming request and its role is to establish identity for the request. Once the identity is established, it sets the `HttpContext.User` property to a `ClaimsPrincipal` object representing the authenticated user.

## 2. Register services using `AddAuthentication`
The `AddAuthentication` is an extension method which is called in the `Startup.cs` file of the application. It basically configures various default schemes and registers core authentication service in the DI container which later will be used by the authentication middleware to authenticate an incoming request.

### 2.i. Configure authentication schemes
The following code sets the `DefaultScheme` to `"Bearer"`. This scheme is used for all authentication actions (e.g., `Authenticate`, `Challenge`, `Forbid` etc.) unless explicitly overridden.

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme);

```

Here is how the developer can explicitly override default scheme for each authentication action:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services
  .AddAuthentication(options => {
    options.DefaultScheme = "Bearer"; //Default for all actions
    options.DefaultSignInScheme = "Cookie"; //Explicitly defined scheme for Sign-in
    //options.DefaultSignOutScheme
    //options.DefaultAuthenticateScheme
    //options.DefaultChallengeScheme
    //options.DefaultForbidScheme
  })
  .AddJwtBearer()
  .AddCookie();
```

As you can see the `DefaultScheme` is set to `"Bearer"` and `DefaultSignInScheme` is set to `"Cookie"`. So, whenever the application receives sign-in request, it will use `"Cookie"`, because that's the default sign-in scheme. For authentication, the middleware uses the `DefaultAuthenticateScheme`. If it's not explicitly configured, the `DefaultScheme` acts as a fallback.

In this example, since `DefaultAuthenticateScheme` is not set, the application uses the `DefaultScheme` (`"Bearer"`) to authenticate requests.

### 2.ii. Register core authentication services
During the execution of the `AddAuthentication` statement in the `Startup` class, various services are registered in the DI container behind the scenes. But for the bounds of this blog post, we will only concern ourselves with the following 3:

- [Authentication Service](https://github.com/dotnet/aspnetcore/blob/main/src/Http/Authentication.Core/src/AuthenticationService.cs#L63) orchestrates authentication actions such as `AuthenticateAsync`, `ChallengeAsync`, and `ForbidAsync`. These actions use `HttpContext` and the scheme name to resolve the appropriate [Authentication Handler](https://github.com/dotnet/aspnetcore/blob/main/src/Servers/HttpSys/src/AuthenticationHandler.cs#L9) to authenticate the incoming request.
    Note: The `AuthenticateAsync` method of authentication service is indirectly called by authentication middleware to authenticate the incoming request.
- [Authentication Scheme Provider](https://github.com/dotnet/aspnetcore/blob/main/src/Http/Authentication.Core/src/AuthenticationSchemeProvider.cs#L13) manages registered [Authentication Schemes](https://github.com/dotnet/aspnetcore/blob/main/src/Http/Authentication.Abstractions/src/AuthenticationScheme.cs#L12) (e.g., retrieving schemes by name).
- [Authentication Handler Provider](https://github.com/dotnet/aspnetcore/blob/main/src/Http/Authentication.Core/src/AuthenticationHandlerProvider.cs#L12) resolves the appropriate [Authentication Handler](https://github.com/dotnet/aspnetcore/blob/main/src/Servers/HttpSys/src/AuthenticationHandler.cs#L9) for a scheme (e.g., `JwtBearerHandler` for `"Bearer"`). The [Authentication Handler](https://github.com/dotnet/aspnetcore/blob/main/src/Servers/HttpSys/src/AuthenticationHandler.cs#L9) has the primary responsibility to authenticate the user. This is where the actual logic of authentication actions (e.g., Authenticate, Challenge, Forbid etc.) is written. It is derived either from `IAuthenticationHandler` or `AuthenticationHandler<TOptions>`. Based on the scheme configuration and `HttpContext` of the request,
  - It constructs an object of AuthenticationTicket which contains an object of `ClaimPrincipal` with authenticated user identities.
  - It returns no result or failure if authentication is unsuccessful.
  - It has Challenge and Forbid action for when user attempts to access resources:
    - they are authenticated but not authorized to access — `Forbid`
    - when they are unauthenticated — `Challenge`

## 3. Middleware Workflow — `UseAuthentication`
The services registered in the DI container during the `AddAuthentication` are used by the authentication middleware to perform authentication and establish identity of the incoming request. Let's walk through the authentication middleware and how it authenticates the request.
- Tracks original request path: The middleware initializes the `IAuthenticationFeature` on the `HttpContext` to track the original request path. This is used for redirects (e.g., returning to the original URL after login).
```csharp
    context.Features.Set<IAuthenticationFeature>(new AuthenticationFeature {
        OriginalPath = context.Request.Path,
        OriginalPathBase = context.Request.PathBase
    });
```
- Check for request-handling schemes: The middleware checks if any request-specific handlers (e.g., OAuth callbacks or login/logout endpoints) implement `IAuthenticationRequestHandler`. These handlers can stop processing the request early. For example, a cookie authentication handler might redirect unauthenticated users to a login page. These handlers are tied to specific routes, not all requests.
  ```csharp
  var handlers = context.RequestServices.GetRequiredService<IAuthenticationHandlerProvider>();
  foreach (var scheme in await Schemes.GetRequestHandlerSchemesAsync()) {
    var handler = await handlers.GetHandlerAsync(context, scheme.Name) as IAuthenticationRequestHandler;
    if (handler != null && await handler.HandleRequestAsync()) {
      return; // Stop processing (e.g., redirect to login-page)
    }
  }
  ```
- Authenticates using the default scheme: If no handler short-circuits the request, the middleware uses the default authentication scheme (e.g., "Bearer") to authenticate the request:
  ```csharp
  var defaultAuthenticate = await Schemes.GetDefaultAuthenticateSchemeAsync();
  if (defaultAuthenticate != null) {
    // Use IAuthenticationService to authenticate the request
    var result = await context.AuthenticateAsync(defaultAuthenticate.Name);
    if (result?.Principal != null) {
      context.User = result.Principal; // ← Sets the authenticated user
    }
  }
  ```
  - `context.AuthenticateAsync()` internally uses authentication service (registered during the `AddAuthentication` call), which resolves the handler for the scheme such as,  `JwtBearerHandler` for `"Bearer"` scheme. And invokes the handler's `AuthenticateAsync()` method to establish the identity of the request by extracting and processing details (e.g., JWT token, cookie ) from it.
  - returns [AuthenticationTicket](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.authenticationticket) objects representing the user's identity if authentication is successful.

A small workflow diagram to show the flow of request within the authentication middleware:
```
Request Enter the Authentication Middleware
               |
Sets Authentication Features
               |
Short-Circuit Check
               |
Default Authentication
```

### 3.i. What happens when authentication fails?
The authentication middleware sets `HttpContext.User` only if `AuthenticateResult.Principal` is not null. If authentication fails:
- `HttpContext.User` remains unchanged—typically `null` if no prior identity was set.
- The request proceeds to the next middleware, the authorization, which enforces access policies (e.g., returning a 401 Unauthorized response). 

## 4. Learn More
- Source code of
    - [AddAuthentication—Extension Method](https://github.com/dotnet/aspnetcore/blob/main/src/Security/Authentication/Core/src/AuthenticationServiceCollectionExtensions.cs#L12)
    - [AddAuthentication—Core Extension Method](https://github.com/dotnet/aspnetcore/blob/main/src/Http/Authentication.Core/src/AuthenticationCoreServiceCollectionExtensions.cs#L19)
    - [UseAuthentication—Authentication Middleware](https://github.com/dotnet/aspnetcore/blob/df0c4597422b0e7592118cb9c7e40fa820d2ce0a/src/Security/Authentication/Core/src/AuthenticationMiddleware.cs#L13)
    - [Authentication Http Context Extensions](https://github.com/dotnet/aspnetcore/blob/main/src/Http/Authentication.Abstractions/src/AuthenticationHttpContextExtensions.cs#L31)
    - [Authentication Service](https://github.com/dotnet/aspnetcore/blob/main/src/Http/Authentication.Core/src/AuthenticationService.cs#L63)
    - [Authentication Scheme Provider](https://github.com/dotnet/aspnetcore/blob/main/src/Http/Authentication.Core/src/AuthenticationSchemeProvider.cs#L13)
    - [Authentication Scheme](https://github.com/dotnet/aspnetcore/blob/main/src/Http/Authentication.Abstractions/src/AuthenticationScheme.cs#L12)
    - [Authentication Handler Provider](https://github.com/dotnet/aspnetcore/blob/main/src/Http/Authentication.Core/src/AuthenticationHandlerProvider.cs#L12)
    - [Authentication Handler](https://github.com/dotnet/aspnetcore/blob/main/src/Servers/HttpSys/src/AuthenticationHandler.cs#L9)
    - [Authentication Ticket](https://github.com/dotnet/aspnetcore/blob/main/src/Http/Authentication.Abstractions/src/AuthenticationTicket.cs#L11)
- [Overview of ASP.NET core authentication](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/)