# Proyecto

## Requerimientos
| Requerimiento | Implementación |
|---|---|
| Registro único (nombre completo, edad, sexo, estatura, usuario y contraseña) | `RegistroServlet`, `UsuarioDAO`; `nombre_usuario` es `UNIQUE`; contraseña cifrada con PBKDF2 (`SeguridadUtil`) |
| Estatura entre 1 y 2.5 m, edad desde 15 años | `Validador` y restricciones `CHECK` en MySQL |
| Iniciar sesión para poder calcular | `LoginServlet` y `FiltroSesion` (protege `/calcular`, `/historial` y `/api/*`) |
| Masa corporal mayor a 0 | `Validador.pesoValido()` y `CHECK (peso > 0)` |
| Tabla con el IMC actual y el histórico | `historial.jsp` + `historial.js` |
| Histórico consumido por un servicio REST | `HistorialResource` (`GET /api/historial`) |

## Arquitectura MVC
| Capa | Clases |
|---|---|
| **Modelo** | `Usuario`, `Medicion`, `CalculadoraIMC`, `Validador`, `SeguridadUtil`, `ConexionBD`, `UsuarioDAO`, `MedicionDAO`, `AccesoDatosException` |
| **Vista** | `login.jsp`, `registro.jsp`, `calcular.jsp`, `historial.jsp` (+ `historial.js`), `error.jsp` |
| **Controlador** | `RegistroServlet`, `LoginServlet`, `LogoutServlet`, `CalculoIMCServlet`, `HistorialServlet`, `FiltroSesion`, `HistorialResource`, `ApplicationConfig`, `Representacion`, `ManejadorErrores`, `ApiException` |

Los controladores (servlets y recurso REST) usan los servicios del modelo (`CalculadoraIMC`, `Validador`, `SeguridadUtil`)
y los repositorios de datos (`UsuarioDAO`, `MedicionDAO`), que son las únicas clases con SQL.

## Base de datos
- `usuario` (id, nombre completo, nombre de usuario único, hash de contraseña, edad ≥ 15, sexo F/M, estatura 1.00–2.50, fecha de registro)
- `medicion` (id, usuario, peso > 0, estatura, IMC, clasificación, fecha) – FK a `usuario` con `ON DELETE CASCADE`
- `clasificacion_imc` – catálogo con los rangos de la OMS
- Índice `(id_usuario, fecha_medicion)` para la consulta del historial. Script: `sql/miimc.sql`.

## Servicio REST
| Método | Ruta | Respuesta |
|---|---|---|
| GET | `/MiIMC/api/historial` | IMC actual, mediciones y enlaces (`self`, `calcular`, `logout`) |
| GET | `/MiIMC/api/historial/{id}` | Una medición con enlaces `self` e `historial` |

Representación JSON o XML según el encabezado `Accept` o el parámetro `?formato=json|xml`.
Errores en el mismo formato: **401** sin sesión, **404** recurso inexistente, **503** base de datos no disponible, **500** error inesperado.

## Ramas
| Rama | Contenido |
|---|---|
| `master` | Código final y tag `v1.0.0` |
| `develop` | Integración de todos los commits |
| `feature/estructura-maven` | `pom.xml` y configuración web |
| `feature/base-datos` | Script SQL y conexión JDBC |
| `feature/usuario` | Registro, inicio y cierre de sesión |
| `feature/medicion` | Cálculo del IMC y mediciones |
| `feature/historial-rest` | Servicio REST, manejo de errores y vista del historial |
