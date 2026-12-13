# Traza HTTP

## Rutas probadas

| Petición | Estado | Tipo de contenido | Cuerpo observado |
| --- | --- | --- | --- |
| `GET /` | `200 OK` | `text/html;charset=UTF-8` | Página con el encabezado «Hola desde el servidor». |
| `GET /api/hello` | `200 OK` | `application/json` | `{"message":"Hola desde el servidor"}` |
| `GET /health` | `200 OK` | `application/json` | `{"status":"UP"}` |
| `GET /api/info` | `200 OK` | `application/json` | `{"application":"hello-server","purpose":"observe-server-execution"}` |

## Petición y respuesta de `/api/info`

Salida de `curl.exe -v` para `/api/info`, con la petición y la respuesta completas.

```text
> GET /api/info HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.23.0
> Accept: application/json
>
< HTTP/1.1 200
< Content-Type: application/json
< Content-Length: 67
< Date: Sun, 13 Dec 2026 17:53:40 GMT
<
{"application":"hello-server","purpose":"observe-server-execution"}
```

## Cliente y servidor

En esta prueba, `curl` es el cliente. Envía un `GET` para pedir los datos de `/api/info`.
El servidor recibe la petición, ejecuta el controlador y devuelve un `200 OK` con los campos `application` y `purpose` en JSON.

## Cabeceras

`Host` indica a qué servidor y puerto va la petición. Con `Accept` el cliente pide JSON. En la respuesta, `Content-Type` confirma que el cuerpo es JSON.
`Content-Length` indica que el cuerpo ocupa 67 bytes y `Date` muestra cuándo respondió el servidor en GMT.

## Datos sensibles

Si una traza contiene una cookie, una cabecera `Authorization` o un token, su valor se cambia por `<REDACTED>` antes de compartirla.
