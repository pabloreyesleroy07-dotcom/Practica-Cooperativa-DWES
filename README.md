# Práctica cooperativa UD1 — HTTP y Hello Server

Proyecto de equipo basado en la plantilla oficial de DWES UD1 (`dwes-template-ud1-http-hello-server`).

## 1. Equipo y reparto de slices

- **Equipo:** Pablo y Aarón (2º DAW)

| Integrante | Usuario GitHub | Slice / responsabilidad |
|---|---|---|
| Pablo | `@pabloreyesleroy07-dotcom` | Endpoint `GET /api/info`, ciclo TDD (rojo-verde), setup e integración |
| Aarón | `@aarongnaranjo2007-rgb` | Traza HTTP, comandos de cliente REST, error controlado (`404`) y seguridad HTTP |

## 2. Entorno y versiones

- **Java:** JDK 25 (OpenJDK 25.0.4.1)
- **Spring Boot:** 4.0.5
- **Maven Wrapper:** Apache Maven 3.9.11

## 3. Comandos de verificación y arranque

Comprobar entorno y ejecutar las pruebas:

```bash
java -version
./mvnw --version
./mvnw test
```

En Windows (PowerShell):

```powershell
java -version
.\mvnw.cmd --version
.\mvnw.cmd test
```

Arrancar el servidor en local (`http://localhost:8080`):

```bash
./mvnw spring-boot:run
```

En Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

## 4. Resultado de las pruebas

Ejecución de `./mvnw test` tras integrar todos los cambios:

```text
[INFO] Running edu.iesrafaelalberti.dwes.helloserver.HelloControllerTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

Pruebas incluidas en `HelloControllerTest`:
- `servesGeneratedHtml` (`GET /`)
- `servesJson` (`GET /api/hello`)
- `reportsHealth` (`GET /health`)
- `servesInfo` (`GET /api/info`)

## 5. Evidencias y documentación

- **Endpoint y TDD (paso rojo y paso verde):** [docs/tdd-api-info.md](docs/tdd-api-info.md)
- **Traza HTTP completa y cabeceras:** [docs/traza-http.md](docs/traza-http.md)
- **Comandos reproducibles de cliente HTTP:** [docs/peticiones-http.md](docs/peticiones-http.md)
- **Error `404` controlado y medida de seguridad HTTP:** [docs/seguridad-error.md](docs/seguridad-error.md)

## 6. Alcance y seguridad

- El proyecto expone únicamente los endpoints de demostración (`/`, `/api/hello`, `/health` y `/api/info`). No incluye autenticación, roles, CRUD, OpenAPI ni persistencia.
- No se han versionado contraseñas, tokens, cookies reales ni rutas locales del equipo; en cualquier traza con valores sensibles se utiliza `<REDACTED>`.
