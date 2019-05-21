# Instalación

Se puede instalar la librería desde el Package Manager 

`PM> Install-Package Mercado-Pago-Net-Core -Version 1.0.10`

# Implementación

## Startup.cs
Importar la referencia de la libreria
```csharp
using Cookign.Extension;
```
En el metodo _ConfigureServices_ agregar el metodo de extensión _Cookie()_
```csharp
public void ConfigureServices(IServiceCollection services)
        {

            services.AddCookign();

            services.AddMvc();
        }
```

En el metodo Configure agregar el metodo de extensión _UseAuthentication()_
```csharp
public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {

            app.UseAuthentication();
            app.UseMvc(routes =>
            {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }
```

> Las configuraciones de autenticación se deben agregar antes de las configuraciones de MVC

## Appsettings.json
En el archivo de configuración se necesitara tener la seccion _Cookign_ similar a la que se muestra.
``` json
"Cookign": {
    "Issuer": "http://localhost:50656",
    "Audience": "CookieAuthDemo",
    "SecretKey": "6s4*y7sge6h"
  }
```

## AccountController.cs
```csharp

public async Task<IActionResult> Login()
        {
            List<Claim> claims = new List<Claim>
            {
                new Claim(ClaimTypes.Name, "UserName")
            };

            ClaimsIdentity identity = new ClaimsIdentity(claims);
            ClaimsPrincipal principal = new ClaimsPrincipal(identity);

            await HttpContext.SignInAsync(principal);
            return Ok();
        }

public async Task<IActionResult> LogOut()
        {
            await HttpContext.SignOutAsync();
            return Ok();
        }
```

Ahora se puede utilizar el atributo [Authorize](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authorization.authorizeattribute) 

```csharp
        [Authorize]
        public IActionResult About()
        {
            ViewData["Message"] = "Your application description page.";

            return View();
        }
```
