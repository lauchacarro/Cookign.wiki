# ¿Como funciona?

Cookign crea un token encriptado con ayuda de la [API de protección de datos](https://docs.microsoft.com/en-us/aspnet/core/security/data-protection/introduction) de .NET .
> 
## El Token
El token contiene  la información de los privilegios o claims, datos a validar como el proveedor de identidad que emitió (issuer), la audiencia, la IP publica del cliente y la llave secreta que se utilizara para la encriptación.
> Al estar todo encriptado, no puede ser leído por el cliente.

> Próximamente también se validara la IP privada del cliente.

## Alojamiento del Token
Para poder evitar la manipulación del token y ataques de XSS y CSRF el token se guarda en una cookie con ciertas configuraciones que la hacen muchisima más segura. 
* Hacer una cookie _HttpOnly_ permitira que no se pueda acceder a su contenido del lado del cliente.
* Hacer una cookie _Secure_ hara que el navegador solo la cree en sitios seguros HTTPS.
* Hacer una cookie donde _SameSite_ sea _Strict_ permitira que la cookie se use solamente en el sitio donde se creó.

Así que Cookign guarda el token 100% encriptado en una cookie HttpOnly, Secure y SameSite en Strict. De esta manera tener la información lo más segura posible.
> Esta es la configuración por defecto ya que se puede ir cambiando dependiendo la necesidad del desarrollador.