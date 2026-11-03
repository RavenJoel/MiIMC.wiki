# Guías

## 1. Requisitos
- JDK 17 o superior, Apache NetBeans, Eclipse GlassFish 8 y MySQL 8 o superior.

## 2. Instalación
1. Clonar el repositorio: `git clone https://github.com/RavenJoel/MiIMC.git`
2. Crear la base de datos y el usuario de la aplicación:
   ```
   mysql -u root < sql/miimc.sql
   ```
3. Revisar los datos de conexión en `src/main/resources/db.properties`.
4. (Opcional) Probar la conexión: en NetBeans, clic derecho en `ConexionBD.java` → *Run File*.

## 3. Ejecución
1. Abrir el proyecto en NetBeans (*File → Open Project*).
2. Clic derecho en el proyecto → *Clean and Build* y después *Run* con GlassFish Server.
3. Entrar a `http://localhost:8080/MiIMC/`.

## 4. Uso
1. **Registrarse** con nombre completo, usuario, contraseña (mínimo 8 caracteres), edad, sexo y estatura en metros.
2. **Iniciar sesión** con el usuario y la contraseña.
3. **Calcular**: escribir la masa corporal en kg y presionar *Calcular IMC*.
4. **Mi historial**: ver el IMC actual, la gráfica y la tabla de mediciones.
5. **Cerrar sesión** desde el menú.

## 5. Consumir la API
Con la sesión iniciada en el navegador:
- JSON: `http://localhost:8080/MiIMC/api/historial?formato=json`
- XML: `http://localhost:8080/MiIMC/api/historial?formato=xml`
- Una medición: `http://localhost:8080/MiIMC/api/historial/1`

## 6. Problemas comunes
| Síntoma | Solución |
|---|---|
| «No fue posible conectar con la base de datos» | Iniciar MySQL (`brew services start mysql`) y revisar `db.properties` |
| Error 401 en la API | Iniciar sesión primero |
| El despliegue falla con «CDI is not available» | Verificar que exista `WEB-INF/beans.xml` |
