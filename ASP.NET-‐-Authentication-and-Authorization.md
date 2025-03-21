## Authentication Middleware
### Overview
Authentication is the process of determining a user's identity. <br>
**Authentication** middleware is placed after **Routing** and before **Authorization** and **Endpoint** middleware. _The main job of this middleware is to set the_ `HttpContext.User` _property based on the authentication scheme in use_.

### Adding Authentication
Here is how one can add authentication:
```csharp
public class Program
{
    public static void Main(String[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        // -------------------------- Add services to the container  --------------------------

        builder.Services
            .AddAuthentication(options =>
            {
	        options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
            })
            .AddJwtBearer(options =>
            {
                options.TokenValidationParameters = new TokenValidationParameters
                {
		    ValidateIssuer = true,
		    ValidateAudience = true,
		    ValidateLifetime = true,
		    ValidateIssuerSigningKey = true,
		    ValidIssuer = "https://localhost",
		    ValidAudience = "https://localhost"
                };
            });

        // add other services

        var app = builder.Build();
        // -------------------------- Configure the HTTP request pipeline  --------------------------

        if (app.Environment.IsDevelopment())
        {
            // add middlewares that will only be used in DEV environment
        }
        else
        {
            // add middlewares that will be used in NON-DEV environments
        }

        app.UseAuthentication();

        // add other middlewares
    }
}
```



### How authentication middleware processes an incoming request?
As the middleware is invoked for an incoming request

As the incoming request steps in the middleware, it invokes the `IAuthenticationService`
To authenticate an incoming request authentication middleware processes it and checks if 

### Custom authentication scheme

