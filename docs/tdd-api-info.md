# Evidencia TDD — GET /api/info

## Contrato mínimo

- Ruta: `GET /api/info`
- Respuesta esperada: `200 OK` con `Content-Type: application/json`
- Cuerpo JSON:

```json
{
  "application": "hello-server",
  "purpose": "observe-server-execution"
}
```

## 1. Paso rojo (test antes de implementar)

Se añade `servesInfo()` en `HelloControllerTest` y se ejecuta `./mvnw test` sin haber creado la ruta en `HelloController`. El proyecto compila correctamente y la prueba falla con `404` al no existir `/api/info`:

```text
MockHttpServletRequest:
      HTTP Method = GET
      Request URI = /api/info

MockHttpServletResponse:
           Status = 404
    Error message = No static resource api/info.

[ERROR] Failures:
[ERROR]   HelloControllerTest.servesInfo:45 Status expected:<200> but was:<404>
[ERROR] Tests run: 4, Failures: 1, Errors: 0, Skipped: 0
[INFO] BUILD FAILURE
```

## 2. Paso verde (implementación mínima)

Se añade el método `info()` con `@GetMapping("/api/info")` en `HelloController` y se vuelve a ejecutar `./mvnw test`:

```text
[INFO] Running edu.iesrafaelalberti.dwes.helloserver.HelloControllerTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```
