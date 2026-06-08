# MiniMarket Plus - Backend con Spring Security y JWT

Actividad Semana 3 - Desarrollo Backend II (PBY2202)

## Objetivo
Integrar seguridad en el backend de MiniMarket Plus usando Spring Security, JWT, BCrypt y autorización basada en roles.

## Roles implementados

| Rol | Usuario de prueba | Contraseña | Permisos principales |
|---|---|---|---|
| ROLE_CLIENTE | cliente | Cliente123* | Consultar productos/categorías, usar carrito y crear ventas |
| ROLE_EMPLEADO | empleado | Empleado123* | Gestionar productos, categorías, inventario, ventas y detalle de ventas |
| ROLE_ADMIN | admin | Admin123* | Acceso completo, gestión de usuarios y eliminaciones críticas |

## Endpoints públicos

- `GET /public/hola`
- `POST /api/auth/login`
- `/h2-console/**` para pruebas locales

## Login JWT

```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"Admin123*"}'
```

La respuesta entrega un token:

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "type": "Bearer",
  "username": "admin",
  "roles": ["ROLE_ADMIN"]
}
```

## Uso del token

```bash
curl http://localhost:8080/api/usuarios \
  -H "Authorization: Bearer PEGAR_TOKEN_AQUI"
```

## Pruebas de seguridad sugeridas

| Prueba | Comando o acción | Resultado esperado |
|---|---|---|
| Acceso sin token | `GET /api/usuarios` | 401 Unauthorized |
| Cliente intentando usuarios | token cliente en `GET /api/usuarios` | 403 Forbidden |
| Admin consultando usuarios | token admin en `GET /api/usuarios` | 200 OK |
| Token alterado | cambiar un carácter del token | 401/403 y log de token inválido |
| SQL Injection | login con `admin' OR '1'='1` | 401 Unauthorized |
| XSS básico | enviar `<script>alert(1)</script>` en un campo | Se almacena como texto; no se ejecuta en backend REST |
| CSRF | POST sin JWT desde otro origen | Rechazo por falta de Bearer Token |

## Archivos agregados/modificados

- `pom.xml`: dependencias `jjwt-api`, `jjwt-impl`, `jjwt-jackson`.
- `SecurityConfig.java`: seguridad stateless, reglas por rol, filtro JWT y auditoría básica.
- `JwtUtil.java`: generación, firma, expiración y validación del token.
- `JwtAuthenticationFilter.java`: validación del token antes de procesar endpoints.
- `SecurityAuditFilter.java`: monitoreo básico de accesos rechazados.
- `AuthController.java`: login API `/api/auth/login`.
- `LoginRequest.java` y `JwtResponse.java`: DTOs de autenticación.
- `DataInitializer.java`: roles y usuarios iniciales con BCrypt.
- Controladores REST: reglas `@PreAuthorize` por rol.
- `Usuario.java` y `Rol.java`: protección de password y prevención de recursión JSON.

## Cómo ejecutar

```bash
./mvnw spring-boot:run
```

Si Maven Wrapper necesita descargar Maven, ejecutar en un equipo con internet o usar Maven instalado:

```bash
mvn spring-boot:run
```

## Nota de producción

La clave JWT está en `application.properties` para facilitar la evaluación local. En producción debe guardarse en variable de entorno, secret manager o configuración externa segura.
