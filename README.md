# Auth Service

Microservicio Spring Boot que autentica un usuario contra MySQL y emite un JWT de acceso. Esta guía permite ejecutar el servicio y probar el login en un entorno local; Kubernetes es opcional.

## 1. Descripción y propósito

Auth Service autentica usuarios persistidos en MySQL y emite un JWT para el cliente. Está pensado como un servicio de autenticación independiente; la validación del token en solicitudes posteriores aún no está implementada.

## 2. Características principales

- `POST /api/auth/login` autentica username y password.
- Emite JWT firmado con HS256 y devuelve `accessToken`, `tokenType`, username y authorities.
- Persiste usuarios, roles y permisos en MySQL.
- Crea datos de demostración al iniciar si las tablas correspondientes están vacías.
- Expone health checks de Spring Boot Actuator y documentación Springdoc/OpenAPI.

El JWT se emite, pero actualmente no hay un filtro que lo valide en solicitudes posteriores. Ver [Limitaciones conocidas](#15-limitaciones-conocidas).

## 3. Requisitos para ejecutar localmente

Obligatorios:

- JDK 17.
- Maven 3.9 o posterior.
- MySQL 8 accesible.

Opcional:

- Docker, si se quiere ejecutar MySQL en un contenedor o empaquetar el servicio.
- OpenSSL, para generar una clave JWT desde Bash (en PowerShell se usa la biblioteca criptográfica de .NET).
- `curl` para probar el endpoint desde la terminal.
- Postman para probarlo desde una interfaz gráfica.
- Kubernetes/K3s y `kubectl` únicamente para el despliegue orquestado.

El proyecto no incluye Maven Wrapper ni Docker Compose.

## 4. Clonar el repositorio

```bash
git clone https://bitbucket.org/luegmy/spring-security.git
cd spring-security
```

Los comandos de entorno local siguientes están en PowerShell y se pueden ejecutar también en Windows Terminal. Las peticiones de ejemplo incluyen `curl` para Bash y una variante de `curl.exe` compatible con PowerShell.

## 5. Preparar MySQL

### Opción recomendada: MySQL en Docker

Este comando crea MySQL 8.4, la base `auth_db` y el usuario de aplicación `auth_app`. Los valores son credenciales locales de ejemplo; cámbialos si necesitas otros.

PowerShell:

```powershell
docker run --name auth-mysql -e MYSQL_ROOT_PASSWORD=change-this-root-password -e MYSQL_DATABASE=auth_db -e MYSQL_USER=auth_app -e MYSQL_PASSWORD=change-this-app-password -p 3306:3306 -d mysql:8.4
```

Bash:

```bash
docker run --name auth-mysql \
  -e MYSQL_ROOT_PASSWORD=change-this-root-password \
  -e MYSQL_DATABASE=auth_db \
  -e MYSQL_USER=auth_app \
  -e MYSQL_PASSWORD=change-this-app-password \
  -p 3306:3306 \
  -d mysql:8.4
```

Espera a que MySQL responda antes de iniciar la aplicación.

PowerShell:

```powershell
do {
  Start-Sleep -Seconds 2
  docker exec auth-mysql mysqladmin ping -h 127.0.0.1 -uroot -pchange-this-root-password --silent
} until ($LASTEXITCODE -eq 0)
```

Bash:

```bash
until docker exec auth-mysql mysqladmin ping -h 127.0.0.1 -uroot -pchange-this-root-password --silent; do sleep 2; done
```

Si ya tienes MySQL instalado, crea una base llamada `auth_db` y un usuario con permisos sobre ella; usa las mismas credenciales en las variables que siguen.

## 6. Configurar variables de entorno

El perfil `docker` es el nombre de un perfil Spring de configuración y también puede usarse al ejecutar la aplicación directamente con Maven. Configura datasource, `ddl-auto=update` y una expiración predeterminada de 24 horas. Su URL predeterminada es `127.0.0.1:3306/auth_db`.

En PowerShell, genera una clave Base64 aleatoria de 32 bytes y establece las variables para la sesión actual:

```powershell
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$bytes = New-Object byte[] 32
$rng.GetBytes($bytes)
$env:JWT_SECRET = [Convert]::ToBase64String($bytes)
$rng.Dispose()

$env:SPRING_PROFILES_ACTIVE = "docker"
$env:BD_USERNAME = "auth_app"
$env:BD_PASSWORD = "change-this-app-password"
$env:JWT_EXPIRATION = "86400000"
```

La clave resultante es aleatoria, codificada en Base64 y tiene 256 bits antes de codificarla, el mínimo de HS256. No la publiques ni la guardes en el repositorio.

En Bash, si tienes OpenSSL instalado, puedes generar la clave y exportar las mismas variables:

```bash
export JWT_SECRET="$(openssl rand -base64 32)"
export SPRING_PROFILES_ACTIVE=docker
export BD_USERNAME=auth_app
export BD_PASSWORD=change-this-app-password
export JWT_EXPIRATION=86400000
```

Las variables deben estar configuradas en la misma terminal desde la que se inicia la aplicación. `JWT_EXPIRATION` se expresa en milisegundos.

## 7. Ejecutar la aplicación

Con MySQL disponible y las variables configuradas:

```powershell
mvn spring-boot:run
```

Spring inicia localmente en `http://localhost:8080`. En este escenario, el perfil `docker` crea/actualiza las tablas al arrancar y `Runner` inserta los datos de demostración. No necesitas construir una imagen Docker para ejecutar la aplicación localmente. Si MySQL escucha en otro host o puerto, establece `SPRING_DATASOURCE_URL` antes de arrancar.

Para detenerla, usa `Ctrl+C`.

## 8. Verificar que el servicio está disponible

En otra terminal:

```powershell
curl.exe -i http://localhost:8080/actuator/health
```

La respuesta esperada es `200 OK` con un cuerpo similar a:

```json
{"status":"UP","groups":["liveness","readiness"]}
```

Los probes también están disponibles en `/actuator/health/liveness` y `/actuator/health/readiness`.

## 9. Probar el login mediante curl

Endpoint completo: `http://localhost:8080/api/auth/login`

Header: `Content-Type: application/json`

El usuario `user` se crea automáticamente con la contraseña `user123`, si la tabla de usuarios está vacía.

### Bash, Linux o macOS

```bash
curl -i -X POST 'http://localhost:8080/api/auth/login' \
  -H 'Content-Type: application/json' \
  --data-raw '{"username":"user","password":"user123"}'
```

### PowerShell

Para evitar problemas de comillas al invocar ejecutables nativos desde Windows PowerShell, escribe el JSON en un archivo y pásalo a `curl.exe`:

```powershell
[System.IO.File]::WriteAllText(
  "login.json",
  '{"username":"user","password":"user123"}',
  [System.Text.Encoding]::ASCII
)

curl.exe -i -X POST "http://localhost:8080/api/auth/login" `
  -H "Content-Type: application/json" `
  --data-binary "@login.json"
```

## 10. Respuestas esperadas

### Login exitoso

El código de respuesta es `200 OK`. La respuesta contiene:

```json
{
  "accessToken": "<JWT emitido>",
  "tokenType": "Bearer",
  "username": "user",
  "authorities": [
    "ROLE_USER",
    "read",
    "create",
    "update"
  ]
}
```

El valor de `accessToken` es el token. La lista `authorities` puede tener un orden distinto.

### Credenciales incorrectas

Envía el mismo JSON con una contraseña errónea. La respuesta verificada es `401 Unauthorized`:

```json
{
  "error": "Autenticación fallida",
  "message": "Usuario o contraseña incorrectos"
}
```

Por ejemplo, en el archivo `login.json` de PowerShell cambia la contraseña a `incorrecta` y vuelve a ejecutar el comando `curl.exe`.

## 11. Ejecutar pruebas automatizadas

La prueba actual es `contextLoads`; inicia el contexto completo y necesita MySQL y las variables. Con MySQL de la sección anterior, configura el perfil y genera una clave en PowerShell:

```powershell
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$bytes = New-Object byte[] 32
$rng.GetBytes($bytes)
$env:JWT_SECRET = [Convert]::ToBase64String($bytes)
$rng.Dispose()

$env:SPRING_PROFILES_ACTIVE = "docker"
$env:BD_USERNAME = "auth_app"
$env:BD_PASSWORD = "change-this-app-password"
$env:JWT_EXPIRATION = "86400000"

mvn test
```

Sin datasource válido y clave JWT, `mvn test` falla al cargar el contexto. La prueba no verifica el endpoint de login ni el contenido JWT.

## 12. Ejecución mediante Docker

Esta modalidad ejecuta tanto MySQL como Auth Service en contenedores conectados a una red Docker.

```bash
docker network create auth-net

docker run --name auth-mysql-docker --network auth-net \
  -e MYSQL_ROOT_PASSWORD=change-this-root-password \
  -e MYSQL_DATABASE=auth_db \
  -e MYSQL_USER=auth_app \
  -e MYSQL_PASSWORD=change-this-app-password \
  -d mysql:8.4
```

Espera hasta que el contenedor MySQL acepte conexiones:

```bash
until docker exec auth-mysql-docker mysqladmin ping -h 127.0.0.1 -uroot -pchange-this-root-password --silent; do sleep 2; done
```

Genera una clave y expórtala en la misma terminal antes de iniciar el servicio:

```bash
export JWT_SECRET="$(openssl rand -base64 32)"
```

Luego construye el JAR y la imagen:

```bash
mvn -DskipTests package
docker build -t auth-service:1.0.0 .
```

Inicia la aplicación; `SPRING_DATASOURCE_URL` reemplaza la URL local predeterminada del perfil:

```bash
docker run --name auth-service --network auth-net -p 9000:9000 \
  -e SERVER_PORT=9000 \
  -e SPRING_PROFILES_ACTIVE=docker \
  -e SPRING_DATASOURCE_URL='jdbc:mysql://auth-mysql-docker:3306/auth_db?createDatabaseIfNotExist=true' \
  -e BD_USERNAME=auth_app \
  -e BD_PASSWORD=change-this-app-password \
  -e "JWT_SECRET=${JWT_SECRET}" \
  -e JWT_EXPIRATION=86400000 \
  auth-service:1.0.0
```

El contenedor recibe `JWT_SECRET` de la variable exportada antes de ejecutar el comando. El endpoint queda en `http://localhost:9000/api/auth/login` y health en `http://localhost:9000/actuator/health`. El Dockerfile requiere previamente `target/auth-service.jar` y expone el puerto `9000`.

## 13. Despliegue en Kubernetes/K3s

Kubernetes/K3s no es necesario para ejecutar ni probar el servicio localmente. El manifiesto `k3s/auth-service.yaml` está adaptado al entorno existente y no es una plantilla universal: apunta a una dirección MySQL fija, espera el namespace `gage`, el Secret `auth-service-secret` y una imagen disponible localmente con política `Never`. Además, el perfil por defecto exige que el esquema ya exista.

Antes del despliegue, prepara una base MySQL accesible desde el cluster y con un esquema compatible con las entidades; el repositorio no incluye migraciones para crear ese esquema. Ajusta la URL datasource del ConfigMap del manifiesto al entorno de destino y asegúrate de tener disponible la imagen que referencia el Deployment.

Genera una clave Base64 en Bash y prepara el namespace y el Secret. Ejecuta las órdenes de creación solo si todavía no existen; reemplaza el usuario y la contraseña de ejemplo por los que correspondan a tu base:

```bash
export JWT_SECRET="$(openssl rand -base64 32)"
kubectl create namespace gage
kubectl -n gage create secret generic auth-service-secret \
  --from-literal=BD_USERNAME='usuario-mysql' \
  --from-literal=BD_PASSWORD='contraseña-mysql' \
  --from-literal="JWT_SECRET=${JWT_SECRET}"
```

Construye e importa la imagen en el containerd de K3s:

```bash
mvn -DskipTests package
docker build -t auth-service:1.0.0 .
docker save -o auth-service.tar auth-service:1.0.0
sudo k3s ctr images import auth-service.tar
```

Aplica el manifiesto y revisa el rollout:

```bash
kubectl apply -f k3s/auth-service.yaml
kubectl rollout status deployment/auth-service -n gage
```

El Service interno expone el puerto `80` y reenvía al contenedor en `9000`; el Ingress existente es de Traefik y publica el prefijo `/api/auth`. La CI incluida usa runner self-hosted y ramas `study/**`; consulta `.github/workflows/cicd.yaml` antes de usarla fuera de ese entorno.

## 14. Arquitectura y documentación adicional

- Swagger UI local: `http://localhost:8080/swagger-ui.html`.
- OpenAPI generado en runtime: `http://localhost:8080/v3/api-docs`.
- Exportación existente del contrato: [`api/openapi.json`](api/openapi.json).
- Detalles del login, JWT, modelo de datos y despliegue: [`docs/specs/`](docs/specs/).
- Convenciones de ingeniería: [`AGENTS.md`](AGENTS.md).
- Estado y roadmap: [`docs/plan.md`](docs/plan.md).
- Decisiones de arquitectura: [`docs/adr/`](docs/adr/).

OpenAPI/Springdoc es la fuente de verdad HTTP. Este README no reemplaza el contrato.

## 15. Limitaciones conocidas

- Se emiten JWT, pero no existe filtro que valide Bearer tokens en solicitudes posteriores.
- No hay endpoints de registro de usuarios o administración de roles.
- El usuario demo `gage` (`gage123`) está deshabilitado; usa `user` (`user123`) o `guest` (`guest123`) para probar login.
- `Runner` inicializa permisos, roles y usuarios cuando sus respectivas tablas están vacías. Si la base contiene usuarios, no los restablece.
- El perfil por defecto usa `ddl-auto=validate` y necesita un esquema preexistente. El perfil `docker` usa `ddl-auto=update`.
- El advice de autenticación devuelve `401` para todos los `CustomAuthException`, incluyendo casos a los que el servicio asigna otros estados.
- Solo existe una prueba de carga de contexto; no cubre el comportamiento de autenticación.
- El perfil `docker` habilita logging DEBUG de Spring Security, Hibernate SQL y la aplicación; no debe trasladarse sin revisión a producción.
- Las credenciales de demostración son públicas y no son seguras para entornos productivos.
- El manifiesto K3s incluye datasource específico del entorno, no define TLS y depende de imagen local, Secret y esquema preexistente.
