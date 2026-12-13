# Kaiju Backend
Backend de la app Kaiju con fines académicos.

API REST de inventario en Spring Boot para PostgreSQL/Amazon Aurora RDS.

No contiene código ni dependencias del frontend Android. Las tablas se crean en el esquema
aislado `kaiju_app`, por lo que no interfieren con otras bases de datos que compartan la
misma instancia.

## Configuración

Elastic IP configurada: `32.193.234.229`

URL pública del backend:

```text
http://32.193.234.229:8080
```

En Android usa esa URL mientras se pruebe HTTP:

```text
BASE_URL="http://32.193.234.229:8080/"
```

Configura un `.env` local con las credenciales de Aurora. Este archivo está incluido
en `.gitignore` y no debe subirse al repositorio. Mantén permisos restrictivos:

```bash
cp .env.example .env
chmod 600 .env
```

La app Android usa HTTP para pruebas; para producción, sirve la API sobre HTTPS.
El puerto TCP 8080 debe estar permitido en el grupo de seguridad de EC2. El grupo
de seguridad de RDS debe permitir TCP 5432 desde el grupo de seguridad de EC2 (no
desde su IP pública).

Ejecutar:

```bash
./run.sh
```

Para instalar el backend como servicio persistente en esta EC2:

```bash
mvn package
sudo install -m 644 deploy/kaiju-backend.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now kaiju-backend
```

También puedes ejecutar con Docker:

```bash
docker compose up --build
```

## Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/productos` | Lista ordenada por nombre |
| GET | `/api/productos/{id}` | Obtiene un producto |
| POST | `/api/productos` | Crea producto y registra entrada |
| PUT | `/api/productos/{id}` | Actualiza producto |
| DELETE | `/api/productos/{id}` | Elimina producto y sus movimientos |
| POST | `/api/productos/{id}/ventas` | Descuenta stock de forma transaccional y registra venta |
| GET | `/api/productos/{id}/movimientos` | Lista movimientos del producto |
| GET | `/api/sucursales` | Lista sucursales registradas |
| GET | `/api/productos?sucursal=Central` | Filtra productos por sucursal |
| GET | `/api/sucursales/{sucursal}/stock-bajo` | Revisa stock bajo por sucursal |
| GET | `/api/sincronizacion` | Estado de sincronización de sucursales |
| GET | `/api/sincronizacion/{sucursal}` | Estado de una sucursal |
| POST | `/api/sincronizacion/{sucursal}/revisar` | Registra revisión manual o automática |
| POST | `/api/sincronizacion/lote` | Recibe las operaciones pendientes guardadas en Room |

Ejemplo de creación por sucursal:

```bash
curl -X POST http://localhost:8080/api/productos \
  -H 'Content-Type: application/json' \
  -d '{"nombre":"Godzilla","categoria":"Figura","precio":19990,"cantidadDisponible":10,"stockMinimo":5,"sucursal":"Central","imagenUri":null}'
```

Consultar sucursales y stock:

```bash
curl http://localhost:8080/api/sucursales
curl 'http://localhost:8080/api/productos?sucursal=Central'
curl http://localhost:8080/api/sucursales/Central/stock-bajo
curl http://localhost:8080/api/sincronizacion
```

Estados de sincronización:

- `DISPONIBLE`: la sucursal tiene una actualización registrada dentro de los últimos 31 días.
- `NO_DISPONIBLE`: han pasado 31 días desde la última actualización registrada.

La aplicación Android puede almacenar sus cambios locales en Room y enviarlos una vez al día
a las 16:30 mediante el endpoint de lote. El backend aplicará todas las operaciones dentro
de una transacción y actualizará la fecha de última sincronización.

## Swagger

- Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- Especificación OpenAPI JSON: `http://localhost:8080/api-docs`

Ejemplo de creación:

```bash
curl -X POST http://localhost:8080/api/productos \
  -H 'Content-Type: application/json' \
  -d '{"nombre":"Godzilla","categoria":"Figura","precio":19990,"cantidadDisponible":10,"stockMinimo":5,"imagenUri":null}'
```

Ejemplo de venta:

```bash
curl -X POST http://localhost:8080/api/productos/{id}/ventas \
  -H 'Content-Type: application/json' \
  -d '{"cantidad":2}'
```

Importa [la colección Postman](postman/KaijuBackend.postman_collection.json) para probar
todos los endpoints. El request `Crear producto` guarda automáticamente el ID generado
en la variable `productoId`.
