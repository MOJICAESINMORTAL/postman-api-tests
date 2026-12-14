# Pruebas de API con Postman y GitHub Actions

![Pruebas de API](https://github.com/MOJICAESINMORTAL/postman-api-tests/actions/workflows/api-tests.yml/badge.svg)

> Cambia `TU-USUARIO/TU-REPO` por tu usuario y el nombre de tu repositorio para que la insignia muestre tu build.

Suite de pruebas automatizadas para la API [Restful Booker](https://restful-booker.herokuapp.com/apidoc/index.html), hecha con Postman y ejecutada en GitHub Actions en cada cambio y todos los días.

## Qué prueba

| Área | Casos |
|---|---|
| Salud | La API responde y en menos de 3 segundos |
| Autenticación | Token válido; credenciales incorrectas no reciben token |
| Reservas | Crear, leer (con validación de esquema JSON), actualizar con PUT y PATCH, borrar y confirmar que ya no existe |
| Seguridad básica | Actualizar sin token devuelve 403 |
| Búsqueda | Buscar reservas por nombre y encontrar la reserva creada |
| Reglas de negocio | El precio total de una reserva es positivo |
| Datos | Crear reservas desde un archivo CSV en cada build (3 filas) y borrarlas al terminar |

## Cómo correrlo en tu computadora

> En la versión web de Postman el encabezado `Cookie` puede no enviarse. Para las clases usa la app de escritorio o Postman CLI.

1. Instala [Postman CLI](https://learning.postman.com/docs/postman-cli/postman-cli-installation/).
2. Ejecuta:

```bash
postman collection run coleccion/curso-postman-api-testing.postman_collection.json \
  --environment coleccion/restful-booker-publico.postman_environment.json
```

Con datos del CSV:

```bash
postman collection run coleccion/curso-postman-api-testing.postman_collection.json \
  --environment coleccion/restful-booker-publico.postman_environment.json \
  -i "04 Datos desde CSV (opcional)" -d datos/reservas.csv
```

### En Windows con PowerShell

El carácter `\` al final de una línea no funciona en PowerShell. Pega cada comando en una sola línea.

Correr la colección:

```powershell
postman collection run coleccion/curso-postman-api-testing.postman_collection.json --environment coleccion/restful-booker-publico.postman_environment.json --env-var "password=password123"
```

Ver el código de salida (0 si todo pasó). En Mac o Linux es `echo $?`:

```powershell
echo $LASTEXITCODE
```

Con reportes HTML y JUnit:

```powershell
postman collection run coleccion/curso-postman-api-testing.postman_collection.json --environment coleccion/restful-booker-publico.postman_environment.json --env-var "password=password123" --reporters cli,html,junit --reporter-html-export reportes/reporte.html --reporter-junit-export reportes/junit.xml
```

El mismo comando en Mac o Linux:

```bash
postman collection run coleccion/curso-postman-api-testing.postman_collection.json \
  --environment coleccion/restful-booker-publico.postman_environment.json \
  --env-var "password=password123" \
  --reporters cli,html,junit \
  --reporter-html-export reportes/reporte.html \
  --reporter-junit-export reportes/junit.xml
```

Con datos del CSV:

```powershell
postman collection run coleccion/curso-postman-api-testing.postman_collection.json --environment coleccion/restful-booker-publico.postman_environment.json --env-var "password=password123" -i "04 Datos desde CSV (opcional)" -d datos/reservas.csv
```

### Opción sin depender del servidor público

El servidor público de Restful Booker se reinicia seguido y a veces no responde. Puedes levantar tu propia copia con Docker:

```bash
git clone https://github.com/mwinteringham/restful-booker rb
git -C rb checkout 619d03162c050baae7d22fdcf983a22f9da6faed
docker compose -f rb/docker-compose.yml up -d --build
postman collection run coleccion/curso-postman-api-testing.postman_collection.json \
  --environment coleccion/restful-booker-ci.postman_environment.json \
  --env-var "password=password123"
```

## Cómo corre en GitHub Actions

El workflow `.github/workflows/api-tests.yml` levanta Restful Booker en Docker dentro del mismo job, espera a que responda, corre la colección con Postman CLI y guarda un reporte HTML y JUnit como artefacto. Si una prueba falla, el build queda en rojo. La API se clona en una versión fija, así que la corrida diaria prueba siempre lo mismo: sirve para ver el flujo programado, no para vigilar el servidor público. GitHub apaga los horarios si el repositorio pasa 60 días sin actividad.

La contraseña de la API va en el secreto `BOOKER_PASSWORD` del repositorio (Settings > Secrets and variables > Actions).

## Herramientas

Postman · Postman CLI (probado con la versión 1.97.2) · GitHub Actions · Docker · JavaScript (Chai)
