# Error 404 y seguridad HTTP

## Petición a una ruta inexistente

Traza de `GET /api/no-existe` con `Accept: application/json`.

```text
> GET /api/no-existe HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.23.0
> Accept: application/json
>
< HTTP/1.1 404
< Content-Type: application/json
< Transfer-Encoding: chunked
< Date: Sun, 13 Dec 2026 17:53:40 GMT
<
{"timestamp":"2026-12-13T17:53:40.129Z","status":404,"error":"Not Found","path":"/api/no-existe"}
```

## Respuesta de Spring Boot

Como `/api/no-existe` no está definida, Spring Boot devuelve un `404 Not Found`. En el JSON aparecen la hora del error, el código `404`, el texto `Not Found` y la ruta que se pidió.
`Transfer-Encoding: chunked` indica que el servidor envía el cuerpo en fragmentos. `curl` los reúne y muestra el JSON completo.

## Medida de seguridad

En producción dejaría las trazas de pila en registros de acceso restringido. Así se pueden revisar los fallos sin mostrar al cliente nombres de clases o detalles internos.
Si comparto una traza HTTP, sustituyo los valores de `Authorization`, `Cookie`, `Set-Cookie` y los tokens por `<REDACTED>`.

## Alcance del starter

El starter solo sirve para probar peticiones y respuestas HTTP. No tiene autenticación, roles, operaciones CRUD ni persistencia.
