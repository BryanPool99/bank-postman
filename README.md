# Bank Postman Collections

Colecciones y environments de prueba para cada fase del proyecto bancario.

| Fase | Coleccion | Environment |
|---|---|---|
| Fase 1 | `Bank-Fase1.postman_collection.json` | `Bank-Fase1.postman_environment.json` |
| Fase 2 | `Bank-Fase2.postman_collection.json` | `Bank-Fase2.postman_environment.json` |
| Fase 3 | `Bank-Fase3.postman_collection.json` | `Bank-Fase3.postman_environment.json` |

Las colecciones de Fase 1 y Fase 2 se conservan como respaldo. La coleccion de Fase 3 se ejecuta contra el API Gateway en `http://localhost:8080`.

## Fase 3

La coleccion es **autocontenida**: crea su propio cliente, cuenta, tarjeta, wallet y credito, y guarda cada id en variables para las peticiones siguientes. No requiere datos precargados; solo la infraestructura y los servicios en ejecucion.

### Requisitos

1. Infraestructura levantada (`bank-infra`: MongoDB con replica set, Kafka, Redis, Kafka UI).
2. Eureka, Config Server y API Gateway en ejecucion.
3. `auth-service`, `debit-card-service` y `yanki-service` registrados en Eureka (los expone el gateway).
4. `customer-service` (8081), `account-service` (8082), `credit-service` (8083) y `transaction-service` (8084) en ejecucion. El gateway solo expone las rutas de la Fase 3, por eso las peticiones de cliente, cuenta, credito y transacciones se llaman directo a cada servicio.

### Orden de ejecucion

| # | Peticion | Verifica |
|---|---|---|
| 01 | Login admin | `POST /auth/login`, guarda el JWT en environment y coleccion |
| 02 | Crear cliente de prueba | `POST /customers` (directo), guarda `customerId` |
| 03 | Crear cuenta de prueba | `POST /accounts` (directo), guarda `accountId` y publica saldo por Kafka |
| 04 | Crear tarjeta de debito | `POST /debit-cards`, guarda `debitCardId` |
| 05 | Registrar wallet Yanki | `POST /yanki`, guarda `walletId` y `walletPhone` |
| 06 | Catalogo Redis - estados tarjeta | `GET /catalogs/debit-card-statuses` |
| 07 | Catalogo Redis - tipos documento | `GET /catalogs/yanki-document-types` |
| 08 | Asociar wallet con tarjeta y cuenta | `PATCH /yanki/wallets/{id}/associate-card` |
| 09 | Cargar wallet desde cuenta | `POST /yanki/wallets/{id}/funds/load` (202 + `requestId`) |
| 10 | Consultar carga de fondos | `GET /yanki/wallets/operations/{requestId}` |
| 11 | Retirar wallet hacia cuenta | `POST /yanki/wallets/{id}/funds/withdraw` (202 + `requestId`) |
| 12 | Consultar retiro de fondos | `GET /yanki/wallets/operations/{requestId}` |
| 13 | Compra con tarjeta de debito | `POST /debit-cards/{id}/purchase` (200, movimiento `PENDING`) |
| 14 | Movimientos de la tarjeta | `GET /debit-cards/{id}/movements` |
| 15 | Crear credito de prueba | `POST /credits` (directo), guarda `creditId` |
| 16 | Pago de credito de terceros | `POST /transactions/credit-payment`, guarda `paymentId` y `paymentTransferId` |
| 17 | Movimientos de la cuenta de origen | `GET /transactions/product/{accountId}`, valida el debito vinculado por `transferId` |

### JWT

La peticion `01 Login admin` guarda el token en la variable de environment `jwt` y en la variable de coleccion `jwt`.
Las peticiones siguientes lo envian como `Authorization: Bearer {{jwt}}`. El environment se entrega con `jwt` vacio;
como el environment tiene prioridad sobre las variables de coleccion, el script de login escribe el token en ambos
ambitos para que no vuelva a quedar vacio. No es necesario copiar el token manualmente.

Los ids dinamicos (`customerId`, `accountId`, `debitCardId`, `walletId`, `loadRequestId`, `withdrawRequestId`,
`creditId`, `paymentId`, `paymentTransferId`) tambien se guardan en environment y coleccion por la misma razon.

### Flujo asincrono

Las operaciones de Yanki y las compras de tarjeta responden antes de que termine el movimiento de dinero:

- `load`: el wallet se acredita solo cuando `account-service` aprueba el debito de la cuenta.
- `withdraw`: el wallet reserva los fondos al crear la solicitud y los recupera si `account-service` rechaza.
- `purchase`: el movimiento queda `PENDING` hasta que `account-service` confirma el cargo.

Repetir `10`, `12` o `14` unos segundos despues permite ver el estado final (`APPROVED` o `REJECTED`).

### Ejecucion con Newman

Para ejecutar la coleccion completa de forma automatica, dejar una pausa entre peticiones para que las
operaciones asincronas terminen antes de consultarlas:

```powershell
npx --yes newman run Bank-Fase3.postman_collection.json `
  -e Bank-Fase3.postman_environment.json `
  --delay-request 2500
```

Resultado esperado: 17 peticiones y 28 aserciones sin fallos.
