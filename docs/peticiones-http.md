# Peticiones HTTP

## Arrancar el servidor

Abre PowerShell en la carpeta del proyecto, ejecuta este comando y deja esa ventana abierta.

```powershell
.\mvnw.cmd spring-boot:run
```

## Probar las rutas

Ejecuta estos comandos en otra ventana de PowerShell. `curl` marca con `>` lo que envía y con `<` el estado y las cabeceras que recibe.

```powershell
curl.exe --noproxy '*' --max-time 5 -sS -v -H 'Accept: text/html' 'http://localhost:8080/'
curl.exe --noproxy '*' --max-time 5 -sS -v -H 'Accept: application/json' 'http://localhost:8080/api/hello'
curl.exe --noproxy '*' --max-time 5 -sS -v -H 'Accept: application/json' 'http://localhost:8080/health'
curl.exe --noproxy '*' --max-time 5 -sS -v -H 'Accept: application/json' 'http://localhost:8080/api/info'
curl.exe --noproxy '*' --max-time 5 -sS -v -H 'Accept: application/json' 'http://localhost:8080/api/no-existe'
```

Las cuatro primeras peticiones devolvieron `200 OK`. La última devolvió `404 Not Found`.
