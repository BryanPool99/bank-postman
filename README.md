# Bank Postman Collections

Colecciones y environments de prueba para cada fase del proyecto bancario.

| Fase | Coleccion | Environment |
|---|---|---|
| Fase 1 | `Bank-Fase1.postman_collection.json` | `Bank-Fase1.postman_environment.json` |
| Fase 2 | `Bank-Fase2.postman_collection.json` | `Bank-Fase2.postman_environment.json` |
| Fase 3 | `Bank-Fase3.postman_collection.json` | `Bank-Fase3.postman_environment.json` |

Las colecciones de Fase 1 y Fase 2 se conservan como respaldo. La coleccion de Fase 3 se ejecuta contra el API Gateway en `http://localhost:8080`.

## Fase 3

### Requisitos

1. Infraestructura levantada (`bank-infra`: MongoDB, Kafka, Redis, Kafka UI) y Eureka, Config Server y API Gateway en ejecucion.
2. `auth-service`, `debit-card-service` y `yanki-service` registrados en Eureka.
3. `account-service` en ejecucion para procesar los eventos de compra de tarjeta y de fondos Yanki.
4. Una cuenta existente con saldo (por defecto la coleccion usa `account-1`) para que las compras y cargas sean aprobadas.

### Orden de ejecucion

| # | Peticion | Verifica |
|---|---|---|
| 01 | Login admin | `POST /auth/login`, guarda el JWT |
| 02 | Crear tarjeta de debito | `POST /debit-cards` |
| 03 | Registrar wallet Yanki | `POST /yanki` |
| 04 | Catalogo Redis - estados tarjeta | `GET /catalogs/debit-card-statuses` |
| 05 | Catalogo Redis - tipos documento | `GET /catalogs/yanki-document-types` |
| 06 | Asociar wallet con tarjeta y cuenta | `PATCH /yanki/wallets/{id}/associate-card` |
| 07 | Cargar wallet desde cuenta | `POST /yanki/wallets/{id}/funds/load` (202 + `requestId`) |
| 08 | Retirar wallet hacia cuenta | `POST /yanki/wallets/{id}/funds/withdraw` (202 + `requestId`) |
| 09 | Consultar carga de fondos | `GET /yanki/wallets/operations/{requestId}` |
| 10 | Consultar retiro de fondos | `GET /yanki/wallets/operations/{requestId}` |
| 11 | Compra con tarjeta de debito | `POST /debit-cards/{id}/purchase` |
| 12 | Movimientos de la tarjeta | `GET /debit-cards/{id}/movements` |

### JWT

La peticion `01 Login admin` guarda el token en la variable de environment `jwt` y en la variable de coleccion `jwt`.
Las peticiones siguientes lo envian como `Authorization: Bearer {{jwt}}`. El environment se entrega con `jwt` vacio;
no es necesario copiar el token manualmente.

### Flujo asincrono

Las operaciones de Yanki y las compras de tarjeta responden antes de que termine el movimiento de dinero:

- `load`: el wallet se acredita solo cuando `account-service` aprueba el debito de la cuenta.
- `withdraw`: el wallet reserva los fondos al crear la solicitud y los recupera si `account-service` rechaza.
- `purchase`: el movimiento queda `PENDING` hasta que `account-service` confirma el cargo.

Repetir `09`, `10` o `12` unos segundos despues permite ver el estado final (`APPROVED` o `REJECTED`).
