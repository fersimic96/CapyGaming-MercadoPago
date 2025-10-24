# Guia de Integracion MercadoPago - CapyGaming
## Documento de Coordinacion entre Developer 1, Developer 2 y Developer 3

**Branch:** `feature/CAPY-MP-001-mercadopago-integration`
**Fecha:** 2025-10-23
**Estado:** Integracion y Testing Final

---

## INDICE

1. [Estado Actual del Proyecto](#estado-actual-del-proyecto)
2. [Arquitectura de Integracion](#arquitectura-de-integracion)
3. [Fase 1: Preparacion de Base de Datos](#fase-1-preparacion-de-base-de-datos)
4. [Fase 2: Verificacion de Backend](#fase-2-verificacion-de-backend)
5. [Fase 3: Integracion Frontend-Backend](#fase-3-integracion-frontend-backend)
6. [Fase 4: Testing Automatizado](#fase-4-testing-automatizado)
7. [Fase 5: Testing End-to-End](#fase-5-testing-end-to-end)
8. [Fase 6: Configuracion de Webhooks](#fase-6-configuracion-de-webhooks)
9. [Estrategia de Commits](#estrategia-de-commits)
10. [Checklist de Integracion](#checklist-de-integracion)
11. [Troubleshooting](#troubleshooting)

---

## ESTADO ACTUAL DEL PROYECTO

### Developer 1 - Backend (COMPLETADO)

**Estado:** Backend implementado completamente

**Archivos Creados:**
- `backend/routes/mercadopagoRoutes.js` - Rutas de API
- `backend/controllers/mercadopagoController.js` - Logica de negocio
- `backend/services/mercadopagoService.js` - Integracion con SDK de MercadoPago
- `backend/middleware/mercadopagoValidation.js` - Validacion de requests
- `backend/middleware/webhookSecurity.js` - Seguridad de webhooks
- `backend/bd/mercadopago-tables.sql` - Schema de base de datos

**Endpoints Implementados:**
- POST `/api/pagos/crear-preferencia` - Crear preferencia de pago
- GET `/api/pagos/estado/:orderId` - Consultar estado de orden
- POST `/api/webhooks/webhook` - Recibir notificaciones de MercadoPago

**Base de Datos:**
- Tabla `orden_pago` - Ordenes de compra
- Tabla `item_orden` - Items de cada orden
- Tabla `pago_mercadopago` - Informacion de pagos
- Tabla `webhook_evento` - Log de eventos de webhooks

### Developer 2 - Frontend (COMPLETADO - MODO MOCK)

**Estado:** Frontend implementado con mocks, listo para integracion

**Archivos Creados:**
- `frontend/src/services/mercadopagoService.js` - Servicio con USE_MOCK = true
- `frontend/src/composables/usePayment.js` - Composable de pagos
- `frontend/src/components/PaymentSuccess.vue` - Vista de exito
- `frontend/src/components/PaymentFailure.vue` - Vista de fallo
- `frontend/src/components/PaymentPending.vue` - Vista de pendiente
- `frontend/src/router/index.js` - Rutas de payment agregadas

**Estado de Integracion:**
- USE_MOCK = true (pendiente cambiar a false)
- Contrato de API definido con Developer 1
- Componentes UI completos y funcionales

### Developer 3 - Testing (PARCIALMENTE COMPLETADO)

**Estado:** Testing de Auth y Products completo, falta MercadoPago

**Archivos Creados:**
- `testing/scripts/test-auth-endpoints.js` - Tests de autenticacion
- `testing/scripts/test-products-endpoints.js` - Tests de productos
- `testing/documentation/` - Documentacion de APIs
- `testing/standards/testing-standards.md` - Estandares

**Pendiente:**
- Script de testing para endpoints de MercadoPago
- Testing de webhooks
- Testing de integracion end-to-end
- Documentacion de API de MercadoPago

---

## ARQUITECTURA DE INTEGRACION

### Flujo Completo de Pago

```
1. Usuario completa checkout en frontend
   |
   v
2. Frontend (usePayment) prepara datos
   |
   v
3. POST /api/pagos/crear-preferencia
   |
   v
4. Backend valida y crea orden en BD
   |
   v
5. Backend llama a SDK de MercadoPago
   |
   v
6. Backend recibe preferenceId e initPoint
   |
   v
7. Backend guarda preferencia en BD
   |
   v
8. Backend responde a frontend
   |
   v
9. Frontend redirige a initPoint de MercadoPago
   |
   v
10. Usuario paga en MercadoPago
    |
    v
11. MercadoPago redirige a /payment/success|failure|pending
    |
    v
12. MercadoPago envia webhook a /api/webhooks/webhook
    |
    v
13. Backend procesa webhook y actualiza BD
    |
    v
14. Frontend muestra resultado final
```

### Contrato de API Frontend-Backend

**Request de Frontend a Backend:**
```javascript
POST /api/pagos/crear-preferencia
Content-Type: application/json
Authorization: Bearer <token>

{
  "items": [
    {
      "id": 1,
      "title": "Cyberpunk 2077",
      "quantity": 1,
      "unit_price": 5999.99,
      "picture_url": "https://..."
    }
  ],
  "payer": {
    "name": "Juan",
    "surname": "Perez",
    "email": "juan@email.com",
    "dni": 12345678
  }
}
```

**Response de Backend a Frontend:**
```javascript
{
  "success": true,
  "preferenceId": "123456-abc-def",
  "initPoint": "https://www.mercadopago.com.ar/checkout/...",
  "sandboxInitPoint": "https://sandbox.mercadopago.com.ar/checkout/...",
  "orderId": "ORDEN-1729234567890-abc123"
}
```

---

## FASE 1: PREPARACION DE BASE DE DATOS

**Responsable:** Developer 1 (con verificacion de Developer 3)

### Paso 1.1: Verificar Tablas Existentes

```bash
# Conectarse a PostgreSQL
docker exec -it capygaming-db psql -U postgres -d capygaming

# Verificar tablas de MercadoPago
\dt

# Deberia mostrar:
# - orden_pago
# - item_orden
# - pago_mercadopago
# - webhook_evento
```

### Paso 1.2: Crear Tablas si No Existen

```bash
# Desde el directorio raiz del proyecto
docker exec -i capygaming-db psql -U postgres -d capygaming < backend/bd/mercadopago-tables.sql
```

### Paso 1.3: Verificar Estructura de Tablas

```sql
-- Verificar tabla orden_pago
SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_name = 'orden_pago';

-- Verificar tabla item_orden
SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_name = 'item_orden';

-- Verificar tabla pago_mercadopago
SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_name = 'pago_mercadopago';

-- Verificar tabla webhook_evento
SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_name = 'webhook_evento';
```

### Paso 1.4: Verificar Relaciones de Claves Foraneas

```sql
-- Verificar foreign keys
SELECT
    tc.table_name,
    kcu.column_name,
    ccu.table_name AS foreign_table_name,
    ccu.column_name AS foreign_column_name
FROM information_schema.table_constraints AS tc
JOIN information_schema.key_column_usage AS kcu
  ON tc.constraint_name = kcu.constraint_name
  AND tc.table_schema = kcu.table_schema
JOIN information_schema.constraint_column_usage AS ccu
  ON ccu.constraint_name = tc.constraint_name
  AND ccu.table_schema = tc.table_schema
WHERE tc.constraint_type = 'FOREIGN KEY'
  AND tc.table_name IN ('orden_pago', 'item_orden', 'pago_mercadopago');
```

### Paso 1.5: Commit de Verificacion

**Solo si se crean las tablas:**

```bash
git add backend/bd/mercadopago-tables.sql
git commit -m "feat(database): crear tablas para integracion con MercadoPago

Crear schema completo de base de datos para sistema de pagos.

Tablas creadas:
- orden_pago: Ordenes de compra con total y estado
- item_orden: Items incluidos en cada orden
- pago_mercadopago: Informacion de pagos procesados
- webhook_evento: Log de eventos de webhooks

Relaciones:
- orden_pago.dni_usuario -> usuario.dni
- item_orden.id_orden -> orden_pago.id_orden
- item_orden.producto_id -> producto.id_producto
- pago_mercadopago.id_orden -> orden_pago.id_orden

Indices creados para optimizacion de consultas.

Developer: Developer 1 (Backend)"
```

---

## FASE 2: VERIFICACION DE BACKEND

**Responsable:** Developer 1 y Developer 3

### Paso 2.1: Verificar Variables de Entorno

```bash
# Verificar que existan en backend/.env
cat backend/.env | grep MERCADOPAGO

# Deberia mostrar:
# MERCADOPAGO_ACCESS_TOKEN=TEST-...
# MERCADOPAGO_PUBLIC_KEY=TEST-...
```

**Si no existen, agregarlas:**

```bash
# En backend/.env
MERCADOPAGO_ACCESS_TOKEN=TEST-8676695061727804-101112-...
MERCADOPAGO_PUBLIC_KEY=TEST-d4f7a3b0-be9a-4842-b785-...
```

### Paso 2.2: Verificar Montaje de Rutas en Server

```javascript
// Verificar en backend/server.js que esten estas lineas:
import mercadopagoRoutes from './routes/mercadopagoRoutes.js';

app.use('/api/pagos', mercadopagoRoutes);
app.use('/api/webhooks', mercadopagoRoutes);
```

### Paso 2.3: Levantar Backend y Verificar Logs

```bash
# Levantar servicios
docker-compose up -d

# Ver logs del backend
docker logs -f capygaming-backend

# Deberia mostrar:
# "Servidor ejecutandose en http://localhost:3001"
```

### Paso 2.4: Test Manual con curl (Developer 3)

```bash
# Test 1: Health check
curl http://localhost:3001/api/health

# Test 2: Verificar que endpoint exista (sin token aun)
curl -X POST http://localhost:3001/api/pagos/crear-preferencia \
  -H "Content-Type: application/json" \
  -d '{
    "items": [
      {
        "title": "Test Product",
        "quantity": 1,
        "unit_price": 100
      }
    ],
    "payer": {
      "name": "Test",
      "surname": "User",
      "email": "test@test.com",
      "dni": 12345678
    }
  }'

# Respuesta esperada:
# {
#   "success": true,
#   "preferenceId": "...",
#   "initPoint": "https://...",
#   "orderId": "ORDEN-..."
# }
```

### Paso 2.5: Verificar Creacion en Base de Datos

```sql
-- Conectarse a la BD
docker exec -it capygaming-db psql -U postgres -d capygaming

-- Verificar orden creada
SELECT * FROM orden_pago ORDER BY fecha_creacion DESC LIMIT 1;

-- Verificar items
SELECT * FROM item_orden WHERE id_orden = (
  SELECT id_orden FROM orden_pago ORDER BY fecha_creacion DESC LIMIT 1
);

-- Verificar pago
SELECT * FROM pago_mercadopago WHERE id_orden = (
  SELECT id_orden FROM orden_pago ORDER BY fecha_creacion DESC LIMIT 1
);
```

---

## FASE 3: INTEGRACION FRONTEND-BACKEND

**Responsable:** Developer 2

### Paso 3.1: Cambiar Modo MOCK a Real

**Archivo:** `frontend/src/services/mercadopagoService.js`

```javascript
// ANTES:
const USE_MOCK = true;

// DESPUES:
const USE_MOCK = false;
```

### Paso 3.2: Ajustar URL del Endpoint

Verificar que la URL del endpoint coincida con el backend:

```javascript
// En mercadopagoService.js
const response = await fetch(`${API_BASE}/pagos/crear-preferencia`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`  // IMPORTANTE: Incluir token
  },
  body: JSON.stringify(orderData),
});
```

### Paso 3.3: Ajustar Estructura de Datos

Verificar que el frontend envie los datos en el formato que espera el backend:

```javascript
// En usePayment.js, verificar la estructura:
const orderData = {
  items: cartItems.map(item => ({
    id: item.id,                    // CAMBIO: de id_producto a id
    title: item.nombre,             // CAMBIO: de nombre a title
    quantity: item.quantity,
    unit_price: item.precio,        // CAMBIO: de precio a unit_price
    picture_url: item.imagen || ''  // AGREGAR: URL de imagen
  })),
  payer: {
    name: formData.nombre,
    surname: formData.apellidos,
    email: formData.email,
    dni: formData.dni || null       // AGREGAR: DNI si esta disponible
  }
};
```

### Paso 3.4: Actualizar usePayment.js

**Archivo:** `frontend/src/composables/usePayment.js`

```javascript
const processPayment = async (formData) => {
  isProcessing.value = true;
  error.value = null;

  try {
    const cartItems = getCart();

    // Estructura ajustada al contrato con backend
    const orderData = {
      items: cartItems.map(item => ({
        id: item.id,
        title: item.nombre,
        quantity: item.quantity,
        unit_price: parseFloat(item.precio),
        picture_url: item.imagen || ''
      })),
      payer: {
        name: formData.nombre,
        surname: formData.apellidos,
        email: formData.email,
        dni: formData.dni || null
      }
    };

    console.log('Enviando orden a backend:', orderData);

    // Llamar al servicio real
    const response = await mercadopagoService.createPreference(orderData);

    console.log('Respuesta del backend:', response);

    preferenceId.value = response.preferenceId;

    // Usar sandboxInitPoint en desarrollo, initPoint en produccion
    const redirectUrl = process.env.NODE_ENV === 'development'
      ? response.sandboxInitPoint || response.initPoint
      : response.initPoint;

    if (redirectUrl) {
      window.location.href = redirectUrl;
    } else {
      throw new Error('No se recibio URL de redireccion');
    }

  } catch (err) {
    console.error('Error al procesar pago:', err);
    error.value = err.message || 'Error al procesar el pago';
    isProcessing.value = false;
  }
};
```

### Paso 3.5: Testing en Navegador

1. Levantar frontend:
```bash
cd frontend
npm run dev
```

2. Abrir navegador en `http://localhost:5173`

3. Realizar compra de prueba:
   - Agregar productos al carrito
   - Ir a checkout
   - Completar formulario
   - Click en "Finalizar compra"

4. Verificar en consola del navegador:
   - No debe haber errores de red (Network tab)
   - Debe mostrar logs de "Enviando orden..." y "Respuesta del backend..."
   - Debe redirigir a MercadoPago

5. En MercadoPago (ambiente TEST):
   - Usar tarjetas de prueba: https://www.mercadopago.com.ar/developers/es/docs/checkout-pro/additional-content/test-cards
   - Tarjeta APROBADA: 5031 7557 3453 0604
   - CVV: 123
   - Fecha: Cualquier fecha futura

### Paso 3.6: Commit de Integracion

```bash
git add frontend/src/services/mercadopagoService.js
git add frontend/src/composables/usePayment.js

git commit -m "feat(payment): cambiar de modo MOCK a integracion real con backend

Modificar servicio y composable de pagos para integrar con API real.

Cambios en mercadopagoService.js:
- USE_MOCK = false
- Ajustar URL a /api/pagos/crear-preferencia
- Mantener estructura de request segun contrato

Cambios en usePayment.js:
- Ajustar mapeo de items (id, title, unit_price, picture_url)
- Agregar dni en payer
- Mejorar logs de debugging
- Usar sandboxInitPoint en desarrollo

Testing realizado:
- Compra de prueba completada exitosamente
- Verificado redireccion a MercadoPago
- Probado con tarjetas de test

Developer: Developer 2 (Frontend)"
```

---

## FASE 4: TESTING AUTOMATIZADO

**Responsable:** Developer 3

### Paso 4.1: Crear Script de Testing para MercadoPago

**Archivo:** `testing/scripts/test-mercadopago-endpoints.js`

```javascript
import axios from 'axios';

const BASE_URL = 'http://localhost:3001/api';

class MercadoPagoTester {
  constructor() {
    this.results = [];
    this.passed = 0;
    this.failed = 0;
    this.orderId = null;
    this.preferenceId = null;
  }

  log(message, type = 'info') {
    const icons = {
      info: '[INFO]',
      success: '[PASS]',
      error: '[FAIL]',
      warning: '[WARN]',
      test: '[TEST]'
    };
    console.log(`${icons[type]} ${message}`);
  }

  addResult(test, status, details = {}) {
    this.results.push({ test, status, ...details });
    if (status === 'PASS') this.passed++;
    else this.failed++;
  }

  async testCrearPreferencia() {
    this.log('\n--- Test: POST /pagos/crear-preferencia ---', 'test');
    try {
      const orderData = {
        items: [
          {
            id: 1,
            title: 'Test Product - Cyberpunk 2077',
            quantity: 2,
            unit_price: 5999.99,
            picture_url: 'https://example.com/image.jpg'
          },
          {
            id: 2,
            title: 'Test Product - The Witcher 3',
            quantity: 1,
            unit_price: 3999.99
          }
        ],
        payer: {
          name: 'AutoTest',
          surname: 'MercadoPago',
          email: `test-mp-${Date.now()}@test.com`,
          dni: 12345678
        }
      };

      const response = await axios.post(
        `${BASE_URL}/pagos/crear-preferencia`,
        orderData
      );

      this.log(`Status: ${response.status}`, 'success');
      this.log(`Order ID: ${response.data.orderId}`, 'info');
      this.log(`Preference ID: ${response.data.preferenceId}`, 'info');
      this.log(`Init Point: ${response.data.initPoint}`, 'info');

      // Guardar para tests posteriores
      this.orderId = response.data.orderId;
      this.preferenceId = response.data.preferenceId;

      // Validaciones
      if (!response.data.success) throw new Error('success = false');
      if (!response.data.orderId) throw new Error('No orderId');
      if (!response.data.preferenceId) throw new Error('No preferenceId');
      if (!response.data.initPoint) throw new Error('No initPoint');

      this.addResult('POST /pagos/crear-preferencia', 'PASS', {
        orderId: this.orderId,
        preferenceId: this.preferenceId
      });

    } catch (error) {
      this.log(`Error: ${error.message}`, 'error');
      this.addResult('POST /pagos/crear-preferencia', 'FAIL', {
        error: error.message
      });
    }
  }

  async testConsultarEstado() {
    this.log('\n--- Test: GET /pagos/estado/:orderId ---', 'test');

    if (!this.orderId) {
      this.log('Skipping: No orderId disponible', 'warning');
      return;
    }

    try {
      const response = await axios.get(
        `${BASE_URL}/pagos/estado/${this.orderId}`
      );

      this.log(`Status: ${response.status}`, 'success');
      this.log(`Order ID: ${response.data.orderId}`, 'info');
      this.log(`Status: ${response.data.status}`, 'info');

      // Validaciones
      if (!response.data.success) throw new Error('success = false');
      if (!response.data.orderId) throw new Error('No orderId');
      if (!response.data.status) throw new Error('No status');

      this.addResult('GET /pagos/estado/:orderId', 'PASS', {
        orderId: response.data.orderId,
        status: response.data.status
      });

    } catch (error) {
      this.log(`Error: ${error.message}`, 'error');
      this.addResult('GET /pagos/estado/:orderId', 'FAIL', {
        error: error.message
      });
    }
  }

  async testConsultarEstadoInvalido() {
    this.log('\n--- Test: GET /pagos/estado/:orderId (Invalid) ---', 'test');
    try {
      await axios.get(`${BASE_URL}/pagos/estado/ORDEN-INVALIDO`);

      this.log('Error: Deberia retornar 404', 'error');
      this.addResult('GET /pagos/estado/:orderId (404)', 'FAIL');

    } catch (error) {
      if (error.response && error.response.status === 404) {
        this.log('404 Not Found (esperado)', 'success');
        this.addResult('GET /pagos/estado/:orderId (404)', 'PASS');
      } else {
        this.log(`Error inesperado: ${error.message}`, 'error');
        this.addResult('GET /pagos/estado/:orderId (404)', 'FAIL');
      }
    }
  }

  async testCrearPreferenciaInvalida() {
    this.log('\n--- Test: POST /pagos/crear-preferencia (Invalid Data) ---', 'test');
    try {
      await axios.post(`${BASE_URL}/pagos/crear-preferencia`, {
        items: [],  // Items vacios (invalido)
        payer: {}   // Payer vacio (invalido)
      });

      this.log('Error: Deberia retornar 400', 'error');
      this.addResult('POST /pagos/crear-preferencia (400)', 'FAIL');

    } catch (error) {
      if (error.response && error.response.status === 400) {
        this.log('400 Bad Request (esperado)', 'success');
        this.log(`Mensaje: ${error.response.data.error}`, 'info');
        this.addResult('POST /pagos/crear-preferencia (400)', 'PASS');
      } else {
        this.log(`Error inesperado: ${error.message}`, 'error');
        this.addResult('POST /pagos/crear-preferencia (400)', 'FAIL');
      }
    }
  }

  printSummary() {
    console.log('\n===============================================');
    console.log('RESUMEN DE TESTS - MERCADOPAGO API');
    console.log('===============================================');
    console.log(`Total tests: ${this.results.length}`);
    console.log(`Passed: ${this.passed}`);
    console.log(`Failed: ${this.failed}`);
    console.log('===============================================\n');

    if (this.failed === 0) {
      console.log('[SUCCESS] Todos los tests pasaron correctamente\n');
    } else {
      console.log('[FAILURE] Algunos tests fallaron\n');
      console.log('Tests fallidos:');
      this.results
        .filter(r => r.status === 'FAIL')
        .forEach(r => {
          console.log(`- ${r.test}: ${r.error || 'Unknown error'}`);
        });
    }
  }

  async runAllTests() {
    console.log('\n===============================================');
    console.log('INICIANDO TESTS - MERCADOPAGO API');
    console.log('===============================================\n');

    await this.testCrearPreferencia();
    await this.testConsultarEstado();
    await this.testConsultarEstadoInvalido();
    await this.testCrearPreferenciaInvalida();

    this.printSummary();
  }
}

// Ejecutar tests
const tester = new MercadoPagoTester();
tester.runAllTests();
```

### Paso 4.2: Actualizar package.json de Testing

**Archivo:** `testing/scripts/package.json`

```json
{
  "name": "capygaming-testing",
  "version": "1.0.0",
  "description": "Testing scripts for CapyGaming API",
  "type": "module",
  "scripts": {
    "test:auth": "node test-auth-endpoints.js",
    "test:products": "node test-products-endpoints.js",
    "test:mercadopago": "node test-mercadopago-endpoints.js",
    "test:all": "node test-auth-endpoints.js && node test-products-endpoints.js && node test-mercadopago-endpoints.js"
  },
  "dependencies": {
    "axios": "^1.6.0"
  }
}
```

### Paso 4.3: Ejecutar Tests

```bash
cd testing/scripts

# Test solo de MercadoPago
npm run test:mercadopago

# Todos los tests
npm run test:all
```

### Paso 4.4: Documentar Resultados

**Crear:** `testing/documentation/api-mercadopago-documentation.md`

```markdown
# API MercadoPago - Documentacion

## Endpoints

### POST /api/pagos/crear-preferencia
Crear una preferencia de pago en MercadoPago.

**Request:**
- Method: POST
- URL: /api/pagos/crear-preferencia
- Headers:
  - Content-Type: application/json
  - Authorization: Bearer <token> (opcional)

**Body:**
{
  "items": [
    {
      "id": 1,
      "title": "Producto 1",
      "quantity": 2,
      "unit_price": 5999.99,
      "picture_url": "https://..."
    }
  ],
  "payer": {
    "name": "Juan",
    "surname": "Perez",
    "email": "juan@example.com",
    "dni": 12345678
  }
}

**Response (200):**
{
  "success": true,
  "preferenceId": "123456-abc-def",
  "initPoint": "https://www.mercadopago.com.ar/checkout/...",
  "sandboxInitPoint": "https://sandbox.mercadopago.com.ar/checkout/...",
  "orderId": "ORDEN-1729234567890-abc123"
}

**Response (400):**
{
  "success": false,
  "error": "Se requiere al menos un item en el pedido"
}

### GET /api/pagos/estado/:orderId
Consultar el estado de una orden de pago.

**Request:**
- Method: GET
- URL: /api/pagos/estado/:orderId
- Params:
  - orderId: ID de la orden (ej: "ORDEN-1729234567890-abc123")

**Response (200):**
{
  "success": true,
  "orderId": "ORDEN-1729234567890-abc123",
  "status": "approved",
  "statusDetail": "accredited",
  "paymentId": "123456789",
  "transactionAmount": 15999.97,
  "paymentMethod": "visa",
  "dateApproved": "2025-10-23T10:30:00.000Z"
}

**Response (404):**
{
  "success": false,
  "error": "Orden no encontrada"
}

### POST /api/webhooks/webhook
Recibir notificaciones de MercadoPago (uso interno).

Este endpoint es llamado automaticamente por MercadoPago cuando hay cambios en el estado de un pago.

**Request:**
- Method: POST
- URL: /api/webhooks/webhook
- Headers:
  - x-signature: "ts=...,v1=..."
  - x-request-id: "unique-request-id"

**Body:**
{
  "type": "payment",
  "data": {
    "id": "123456789"
  }
}

**Response (200):**
{
  "received": true
}

## Tarjetas de Prueba

Para testing en ambiente TEST de MercadoPago:

**Tarjeta APROBADA:**
- Numero: 5031 7557 3453 0604
- CVV: 123
- Fecha: Cualquier fecha futura

**Tarjeta RECHAZADA:**
- Numero: 5031 4332 1540 6351
- CVV: 123
- Fecha: Cualquier fecha futura

Mas informacion: https://www.mercadopago.com.ar/developers/es/docs/checkout-pro/additional-content/test-cards
```

### Paso 4.5: Commit de Testing

```bash
git add testing/scripts/test-mercadopago-endpoints.js
git add testing/scripts/package.json
git add testing/documentation/api-mercadopago-documentation.md

git commit -m "test(api): agregar testing automatizado de endpoints MercadoPago

Crear script de testing para validar integracion con MercadoPago.

Tests implementados:
- POST /pagos/crear-preferencia (happy path)
- GET /pagos/estado/:orderId (happy path)
- GET /pagos/estado/:orderId (404 error)
- POST /pagos/crear-preferencia (400 error)

Archivos creados:
- test-mercadopago-endpoints.js: Script de testing
- api-mercadopago-documentation.md: Documentacion completa

Testing realizado:
- 4 tests ejecutados
- 4 tests pasados
- 0 tests fallidos

Developer: Developer 3 (Testing)"
```

---

## FASE 5: TESTING END-TO-END

**Responsable:** Developer 3 (con coordinacion de Developer 1 y 2)

### Paso 5.1: Preparar Ambiente de Testing

```bash
# Asegurar que todo este corriendo
docker-compose ps

# Deberia mostrar:
# capygaming-backend   running
# capygaming-db        running
# capygaming-frontend  running
```

### Paso 5.2: Testing Manual Completo

**Checklist de Pasos:**

1. Abrir navegador en `http://localhost:5173`
2. Registrarse como nuevo usuario
3. Login con el usuario creado
4. Navegar al catalogo de productos
5. Agregar 3 productos diferentes al carrito
6. Ir al carrito (revisar que muestre los productos correctamente)
7. Click en "Proceder al pago"
8. Completar formulario de checkout:
   - Verificar que datos de usuario esten prellenados
   - Completar direccion de envio
   - Seleccionar metodo de envio
9. Click en "Finalizar compra"
10. Verificar redireccion a MercadoPago
11. Completar pago con tarjeta de prueba (5031 7557 3453 0604)
12. Verificar redireccion a `/payment/success`
13. Verificar que carrito este vacio
14. Verificar mensaje de confirmacion

### Paso 5.3: Verificacion en Base de Datos

```sql
-- Conectarse a la BD
docker exec -it capygaming-db psql -U postgres -d capygaming

-- Ver ultima orden creada
SELECT
  op.orden_id,
  op.total,
  op.estado,
  op.fecha_creacion,
  u.email as usuario_email
FROM orden_pago op
LEFT JOIN usuario u ON op.dni_usuario = u.dni
ORDER BY op.fecha_creacion DESC
LIMIT 1;

-- Ver items de la orden
SELECT
  io.nombre,
  io.cantidad,
  io.precio_unitario,
  io.precio_total
FROM item_orden io
WHERE io.id_orden = (
  SELECT id_orden FROM orden_pago ORDER BY fecha_creacion DESC LIMIT 1
);

-- Ver info de pago
SELECT
  pm.preference_id,
  pm.payment_id,
  pm.status,
  pm.status_detail,
  pm.payment_method,
  pm.transaction_amount
FROM pago_mercadopago pm
WHERE pm.id_orden = (
  SELECT id_orden FROM orden_pago ORDER BY fecha_creacion DESC LIMIT 1
);

-- Ver eventos de webhook recibidos
SELECT
  tipo_evento,
  payment_id,
  procesado,
  fecha_recibido
FROM webhook_evento
ORDER BY fecha_recibido DESC
LIMIT 5;
```

### Paso 5.4: Testing de Casos Edge

**Caso 1: Pago Rechazado**
1. Repetir proceso de compra
2. Usar tarjeta RECHAZADA: 5031 4332 1540 6351
3. Verificar redireccion a `/payment/failure`
4. Verificar mensaje de error apropiado
5. Verificar boton de "Reintentar"

**Caso 2: Pago Pendiente**
1. Repetir proceso de compra
2. Usar metodo de pago "Rapipago" o "Pago Facil"
3. Verificar redireccion a `/payment/pending`
4. Verificar mensaje informativo

**Caso 3: Usuario Sin Login**
1. Logout del sistema
2. Agregar productos al carrito
3. Intentar checkout
4. Verificar que pida login o permita checkout como invitado

### Paso 5.5: Documentar Resultados

**Crear:** `testing/documentation/test-results-e2e-mercadopago.md`

```markdown
# Resultados de Testing End-to-End - MercadoPago Integration

**Fecha:** 2025-10-23
**Tester:** Developer 3
**Ambiente:** Development (TEST de MercadoPago)

## Test 1: Flujo Completo de Pago Exitoso

**Pasos:** [Detallar pasos seguidos]
**Resultado:** PASS / FAIL
**Observaciones:** [Cualquier observacion relevante]
**Screenshots:** [Agregar si es necesario]

## Test 2: Pago Rechazado

**Pasos:** [Detallar pasos seguidos]
**Resultado:** PASS / FAIL
**Observaciones:** [Cualquier observacion relevante]

## Test 3: Pago Pendiente

**Pasos:** [Detallar pasos seguidos]
**Resultado:** PASS / FAIL
**Observaciones:** [Cualquier observacion relevante]

## Test 4: Verificacion de Base de Datos

**Resultado:** PASS / FAIL
**Tablas verificadas:**
- orden_pago: OK
- item_orden: OK
- pago_mercadopago: OK
- webhook_evento: OK

## Resumen

**Total tests:** 4
**Passed:** [numero]
**Failed:** [numero]

**Bloqueantes encontrados:** [Listar si hay]
**Issues menores:** [Listar si hay]
```

---

## FASE 6: CONFIGURACION DE WEBHOOKS

**Responsable:** Developer 1 (con verificacion de Developer 3)

### Paso 6.1: Exponer Backend a Internet (Para Testing)

**Opcion 1: Usar ngrok (Recomendado para desarrollo)**

```bash
# Instalar ngrok si no esta instalado
# https://ngrok.com/download

# Exponer puerto 3001
ngrok http 3001

# Copiar la URL generada (ej: https://abc123.ngrok.io)
```

**Opcion 2: Usar localtunnel**

```bash
npm install -g localtunnel
lt --port 3001
```

### Paso 6.2: Configurar Webhook en MercadoPago

1. Ir a: https://www.mercadopago.com.ar/developers/panel/app
2. Seleccionar tu aplicacion TEST
3. Ir a "Webhooks"
4. Click en "Configurar webhooks"
5. URL de produccion: `https://[tu-ngrok-url]/api/webhooks/webhook`
6. Eventos a notificar: Seleccionar "Pagos"
7. Guardar configuracion

### Paso 6.3: Verificar Recepcion de Webhooks

**Monitorear logs del backend:**

```bash
docker logs -f capygaming-backend

# Deberia mostrar algo como:
# [INFO] Webhook recibido: payment
# [INFO] Payment ID: 123456789
# [INFO] Status: approved
```

**Verificar en base de datos:**

```sql
SELECT * FROM webhook_evento ORDER BY fecha_recibido DESC LIMIT 5;
```

### Paso 6.4: Testing de Webhooks

1. Realizar una compra de prueba completa
2. Completar pago en MercadoPago
3. Esperar 5-10 segundos
4. Verificar que llegue el webhook:
   ```sql
   SELECT * FROM webhook_evento WHERE procesado = true ORDER BY fecha_recibido DESC LIMIT 1;
   ```
5. Verificar que se actualice el estado de la orden:
   ```sql
   SELECT orden_id, estado FROM orden_pago ORDER BY fecha_actualizacion DESC LIMIT 1;
   ```

### Paso 6.5: Documentar Configuracion

Agregar a `testing/documentation/api-mercadopago-documentation.md`:

```markdown
## Configuracion de Webhooks

**URL del webhook:** https://[tu-dominio]/api/webhooks/webhook

**Eventos configurados:**
- payment (actualizaciones de pagos)

**Seguridad implementada:**
- Validacion de firma HMAC-SHA256
- Rate limiting (100 requests/minuto por IP)
- Validacion de estructura de datos

**Testing:**
- URL de ngrok: [tu-url-temporal]
- Fecha de prueba: 2025-10-23
- Estado: Funcionando correctamente
```

---

## ESTRATEGIA DE COMMITS

### Principios Generales

1. **Commits Atomicos:** Un commit = Un cambio logico completo
2. **Mensajes Descriptivos:** Seguir convencion del proyecto
3. **Testing Antes de Commit:** Verificar que todo funcione
4. **Commits Frecuentes:** No acumular muchos cambios

### Formato de Commits

```
<tipo>(<scope>): <descripcion corta>

<descripcion larga opcional>
<detalles de implementacion>
<archivos modificados>

Developer: [Developer 1/2/3]
```

### Tipos de Commit

- `feat`: Nueva funcionalidad
- `fix`: Correccion de bugs
- `test`: Agregar o modificar tests
- `docs`: Documentacion
- `chore`: Tareas de mantenimiento
- `refactor`: Refactorizacion de codigo
- `style`: Cambios de formato

### Scopes Comunes

- `payment`: Sistema de pagos
- `api`: Backend endpoints
- `ui`: Frontend components
- `database`: Cambios en BD
- `testing`: Scripts de testing
- `docs`: Documentacion

### Ejemplo de Commits para esta Integracion

```bash
# Developer 1 - Base de datos
git commit -m "feat(database): crear tablas para integracion MercadoPago
[detalles...]
Developer: Developer 1 (Backend)"

# Developer 1 - Verificacion de integracion
git commit -m "test(api): verificar integracion completa de MercadoPago
[detalles...]
Developer: Developer 1 (Backend)"

# Developer 2 - Cambio a modo real
git commit -m "feat(payment): cambiar de modo MOCK a integracion real
[detalles...]
Developer: Developer 2 (Frontend)"

# Developer 2 - Ajustes post-integracion
git commit -m "fix(payment): ajustar estructura de datos segun contrato API
[detalles...]
Developer: Developer 2 (Frontend)"

# Developer 3 - Testing
git commit -m "test(api): agregar testing automatizado de MercadoPago
[detalles...]
Developer: Developer 3 (Testing)"

# Developer 3 - Documentacion
git commit -m "docs(api): documentar endpoints y flujo de MercadoPago
[detalles...]
Developer: Developer 3 (Testing)"
```

### Workflow de Commits

```bash
# 1. Verificar rama actual
git branch --show-current
# Debe ser: feature/CAPY-MP-001-mercadopago-integration

# 2. Ver cambios
git status
git diff

# 3. Agregar archivos especificos
git add [archivos-relacionados]

# 4. Commit con mensaje descriptivo
git commit -m "[mensaje siguiendo formato]"

# 5. Pull con rebase antes de push
git pull origin feature/CAPY-MP-001-mercadopago-integration --rebase

# 6. Resolver conflictos si hay

# 7. Push
git push origin feature/CAPY-MP-001-mercadopago-integration
```

---

## CHECKLIST DE INTEGRACION

### Developer 1 - Backend

- [ ] Verificar tablas de BD creadas
- [ ] Verificar variables de entorno configuradas
- [ ] Verificar rutas montadas en server.js
- [ ] Testing manual con curl exitoso
- [ ] Verificar creacion de registros en BD
- [ ] Configurar webhooks en MercadoPago
- [ ] Verificar recepcion de webhooks
- [ ] Commits atomicos realizados
- [ ] Pull request creado (si aplica)

### Developer 2 - Frontend

- [ ] Cambiar USE_MOCK a false
- [ ] Ajustar estructura de datos segun contrato
- [ ] Verificar URL del endpoint correcta
- [ ] Testing en navegador exitoso
- [ ] Verificar redireccion a MercadoPago funciona
- [ ] Verificar componentes Success/Failure/Pending funcionan
- [ ] Testing con tarjetas de prueba completado
- [ ] Commits atomicos realizados
- [ ] Pull request creado (si aplica)

### Developer 3 - Testing

- [ ] Script de testing de MercadoPago creado
- [ ] Tests automatizados ejecutados exitosamente
- [ ] Documentacion de API creada
- [ ] Testing end-to-end completado
- [ ] Resultados de testing documentados
- [ ] Verificacion de BD realizada
- [ ] Testing de casos edge completado
- [ ] Commits atomicos realizados
- [ ] Pull request creado (si aplica)

### Equipo Completo

- [ ] Reunion de coordinacion realizada
- [ ] Contratos de API verificados
- [ ] Integracion frontend-backend funciona
- [ ] Testing completo exitoso
- [ ] Documentacion actualizada
- [ ] Branch lista para merge a main
- [ ] Code review realizado
- [ ] Aprobacion de Product Owner (si aplica)

---

## TROUBLESHOOTING

### Problema 1: Frontend no puede conectar con Backend

**Sintomas:**
- Error de CORS
- Network error en consola
- 404 Not Found

**Solucion:**
```bash
# Verificar que backend este corriendo
docker ps | grep backend

# Verificar URL en frontend
cat frontend/.env | grep VITE_API_URL
# Debe ser: VITE_API_URL=http://localhost:3001

# Verificar CORS en backend
cat backend/server.js | grep cors
# Debe incluir origin del frontend

# Reiniciar servicios
docker-compose restart
```

### Problema 2: Error al Crear Preferencia

**Sintomas:**
- Error 500 en backend
- "Error al crear preferencia de pago"

**Solucion:**
```bash
# Verificar credenciales de MercadoPago
cat backend/.env | grep MERCADOPAGO

# Verificar que sean credenciales TEST
# Deben empezar con "TEST-"

# Ver logs del backend
docker logs capygaming-backend

# Verificar estructura de request
# En consola del navegador, revisar el payload enviado
```

### Problema 3: Tablas de BD No Existen

**Sintomas:**
- Error: "relation orden_pago does not exist"

**Solucion:**
```bash
# Crear tablas manualmente
docker exec -i capygaming-db psql -U postgres -d capygaming < backend/bd/mercadopago-tables.sql

# Verificar
docker exec -it capygaming-db psql -U postgres -d capygaming -c "\dt"
```

### Problema 4: Webhook No Llega

**Sintomas:**
- Pago completado pero orden sigue en "pending"
- No hay registros en tabla webhook_evento

**Solucion:**
```bash
# Verificar que ngrok este corriendo
curl https://[tu-ngrok-url]/api/health

# Verificar configuracion en MercadoPago
# Panel > Webhooks > Ver configuracion

# Testear webhook manualmente
curl -X POST https://[tu-ngrok-url]/api/webhooks/webhook \
  -H "Content-Type: application/json" \
  -d '{
    "type": "payment",
    "data": { "id": "123456789" }
  }'

# Ver logs
docker logs -f capygaming-backend
```

### Problema 5: Datos Incorrectos entre Frontend y Backend

**Sintomas:**
- Error 400 Bad Request
- "Se requiere al menos un item"
- Campos undefined

**Solucion:**
```javascript
// En frontend, agregar logs detallados
console.log('Order Data:', JSON.stringify(orderData, null, 2));

// Verificar mapeo de campos:
// Frontend -> Backend
// item.id -> item.id (OK)
// item.nombre -> item.title (MAPEAR)
// item.precio -> item.unit_price (MAPEAR)
// item.quantity -> item.quantity (OK)

// Verificar en usePayment.js que el mapeo sea correcto
```

### Problema 6: Tests Automatizados Fallan

**Sintomas:**
- Tests que deberian pasar, fallan
- Connection refused
- Timeout errors

**Solucion:**
```bash
# Verificar que backend este corriendo
curl http://localhost:3001/api/health

# Verificar puerto correcto en scripts
cat testing/scripts/test-mercadopago-endpoints.js | grep BASE_URL

# Agregar timeouts mas largos
# En axios config:
axios.defaults.timeout = 10000;

# Ejecutar tests uno por uno para aislar problema
```

---

## CONTACTO Y COORDINACION

### Comunicacion del Equipo

**Daily Standup (Recomendado):**
- Cada developer reporta:
  - Que hizo ayer
  - Que va a hacer hoy
  - Bloqueantes que tiene

**Channels de Comunicacion:**
- Git commits (estado del codigo)
- Pull Requests (code review)
- Issues (reportar problemas)
- Reuniones (coordinacion compleja)

### Coordinacion de Integracion

**Developer 1 notifica a Developer 2 cuando:**
- Backend este completamente implementado
- Contratos de API cambien
- Haya que actualizar credenciales
- Webhooks esten configurados

**Developer 2 notifica a Developer 1 cuando:**
- Necesite cambios en contrato de API
- Encuentre bugs en backend
- Este listo para testing de integracion
- Necesite ayuda con debugging

**Developer 3 coordina con ambos cuando:**
- Va a ejecutar tests que impacten BD
- Encuentre bugs o inconsistencias
- Necesite crear nuevos tests
- Tenga resultados de testing listos

---

## SIGUIENTE PASO: MERGE A MAIN

Una vez completada toda la integracion y testing:

1. **Code Review:**
   - Developer 1 revisa cambios de Developer 2
   - Developer 2 revisa cambios de Developer 1
   - Developer 3 valida que todo funcione

2. **Pull Request:**
   - Crear PR de `feature/CAPY-MP-001-mercadopago-integration` a `main`
   - Incluir resumen de cambios
   - Adjuntar resultados de testing
   - Solicitar aprobacion del equipo

3. **Merge:**
   - Una vez aprobado, hacer merge
   - Eliminar branch de feature
   - Celebrar

4. **Deploy:**
   - Seguir proceso de deploy a produccion
   - Configurar webhooks en ambiente de produccion
   - Cambiar credenciales TEST por PROD

---

**Documento creado por:** Developer 3 (Testing & Documentation)
**Ultima actualizacion:** 2025-10-23
**Version:** 1.0
**Estado:** Listo para uso
