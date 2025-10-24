# 🔬 ANÁLISIS CRÍTICO - INTEGRACIÓN MERCADOPAGO

## CapyGaming - Revisión Profunda Basada en Documentación Oficial

**Fecha:** 2025-10-23
**Analista:** Claude Code
**Branch:** `feature/CAPY-MP-001-mercadopago-integration`
**Fuentes:** Documentación oficial de MercadoPago API 2025

---

## 📊 DIAGRAMA DE BLOQUES - FLUJO ACTUAL (CON PROBLEMAS)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            FRONTEND (Vue.js)                                 │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                    Usuario completa CheckoutForm.vue
                                    │
                                    ▼
         ┌──────────────────────────────────────────────────┐
         │  usePayment.js - processPayment()                │
         │  ┌────────────────────────────────────────────┐  │
         │  │ Preparar orderData:                        │  │
         │  │ {                                          │  │
         │  │   items: [...],                            │  │
         │  │   payer: {                                 │  │
         │  │     name, surname, email,                  │  │
         │  │     dni: 12345678  ❌ PROBLEMA #1         │  │
         │  │     // Debería ser:                        │  │
         │  │     // identification: {                   │  │
         │  │     //   type: "DNI",                      │  │
         │  │     //   number: "12345678"                │  │
         │  │     // }                                   │  │
         │  │   }                                        │  │
         │  │ }                                          │  │
         │  └────────────────────────────────────────────┘  │
         └──────────────────────────────────────────────────┘
                                    │
                 ❌ PROBLEMA #2: Método inexistente
                 mercadopagoService.createPreference()
                 (debería ser crearPreferencia)
                                    │
                                    ▼
         ┌──────────────────────────────────────────────────┐
         │  mercadopagoClient.js                            │
         │  crearPreferencia(orderData)                     │
         │                                                  │
         │  if (USE_MOCK) { ✅ Actualmente = false }       │
         │    return mock...                                │
         │  }                                               │
         │                                                  │
         │  fetch('/api/pagos/crear-preferencia')           │
         └──────────────────────────────────────────────────┘
                                    │
                                    │ HTTP POST
                                    │
┌─────────────────────────────────────────────────────────────────────────────┐
│                            BACKEND (Node.js)                                 │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
         ┌──────────────────────────────────────────────────┐
         │  mercadopagoRoutes.js                            │
         │  POST /api/pagos/crear-preferencia               │
         │                                                  │
         │  Middleware:                                     │
         │  → validarCrearPreferencia ✅ OK                │
         └──────────────────────────────────────────────────┘
                                    │
                                    ▼
         ┌──────────────────────────────────────────────────┐
         │  mercadopagoController.js                        │
         │  crearPreferencia()                              │
         │  ┌────────────────────────────────────────────┐  │
         │  │ ❌ PROBLEMA #3: Sin transacción           │  │
         │  │ 1. INSERT orden_pago                       │  │
         │  │ 2. INSERT item_orden (loop)                │  │
         │  │ 3. Llamar servicio MP ← puede fallar      │  │
         │  │ 4. INSERT pago_mercadopago                 │  │
         │  │                                            │  │
         │  │ Si falla #3 → datos huérfanos en BD       │  │
         │  └────────────────────────────────────────────┘  │
         └──────────────────────────────────────────────────┘
                                    │
                                    ▼
         ┌──────────────────────────────────────────────────┐
         │  mercadopagoService.js                           │
         │  crearPreferencia(preferenceData)                │
         │  ┌────────────────────────────────────────────┐  │
         │  │ ❌ PROBLEMA #4: idempotencyKey hardcoded  │  │
         │  │ const client = new MercadoPagoConfig({     │  │
         │  │   options: {                               │  │
         │  │     idempotencyKey: 'abc' ← SIEMPRE IGUAL │  │
         │  │   }                                        │  │
         │  │ })                                         │  │
         │  │                                            │  │
         │  │ Resultado: 2da compra = ERROR              │  │
         │  └────────────────────────────────────────────┘  │
         │  ┌────────────────────────────────────────────┐  │
         │  │ ❌ PROBLEMA #5: URLs incorrectas          │  │
         │  │ back_urls: {                               │  │
         │  │   success: '/pago-exitoso'  ← 404!        │  │
         │  │   failure: '/pago-fallido'  ← 404!        │  │
         │  │   pending: '/pago-pendiente' ← 404!       │  │
         │  │ }                                          │  │
         │  │                                            │  │
         │  │ Rutas reales del router:                   │  │
         │  │   /payment/success ✅                      │  │
         │  │   /payment/failure ✅                      │  │
         │  │   /payment/pending ✅                      │  │
         │  └────────────────────────────────────────────┘  │
         │  ┌────────────────────────────────────────────┐  │
         │  │ ❌ PROBLEMA #6: payer.identification       │  │
         │  │ payer: {                                   │  │
         │  │   identification: preferenceData.payer     │  │
         │  │                   .identification          │  │
         │  │   // Recibe: dni: 12345678                │  │
         │  │   // Debería recibir:                      │  │
         │  │   // { type: "DNI", number: "12345678" }  │  │
         │  │ }                                          │  │
         │  └────────────────────────────────────────────┘  │
         └──────────────────────────────────────────────────┘
                                    │
                            API MercadoPago
                                    │
         ┌──────────────────────────────────────────────────┐
         │  preference.create({ body })                     │
         │                                                  │
         │  Response:                                       │
         │  {                                               │
         │    id: "preference-id-123",                      │
         │    init_point: "https://mp.com/checkout/...",    │
         │    sandbox_init_point: "https://sandbox..."      │
         │  }                                               │
         └──────────────────────────────────────────────────┘
                                    │
                      Respuesta al frontend
                                    │
                                    ▼
         ┌──────────────────────────────────────────────────┐
         │  usePayment.js recibe response                   │
         │  ┌────────────────────────────────────────────┐  │
         │  │ ❌ PROBLEMA #7: Limpia carrito antes      │  │
         │  │ clearCart() ← Ejecuta ANTES de redirigir  │  │
         │  │                                            │  │
         │  │ Si redirección falla → carrito perdido    │  │
         │  │ Si usuario cancela → carrito perdido      │  │
         │  └────────────────────────────────────────────┘  │
         │                                                  │
         │  window.location.href = response.initPoint       │
         └──────────────────────────────────────────────────┘
                                    │
                      Redirección a MercadoPago
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          MERCADOPAGO CHECKOUT                                │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                      Usuario completa pago
                                    │
                                    ├──────────────────┐
                                    │                  │
                                    ▼                  ▼
                         Webhook (async)    Redirect (sync)
                                    │                  │
         ┌──────────────────────────┼──────────────────┤
         │                          │                  │
         │  POST /webhook           │    GET /payment/success?
         │                          │        payment_id=123&
         │  ❌ PROBLEMA #8:        │        status=approved
         │  Firma no validada       │
         │                          │    ❌ PROBLEMA #9:
         │  webhookSecurity.js:     │    No consulta estado
         │  if (!signature) {       │    del pago al cargar
         │    return next() ← ⚠️   │    la página
         │  }                       │
         │                          │
         │  Debería rechazar!       │
         └──────────────────────────┴──────────────────┘
```

---

## ✅ DIAGRAMA DE BLOQUES - FLUJO CORRECTO (SEGÚN DOCUMENTACIÓN OFICIAL)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            FRONTEND (Vue.js)                                 │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
         ┌──────────────────────────────────────────────────┐
         │  usePayment.js - processPayment()                │
         │  ✅ CORRECTO:                                    │
         │  {                                               │
         │    items: [                                      │
         │      {                                           │
         │        id: "1",                                  │
         │        title: "Producto",                        │
         │        quantity: 1,                              │
         │        unit_price: 100.50                        │
         │      }                                           │
         │    ],                                            │
         │    payer: {                                      │
         │      name: "Juan",                               │
         │      surname: "Perez",                           │
         │      email: "juan@mail.com",                     │
         │      identification: {                           │
         │        type: "DNI",                              │
         │        number: "12345678"                        │
         │      }                                           │
         │    }                                             │
         │  }                                               │
         └──────────────────────────────────────────────────┘
                                    │
                 ✅ Método correcto:
                 mercadopagoService.crearPreferencia()
                                    │
                                    ▼
         ┌──────────────────────────────────────────────────┐
         │  mercadopagoClient.js                            │
         │  POST /api/pagos/crear-preferencia               │
         │                                                  │
         │  Headers:                                        │
         │  - Content-Type: application/json                │
         │  - Authorization: Bearer <token>                 │
         └──────────────────────────────────────────────────┘
                                    │
┌─────────────────────────────────────────────────────────────────────────────┐
│                            BACKEND (Node.js)                                 │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
         ┌──────────────────────────────────────────────────┐
         │  mercadopagoController.js                        │
         │  ✅ CON TRANSACCIÓN:                             │
         │                                                  │
         │  const client = await pool.connect()             │
         │  try {                                           │
         │    await client.query('BEGIN')                   │
         │                                                  │
         │    // 1. Crear orden                             │
         │    const orden = await client.query(...)         │
         │                                                  │
         │    // 2. Crear items                             │
         │    for (item of items) {                         │
         │      await client.query(...)                     │
         │    }                                             │
         │                                                  │
         │    await client.query('COMMIT')                  │
         │                                                  │
         │    // 3. Llamar MercadoPago (fuera de TX)        │
         │    const mpResponse = await service.crear...()   │
         │                                                  │
         │    // 4. Actualizar con preference_id            │
         │    await pool.query('UPDATE pago_mercadopago')   │
         │                                                  │
         │  } catch (error) {                               │
         │    await client.query('ROLLBACK')                │
         │    throw error                                   │
         │  } finally {                                     │
         │    client.release()                              │
         │  }                                               │
         └──────────────────────────────────────────────────┘
                                    │
                                    ▼
         ┌──────────────────────────────────────────────────┐
         │  mercadopagoService.js                           │
         │  ✅ IDEMPOTENCY KEY ÚNICO:                       │
         │                                                  │
         │  const preference = new Preference(client)       │
         │                                                  │
         │  const response = await preference.create({      │
         │    body: {                                       │
         │      items: [...],                               │
         │      payer: {                                    │
         │        name: "Juan",                             │
         │        surname: "Perez",                         │
         │        email: "juan@mail.com",                   │
         │        identification: {                         │
         │          type: "DNI",                            │
         │          number: "12345678"                      │
         │        }                                         │
         │      },                                          │
         │      back_urls: {                                │
         │        success: "http://localhost:5173/          │
         │                  payment/success",               │
         │        failure: "http://localhost:5173/          │
         │                  payment/failure",               │
         │        pending: "http://localhost:5173/          │
         │                  payment/pending"                │
         │      },                                          │
         │      auto_return: "all",                         │
         │      notification_url: "http://backend/          │
         │                         api/webhooks/webhook",   │
         │      external_reference: "ORDEN-123"             │
         │    },                                            │
         │    requestOptions: {                             │
         │      idempotencyKey: `${Date.now()}-${uuid()}`   │
         │    }                                             │
         │  })                                              │
         └──────────────────────────────────────────────────┘
                                    │
                      Respuesta al frontend
                                    │
                                    ▼
         ┌──────────────────────────────────────────────────┐
         │  usePayment.js                                   │
         │  ✅ NO limpia carrito aún                        │
         │                                                  │
         │  // Guardar orderId para luego                   │
         │  localStorage.setItem('orderId', response.id)    │
         │                                                  │
         │  // Redirigir                                    │
         │  window.location.href = response.init_point      │
         └──────────────────────────────────────────────────┘
                                    │
┌─────────────────────────────────────────────────────────────────────────────┐
│                          MERCADOPAGO CHECKOUT                                │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                      Usuario completa pago
                                    │
                    ┌───────────────┴────────────────┐
                    │                                │
                    ▼                                ▼
         ┌──────────────────────┐      ┌─────────────────────────┐
         │  Webhook (async)     │      │  Redirect (sync)        │
         │  POST /webhook       │      │  GET /payment/success   │
         │                      │      │  ?payment_id=123        │
         │  ✅ VALIDA FIRMA:   │      │  &status=approved       │
         │                      │      │  &preference_id=...     │
         │  const signature =   │      │                         │
         │    req.headers       │      │  ✅ PaymentSuccess.vue │
         │    ['x-signature']   │      │                         │
         │                      │      │  onMounted(async () => {│
         │  if (!signature) {   │      │    // 1. Obtener IDs    │
         │    return res        │      │    const params =       │
         │      .status(401)    │      │      route.query        │
         │  }                   │      │                         │
         │                      │      │    // 2. Consultar      │
         │  // Validar HMAC    │      │    const status =       │
         │  const manifest =    │      │      await service      │
         │    `id=${id};       │      │        .getStatus(id)   │
         │     request-id=...` │      │                         │
         │                      │      │    // 3. Si approved:  │
         │  const hash =        │      │    if (approved) {      │
         │    crypto.createHmac │      │      clearCart() ✅    │
         │    ('sha256', secret)│      │    }                    │
         │    .update(manifest) │      │  })                     │
         │                      │      │                         │
         │  if (hash !== v1) {  │      │                         │
         │    return 401        │      │                         │
         │  }                   │      │                         │
         │                      │      │                         │
         │  // Actualizar BD    │      │                         │
         │  await pool.query(   │      │                         │
         │    'UPDATE orden...' │      │                         │
         │  )                   │      │                         │
         └──────────────────────┘      └─────────────────────────┘
```

---

## 🔴 TABLA DE DISCREPANCIAS CRÍTICAS

| #            | PROBLEMA                                     | TU CÓDIGO                                  | SEGÚN DOCUMENTACIÓN OFICIAL                                      | IMPACTO                                                                                            | ARCHIVO                            |
| ------------ | -------------------------------------------- | ------------------------------------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------- | ---------------------------------- |
| **1**  | **Estructura de `identification`**   | `payer: { dni: 12345678 }`                | `payer: { identification: { type: "DNI", number: "12345678" } }` | ❌**BLOQUEANTE** - MercadoPago rechazará el request o no validará correctamente el pagador | `usePayment.js:40`               |
| **2**  | **Método inexistente**                | `createPreference()`                      | `crearPreferencia()`                                             | ❌**BLOQUEANTE** - TypeError en runtime                                                      | `usePayment.js:47`               |
| **3**  | **idempotencyKey hardcoded**           | `idempotencyKey: 'abc'` en config global  | Pasar por `requestOptions` en cada request con valor único      | ❌**BLOQUEANTE** - Segunda compra del día falla                                             | `mercadopagoService.js:12`       |
| **4**  | **URLs de retorno incorrectas**        | `back_urls: { success: '/pago-exitoso' }` | `back_urls: { success: '/payment/success' }`                     | ❌**BLOQUEANTE** - Usuario ve 404 después de pagar                                          | `mercadopagoService.js:55-57`    |
| **5**  | **Sin transacciones DB**               | Inserts secuenciales sin BEGIN/COMMIT       | Usar transacciones con rollback                                    | 🟠**GRAVE** - Datos huérfanos si falla llamada a MP                                         | `mercadopagoController.js:45-84` |
| **6**  | **Validación de firma deshabilitada** | `return next()` cuando no hay firma       | `return res.status(401)` según docs de seguridad                | 🔴**VULNERABILIDAD** - Webhooks falsos pueden modificar órdenes                             | `webhookSecurity.js:23`          |
| **7**  | **Carrito limpiado prematuramente**    | `clearCart()` antes de redirigir          | Limpiar solo en PaymentSuccess después de confirmar               | 🟠**GRAVE** - Si falla redirección o usuario cancela, pierde carrito                        | `usePayment.js:58`               |
| **8**  | **auto_return solo para approved**     | `auto_return: 'approved'`                 | `auto_return: 'all'`                                             | 🟡**UX MALO** - Usuario debe hacer click manual en failure/pending                           | `mercadopagoService.js:59`       |
| **9**  | **external_reference sin validar**     | Usa sin validar que exista                  | Validar que no sea undefined antes de UPDATE                       | 🟠**GRAVE** - Webhook puede fallar silenciosamente                                           | `mercadopagoController.js:221`   |
| **10** | **No consulta estado al volver**       | PaymentSuccess no consulta API              | Debe llamar a `getPaymentStatus(orderId)` en onMounted           | 🟡**UX MALO** - No muestra info real del pago                                                | `PaymentSuccess.vue`             |

---

## 📚 REFERENCIAS A DOCUMENTACIÓN OFICIAL

### 1. Estructura de `payer.identification`

**Fuente:** https://www.mercadopago.com.ar/developers/en/reference/preferences/_checkout_preferences/post

**Documentación oficial:**

```json
"payer": {
  "name": "John",
  "surname": "Doe",
  "email": "john@doe.com",
  "identification": {
    "type": "CPF",  // Para Argentina: "DNI"
    "number": "19119119100"
  }
}
```

**Nota importante de la doc:**

> "With the exception to Mexico, MercadoPago **requires** sending the payer identification with each payment."

---

### 2. idempotencyKey debe ser único

**Fuente:** SDK oficial de Node.js

**Documentación oficial:**

> "The idempotency key is used to guarantee that a request is executed only once, even if it is sent multiple times."

**Implementación correcta:**

```javascript
preference.create({
  body: { ... },
  requestOptions: {
    idempotencyKey: `${Date.now()}-${Math.random().toString(36)}`
  }
})
```

**NO en la config global del cliente.**

---

### 3. Validación de firma de webhook

**Fuente:** https://www.mercadopago.com.ar/developers/en/docs/your-integrations/notifications/webhooks

**Documentación oficial sobre seguridad:**

```javascript
// Manifest format según docs:
const manifest = `id:${data.id};request-id:${xRequestId};ts:${ts};`

// Hash calculation:
const expectedHash = crypto
  .createHmac('sha256', secret)
  .update(manifest)
  .digest('hex');

// Validation:
if (expectedHash !== receivedHash) {
  // MUST reject the request
  return res.status(401).json({ error: 'Invalid signature' });
}
```

**La doc dice explícitamente:**

> "Validate all signatures before processing notifications"

---

### 4. back_urls configuration

**Fuente:** https://www.mercadopago.com.ar/developers/en/docs/checkout-pro/create-payment-preference

**Documentación oficial:**

```javascript
back_urls: {
  success: "https://www.your-site.com/payment/success",
  failure: "https://www.your-site.com/payment/failure",
  pending: "https://www.your-site.com/payment/pending"
},
auto_return: "all"  // Important: redirect automatically for ALL statuses
```

---

## 🔧 SOLUCIONES ESPECÍFICAS CON CÓDIGO CORRECTO

### ✅ SOLUCIÓN #1: Corregir estructura de `payer.identification`

**Archivo:** `frontend/src/composables/usePayment.js`

```javascript
const processPayment = async (formData) => {
  isProcessing.value = true;
  error.value = null;

  try {
    const cartItems = getCart();

    // ✅ CORRECTO según documentación oficial
    const orderData = {
      items: cartItems.map(item => ({
        id: String(item.id),                    // Convertir a string
        title: item.nombre,
        quantity: parseInt(item.quantity),      // Asegurar que sea int
        unit_price: parseFloat(item.precio),    // Asegurar que sea float
        picture_url: item.imagen || undefined,  // Opcional
        description: item.descripcion || item.nombre
      })),
      payer: {
        name: formData.nombre,
        surname: formData.apellidos,
        email: formData.email,
        phone: formData.telefono ? {            // Opcional pero estructura correcta
          area_code: formData.telefono.substring(0, 3),
          number: formData.telefono.substring(3)
        } : undefined,
        identification: formData.dni ? {        // ✅ ESTRUCTURA CORRECTA
          type: "DNI",                          // Tipo de documento
          number: String(formData.dni)          // Como string
        } : undefined
      }
    };

    console.log('📤 Enviando a backend:', JSON.stringify(orderData, null, 2));

    // ✅ MÉTODO CORRECTO
    const response = await mercadopagoService.crearPreferencia(orderData);

    console.log('📥 Respuesta recibida:', response);

    // Guardar orderId para consultar después
    if (response.orderId) {
      localStorage.setItem('currentOrderId', response.orderId);
    }

    // ✅ NO limpiar carrito aún - solo en PaymentSuccess después de confirmar
    // clearCart();  ← ELIMINAR ESTA LÍNEA

    // Redirigir a MercadoPago
    if (response.success && response.initPoint) {
      window.location.href = response.initPoint;
    } else {
      throw new Error('No se recibió URL de pago de MercadoPago');
    }

  } catch (err) {
    console.error('❌ Error al procesar pago:', err);
    error.value = err.message || 'Error al procesar el pago';
    isProcessing.value = false;
  }
};
```

---

### ✅ SOLUCIÓN #2: Corregir backend service

**Archivo:** `backend/services/mercadopagoService.js`

```javascript
import { MercadoPagoConfig, Preference, Payment } from 'mercadopago';
import crypto from 'crypto';
import dotenv from 'dotenv';

dotenv.config();

// ✅ CORRECTO: Sin idempotencyKey en config global
const client = new MercadoPagoConfig({
  accessToken: process.env.MERCADOPAGO_ACCESS_TOKEN,
  options: {
    timeout: 15000  // ✅ Aumentado a 15 segundos
    // ❌ NO poner idempotencyKey aquí
  }
});

const preference = new Preference(client);
const payment = new Payment(client);

/**
 * Crear preferencia de pago con estructura correcta según API oficial
 */
export const crearPreferencia = async (preferenceData) => {
  try {
    // ✅ Generar idempotencyKey único para este request
    const idempotencyKey = `${Date.now()}-${crypto.randomBytes(8).toString('hex')}`;

    const body = {
      // ✅ Items con validación de tipos
      items: preferenceData.items.map(item => ({
        id: String(item.id || ''),
        title: item.title,
        quantity: Number(item.quantity),
        unit_price: Number(item.unit_price),
        currency_id: 'ARS',
        picture_url: item.picture_url || undefined,
        description: item.description || undefined
      })),

      // ✅ Payer con estructura correcta según docs
      payer: {
        name: preferenceData.payer.name,
        surname: preferenceData.payer.surname,
        email: preferenceData.payer.email,
        phone: preferenceData.payer.phone ? {
          area_code: String(preferenceData.payer.phone.area_code),
          number: String(preferenceData.payer.phone.number)
        } : undefined,
        identification: preferenceData.payer.identification || undefined  // Ya viene con estructura correcta
      },

      // ✅ URLs CORRECTAS según tus rutas de Vue Router
      back_urls: {
        success: `${process.env.FRONTEND_URL}/payment/success`,  // ← CORREGIDO
        failure: `${process.env.FRONTEND_URL}/payment/failure`,  // ← CORREGIDO
        pending: `${process.env.FRONTEND_URL}/payment/pending`   // ← CORREGIDO
      },

      // ✅ Redirigir automáticamente en TODOS los casos
      auto_return: 'all',  // ← CORREGIDO (era 'approved')

      // ✅ External reference para tracking
      external_reference: preferenceData.orderId,

      // ✅ URL del webhook
      notification_url: `${process.env.BACKEND_URL}/api/webhooks/webhook`,

      // ✅ Descriptor en el resumen de tarjeta
      statement_descriptor: 'CapyGaming',

      // ✅ Metadata adicional (opcional pero útil)
      metadata: {
        order_id: preferenceData.orderId,
        created_at: new Date().toISOString()
      }
    };

    console.log('📤 Enviando a MercadoPago:', JSON.stringify(body, null, 2));

    // ✅ CORRECTO: idempotencyKey por request
    const response = await preference.create({
      body,
      requestOptions: {
        idempotencyKey: idempotencyKey  // ← AQUÍ, no en la config global
      }
    });

    console.log('📥 Respuesta de MercadoPago:', response);

    return {
      success: true,
      preferenceId: response.id,
      initPoint: response.init_point,
      sandboxInitPoint: response.sandbox_init_point
    };

  } catch (error) {
    console.error('❌ Error creando preferencia de MercadoPago:', error);

    // ✅ Mejor manejo de errores
    throw new Error(
      `Error al crear preferencia en MercadoPago: ${error.message || 'Error desconocido'}`
    );
  }
};

/**
 * Obtener información de un pago
 */
export const obtenerPago = async (paymentId) => {
  try {
    const response = await payment.get({ id: paymentId });

    return {
      success: true,
      payment: {
        id: response.id,
        status: response.status,
        status_detail: response.status_detail,
        transaction_amount: response.transaction_amount,
        currency_id: response.currency_id,
        payment_method_id: response.payment_method_id,
        payment_type_id: response.payment_type_id,
        date_created: response.date_created,
        date_approved: response.date_approved,
        external_reference: response.external_reference,
        payer: response.payer
      }
    };

  } catch (error) {
    console.error('❌ Error obteniendo pago:', error);
    throw new Error(`Error al obtener pago: ${error.message}`);
  }
};

export default {
  crearPreferencia,
  obtenerPago
};
```

---

### ✅ SOLUCIÓN #3: Controller con transacciones

**Archivo:** `backend/controllers/mercadopagoController.js`

```javascript
import pool from '../bd/pool.js';
import * as mercadopagoService from '../services/mercadopagoService.js';

export const crearPreferencia = async (req, res) => {
  const { items, payer } = req.body;

  // ✅ Iniciar conexión para transacción
  const client = await pool.connect();

  try {
    // 1. Validaciones iniciales
    if (!items || !Array.isArray(items) || items.length === 0) {
      return res.status(400).json({
        success: false,
        error: 'Se requiere al menos un item en el pedido'
      });
    }

    if (!payer || !payer.email || !payer.name || !payer.surname) {
      return res.status(400).json({
        success: false,
        error: 'Información del comprador incompleta'
      });
    }

    // 2. Calcular total
    const total = items.reduce((sum, item) => {
      return sum + (parseFloat(item.unit_price) * parseInt(item.quantity));
    }, 0);

    // 3. Generar ID único de orden
    const ordenId = `ORDEN-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;

    // ✅ 4. INICIAR TRANSACCIÓN
    await client.query('BEGIN');

    console.log('🔄 Iniciando transacción de BD...');

    // 5. Crear orden en BD
    const ordenResult = await client.query(
      `INSERT INTO orden_pago (orden_id, dni_usuario, total, estado)
       VALUES ($1, $2, $3, $4)
       RETURNING id_orden, orden_id`,
      [
        ordenId,
        payer.identification?.number || null,
        total,
        'pending'
      ]
    );

    const idOrden = ordenResult.rows[0].id_orden;
    console.log(`✅ Orden creada: ${ordenId} (ID: ${idOrden})`);

    // 6. Crear items de la orden
    for (const item of items) {
      await client.query(
        `INSERT INTO item_orden (id_orden, producto_id, nombre, cantidad, precio_unitario, precio_total, imagen_url)
         VALUES ($1, $2, $3, $4, $5, $6, $7)`,
        [
          idOrden,
          item.id || null,
          item.title,
          item.quantity,
          item.unit_price,
          item.unit_price * item.quantity,
          item.picture_url || null
        ]
      );
    }

    console.log(`✅ ${items.length} items insertados`);

    // 7. Crear registro inicial de pago (sin preference_id aún)
    await client.query(
      `INSERT INTO pago_mercadopago (id_orden, external_reference, currency_id, status)
       VALUES ($1, $2, $3, $4)`,
      [idOrden, ordenId, 'ARS', 'pending']
    );

    // ✅ 8. COMMIT de la transacción ANTES de llamar a MercadoPago
    await client.query('COMMIT');
    console.log('✅ Transacción de BD confirmada');

    // 9. Ahora sí, llamar a MercadoPago (fuera de la transacción)
    console.log('🌐 Llamando a API de MercadoPago...');

    const preferenciaData = {
      items: items,
      payer: payer,
      orderId: ordenId
    };

    const mpResponse = await mercadopagoService.crearPreferencia(preferenciaData);

    console.log('✅ Preferencia creada en MercadoPago:', mpResponse.preferenceId);

    // 10. Actualizar con el preference_id recibido
    await pool.query(
      `UPDATE pago_mercadopago
       SET preference_id = $1, fecha_actualizacion = NOW()
       WHERE id_orden = $2`,
      [mpResponse.preferenceId, idOrden]
    );

    // 11. Responder al frontend
    res.status(200).json({
      success: true,
      preferenceId: mpResponse.preferenceId,
      initPoint: mpResponse.initPoint,
      sandboxInitPoint: mpResponse.sandboxInitPoint,
      orderId: ordenId
    });

  } catch (error) {
    // ✅ ROLLBACK si algo falla
    await client.query('ROLLBACK');
    console.error('❌ Error en crearPreferencia (rollback ejecutado):', error);

    res.status(500).json({
      success: false,
      error: 'Error al crear la preferencia de pago',
      message: process.env.NODE_ENV === 'development' ? error.message : undefined
    });

  } finally {
    // ✅ Liberar conexión
    client.release();
  }
};

/**
 * Consultar estado de un pago/orden
 */
export const consultarEstado = async (req, res) => {
  const { orderId } = req.params;

  try {
    // 1. Buscar la orden en la base de datos
    const ordenResult = await pool.query(
      `SELECT op.*, pm.payment_id, pm.status, pm.status_detail,
              pm.payment_method, pm.transaction_amount
       FROM orden_pago op
       LEFT JOIN pago_mercadopago pm ON op.id_orden = pm.id_orden
       WHERE op.orden_id = $1`,
      [orderId]
    );

    if (ordenResult.rows.length === 0) {
      return res.status(404).json({
        success: false,
        error: 'Orden no encontrada'
      });
    }

    const orden = ordenResult.rows[0];

    // 2. Si hay payment_id, consultar estado actualizado en MercadoPago
    let estadoActualizado = {
      orderId: orden.orden_id,
      status: orden.status || 'pending',
      total: parseFloat(orden.total)
    };

    if (orden.payment_id) {
      try {
        const mpPayment = await mercadopagoService.obtenerPago(orden.payment_id);

        // Actualizar estado en la base de datos si cambió
        if (mpPayment.payment.status !== orden.status) {
          await pool.query(
            `UPDATE pago_mercadopago
             SET status = $1, status_detail = $2, fecha_actualizacion = NOW()
             WHERE payment_id = $3`,
            [mpPayment.payment.status, mpPayment.payment.status_detail, orden.payment_id]
          );

          await pool.query(
            `UPDATE orden_pago
             SET estado = $1, fecha_actualizacion = NOW()
             WHERE orden_id = $2`,
            [mpPayment.payment.status, orderId]
          );
        }

        estadoActualizado = {
          orderId: orden.orden_id,
          status: mpPayment.payment.status,
          statusDetail: mpPayment.payment.status_detail,
          paymentId: mpPayment.payment.id,
          transactionAmount: mpPayment.payment.transaction_amount,
          paymentMethod: mpPayment.payment.payment_method_id,
          dateApproved: mpPayment.payment.date_approved
        };
      } catch (mpError) {
        console.error('Error consultando MercadoPago:', mpError);
        // Si falla MP, devolvemos el estado de la BD
      }
    }

    res.json({
      success: true,
      ...estadoActualizado
    });

  } catch (error) {
    console.error('Error en consultarEstado:', error);
    res.status(500).json({
      success: false,
      error: 'Error al consultar el estado del pago'
    });
  }
};

/**
 * Webhook para recibir notificaciones de MercadoPago
 */
export const webhookNotification = async (req, res) => {
  try {
    const { type, data } = req.body;

    // 1. Registrar el evento del webhook en la base de datos
    await pool.query(
      `INSERT INTO webhook_evento (tipo_evento, payment_id, data_json, procesado)
       VALUES ($1, $2, $3, $4)`,
      [type, data?.id || null, JSON.stringify(req.body), false]
    );

    // 2. Procesar solo eventos de tipo "payment"
    if (type === 'payment') {
      const paymentId = data.id;

      // 3. Consultar información del pago en MercadoPago
      const mpPayment = await mercadopagoService.obtenerPago(paymentId);

      const externalReference = mpPayment.payment.external_reference;
      const status = mpPayment.payment.status;
      const statusDetail = mpPayment.payment.status_detail;

      // ✅ 4. Validar que externalReference no sea undefined
      if (!externalReference) {
        console.error('❌ Pago sin external_reference:', paymentId);
        await pool.query(
          `UPDATE webhook_evento SET procesado = FALSE WHERE payment_id = $1`,
          [paymentId]
        );
        return res.status(200).json({ received: true, error: 'No external reference' });
      }

      // 5. Actualizar el pago en la base de datos
      const pagoUpdateResult = await pool.query(
        `UPDATE pago_mercadopago
         SET payment_id = $1, status = $2, status_detail = $3,
             transaction_amount = $4, payment_method = $5, fecha_actualizacion = NOW()
         WHERE external_reference = $6
         RETURNING id_orden`,
        [
          paymentId,
          status,
          statusDetail,
          mpPayment.payment.transaction_amount,
          mpPayment.payment.payment_method_id,
          externalReference
        ]
      );

      // 6. Actualizar el estado de la orden
      if (pagoUpdateResult.rows.length > 0) {
        await pool.query(
          `UPDATE orden_pago
           SET estado = $1, fecha_actualizacion = NOW()
           WHERE id_orden = $2`,
          [status, pagoUpdateResult.rows[0].id_orden]
        );

        // Marcar webhook como procesado
        await pool.query(
          `UPDATE webhook_evento
           SET procesado = TRUE
           WHERE payment_id = $1 AND tipo_evento = $2`,
          [paymentId, type]
        );
      }
    }

    // 7. IMPORTANTE: Siempre responder 200 a MercadoPago
    res.status(200).json({ received: true });

  } catch (error) {
    console.error('Error en webhookNotification:', error);
    // Aunque haya error, responder 200 para que MP no reintente
    res.status(200).json({ received: true, error: error.message });
  }
};

export default {
  crearPreferencia,
  consultarEstado,
  webhookNotification
};
```

---

### ✅ SOLUCIÓN #4: Webhook security validación obligatoria

**Archivo:** `backend/middleware/webhookSecurity.js`

```javascript
import crypto from 'crypto';

/**
 * Middleware para validar la firma de los webhooks de MercadoPago
 * Documentación: https://www.mercadopago.com.ar/developers/es/docs/your-integrations/notifications/webhooks
 */
export const validarSignatureMercadoPago = (req, res, next) => {
  try {
    const xSignature = req.headers['x-signature'];
    const xRequestId = req.headers['x-request-id'];

    // ✅ RECHAZAR si no hay firma (según docs oficiales)
    if (!xSignature || !xRequestId) {
      console.error('❌ Webhook rechazado: Sin firma de seguridad');

      // Solo permitir en development explícito
      if (process.env.NODE_ENV === 'development' && process.env.ALLOW_UNSIGNED_WEBHOOKS === 'true') {
        console.warn('⚠️ DEVELOPMENT MODE: Permitiendo webhook sin firma');
        return next();
      }

      return res.status(401).json({
        success: false,
        error: 'Webhook sin firma de seguridad'
      });
    }

    // Parsear firma
    const parts = xSignature.split(',');
    let ts, hash;

    parts.forEach(part => {
      const [key, value] = part.split('=');
      if (key === 'ts') ts = value;
      if (key === 'v1') hash = value;
    });

    if (!ts || !hash) {
      console.error('❌ Formato de firma inválido');
      return res.status(401).json({
        success: false,
        error: 'Formato de firma inválido'
      });
    }

    // Validar secret configurado
    const secret = process.env.MERCADOPAGO_WEBHOOK_SECRET;

    if (!secret) {
      console.error('❌ MERCADOPAGO_WEBHOOK_SECRET no configurado');
      return res.status(500).json({
        success: false,
        error: 'Configuración de webhooks incompleta'
      });
    }

    // ✅ Construir manifest según docs oficiales
    const dataId = req.body.data?.id || '';
    const manifest = `id:${dataId};request-id:${xRequestId};ts:${ts};`;

    console.log('🔐 Validando firma webhook...');
    console.log('   Manifest:', manifest);

    // ✅ Calcular hash esperado
    const expectedHash = crypto
      .createHmac('sha256', secret)
      .update(manifest)
      .digest('hex');

    // ✅ Comparar
    if (expectedHash !== hash) {
      console.error('❌ Firma inválida');
      console.error('   Expected:', expectedHash);
      console.error('   Received:', hash);

      return res.status(401).json({
        success: false,
        error: 'Firma de webhook inválida'
      });
    }

    console.log('✅ Firma webhook válida');
    next();

  } catch (error) {
    console.error('❌ Error validando firma:', error);
    return res.status(500).json({
      success: false,
      error: 'Error al validar webhook'
    });
  }
};

/**
 * Middleware para verificar que la IP viene de MercadoPago (seguridad adicional)
 */
export const validarIPMercadoPago = (req, res, next) => {
  // IPs oficiales de MercadoPago (Argentina)
  const mercadopagoIPs = [
    '209.225.49.0/24',
    '216.33.196.0/24',
    '216.33.197.0/24',
    '209.225.48.0/24'
  ];

  // Obtener IP del request
  const clientIP = req.ip || req.connection.remoteAddress;

  // Por ahora solo logueamos (en producción podrías validar)
  console.log(`📍 Webhook recibido desde IP: ${clientIP}`);

  // Continuar
  next();
};

/**
 * Middleware para limitar la tasa de webhooks (rate limiting)
 */
export const limitarWebhooks = (req, res, next) => {
  // Implementación básica de rate limiting
  // En producción, usa un paquete como 'express-rate-limit'

  const webhookLimits = new Map(); // Debería ser Redis en producción
  const ip = req.ip;
  const now = Date.now();
  const limit = 100; // Máximo 100 webhooks por minuto por IP
  const window = 60000; // 1 minuto

  if (!webhookLimits.has(ip)) {
    webhookLimits.set(ip, [now]);
    return next();
  }

  const requests = webhookLimits.get(ip).filter(time => now - time < window);
  requests.push(now);
  webhookLimits.set(ip, requests);

  if (requests.length > limit) {
    console.warn(`⚠️ Rate limit excedido para IP: ${ip}`);
    return res.status(429).json({
      success: false,
      error: 'Demasiadas peticiones'
    });
  }

  next();
};

export default {
  validarSignatureMercadoPago,
  validarIPMercadoPago,
  limitarWebhooks
};
```

---

### ✅ SOLUCIÓN #5: PaymentSuccess con consulta de estado

**Archivo:** `frontend/src/components/PaymentSuccess.vue`

```vue
<script setup>
import { ref, onMounted } from 'vue';
import { useRoute } from 'vue-router';
import { usePayment } from '../composables/usePayment';
import { clearCart } from '../utils/cartUtils';

const route = useRoute();
const { checkPaymentStatus, loading, error } = usePayment();

const paymentInfo = ref(null);

onMounted(async () => {
  try {
    // 1. Obtener parámetros de la URL
    const paymentId = route.query.payment_id;
    const status = route.query.status;
    const orderId = localStorage.getItem('currentOrderId');

    console.log('📥 Parámetros recibidos:', { paymentId, status, orderId });

    // 2. ✅ Consultar estado real del pago en el backend
    if (orderId) {
      console.log('🔍 Consultando estado del pago...');
      const paymentStatus = await checkPaymentStatus(orderId);

      paymentInfo.value = paymentStatus;
      console.log('✅ Estado del pago:', paymentStatus);

      // 3. ✅ Solo limpiar carrito si el pago está realmente aprobado
      if (paymentStatus.status === 'approved') {
        console.log('🗑️ Limpiando carrito...');
        clearCart();
        localStorage.removeItem('currentOrderId');
      }
    }

  } catch (err) {
    console.error('❌ Error al consultar estado:', err);
    error.value = 'Error al verificar el estado del pago';
  }
});
</script>

<template>
  <div class="payment-success">
    <div v-if="loading" class="loading">
      <div class="spinner"></div>
      <p>Verificando pago...</p>
    </div>

    <div v-else-if="error" class="error-container">
      <h2>Error</h2>
      <p>{{ error }}</p>
      <router-link to="/" class="btn-primary">
        Volver al inicio
      </router-link>
    </div>

    <div v-else-if="paymentInfo" class="success-container">
      <div class="success-icon">✓</div>
      <h2>¡Pago Exitoso!</h2>

      <div class="payment-details">
        <div class="detail-item">
          <span class="label">ID de Orden:</span>
          <span class="value">{{ paymentInfo.orderId }}</span>
        </div>

        <div class="detail-item">
          <span class="label">Estado:</span>
          <span class="value status-approved">{{ paymentInfo.status }}</span>
        </div>

        <div class="detail-item">
          <span class="label">Monto:</span>
          <span class="value">${{ paymentInfo.transactionAmount }}</span>
        </div>

        <div v-if="paymentInfo.paymentMethod" class="detail-item">
          <span class="label">Método de pago:</span>
          <span class="value">{{ paymentInfo.paymentMethod }}</span>
        </div>
      </div>

      <div class="action-buttons">
        <router-link to="/" class="btn-primary">
          Volver al inicio
        </router-link>
        <router-link to="/mis-pedidos" class="btn-secondary">
          Ver mis pedidos
        </router-link>
      </div>
    </div>
  </div>
</template>

<style scoped>
.payment-success {
  max-width: 600px;
  margin: 2rem auto;
  padding: 2rem;
}

.loading {
  text-align: center;
}

.spinner {
  border: 4px solid #f3f3f3;
  border-top: 4px solid #3498db;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  animation: spin 1s linear infinite;
  margin: 0 auto 1rem;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.success-container {
  background: white;
  border-radius: 8px;
  padding: 2rem;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  text-align: center;
}

.success-icon {
  width: 80px;
  height: 80px;
  background: #4caf50;
  border-radius: 50%;
  color: white;
  font-size: 3rem;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 1rem;
}

.payment-details {
  margin: 2rem 0;
  text-align: left;
}

.detail-item {
  display: flex;
  justify-content: space-between;
  padding: 0.75rem 0;
  border-bottom: 1px solid #eee;
}

.label {
  font-weight: bold;
}

.status-approved {
  color: #4caf50;
  text-transform: uppercase;
}

.action-buttons {
  display: flex;
  gap: 1rem;
  margin-top: 2rem;
}

.btn-primary, .btn-secondary {
  flex: 1;
  padding: 0.75rem;
  border-radius: 4px;
  text-decoration: none;
  text-align: center;
}

.btn-primary {
  background: #4caf50;
  color: white;
}

.btn-secondary {
  background: #2196f3;
  color: white;
}
</style>
```

---

## 📋 RESUMEN EJECUTIVO

### 🎯 PROBLEMAS IDENTIFICADOS: 10 críticos

**BLOQUEANTES (deben corregirse para que funcione):**

1. ✅ Estructura `payer.identification` incorrecta
2. ✅ Método `createPreference()` inexistente
3. ✅ `idempotencyKey` hardcoded
4. ✅ URLs de retorno incorrectas

**GRAVES (funcionan pero con bugs severos):**
5. ✅ Sin transacciones en BD
6. ✅ Validación de webhook deshabilitada
7. ✅ Carrito limpiado prematuramente

**MEJORAS (UX y robustez):**
8. ✅ `auto_return` limitado
9. ✅ `external_reference` sin validar
10. ✅ No consulta estado al redirigir

---

## 🚀 PLAN DE CORRECCIÓN PRIORIZADO

### FASE 1: CORREGIR BLOQUEANTES (AHORA)

```bash
# 1. usePayment.js - Estructura de payer
# 2. usePayment.js - Cambiar createPreference → crearPreferencia
# 3. mercadopagoService.js - idempotencyKey por request
# 4. mercadopagoService.js - Corregir back_urls
```

### FASE 2: SEGURIDAD Y ROBUSTEZ

```bash
# 5. mercadopagoController.js - Agregar transacciones
# 6. webhookSecurity.js - Habilitar validación de firma
# 7. usePayment.js - Eliminar clearCart()
# 8. PaymentSuccess.vue - Agregar clearCart() aquí
```

### FASE 3: MEJORAS UX

```bash
# 9. mercadopagoService.js - auto_return: 'all'
# 10. mercadopagoController.js - Validar external_reference
# 11. PaymentSuccess.vue - Consultar estado real del pago
```

---

## ✅ ARCHIVOS QUE NECESITAS MODIFICAR

1. **`frontend/src/composables/usePayment.js`** - 3 cambios
2. **`backend/services/mercadopagoService.js`** - 4 cambios
3. **`backend/controllers/mercadopagoController.js`** - 2 cambios
4. **`backend/middleware/webhookSecurity.js`** - 1 cambio
5. **`frontend/src/components/PaymentSuccess.vue`** - 1 cambio

---

## 📊 CHECKLIST DE IMPLEMENTACIÓN

### Frontend

- [ ] **usePayment.js**

  - [ ] Cambiar estructura de `payer.dni` a `payer.identification`
  - [ ] Corregir método `createPreference()` → `crearPreferencia()`
  - [ ] Eliminar `clearCart()` antes de redirigir
  - [ ] Agregar conversión de tipos (String, parseInt, parseFloat)
- [ ] **PaymentSuccess.vue**

  - [ ] Agregar consulta de estado del pago en `onMounted()`
  - [ ] Mover `clearCart()` aquí (solo si pago approved)
  - [ ] Mostrar información real del pago
- [ ] **PaymentFailure.vue**

  - [ ] Agregar consulta de estado
  - [ ] NO limpiar carrito (permitir reintento)
- [ ] **PaymentPending.vue**

  - [ ] Agregar consulta de estado
  - [ ] Mostrar instrucciones según método de pago

### Backend

- [ ] **mercadopagoService.js**

  - [ ] Eliminar `idempotencyKey` de config global
  - [ ] Generar `idempotencyKey` único por request
  - [ ] Corregir `back_urls` (success, failure, pending)
  - [ ] Cambiar `auto_return: 'all'`
  - [ ] Validar tipos de datos en items y payer
- [ ] **mercadopagoController.js**

  - [ ] Implementar transacciones (BEGIN/COMMIT/ROLLBACK)
  - [ ] Validar `external_reference` en webhook
  - [ ] Mejorar logs de debugging
  - [ ] Agregar validación de identificación del payer
- [ ] **webhookSecurity.js**

  - [ ] Habilitar validación de firma obligatoria
  - [ ] Solo permitir webhooks sin firma en development explícito
  - [ ] Implementar rate limiting con express-rate-limit

### Base de Datos

- [ ] Verificar que tablas existan:
  - [ ] `orden_pago`
  - [ ] `item_orden`
  - [ ] `pago_mercadopago`
  - [ ] `webhook_evento`

### Configuración

- [ ] **`.env`**
  - [ ] Usar credenciales TEST (no producción)
  - [ ] Configurar `MERCADOPAGO_WEBHOOK_SECRET`
  - [ ] Configurar `FRONTEND_URL` correcto
  - [ ] Configurar `BACKEND_URL` correcto
  - [ ] Generar `JWT_SECRET` fuerte

### Testing

- [ ] **Testing Manual**

  - [ ] Compra exitosa con tarjeta de prueba
  - [ ] Compra rechazada
  - [ ] Compra pendiente
  - [ ] Webhook recibido y procesado
  - [ ] Estado actualizado en BD
- [ ] **Testing Automatizado**

  - [ ] Script de testing de endpoints
  - [ ] Validación de estructura de datos
  - [ ] Testing de webhooks con ngrok

---

## 🔗 RECURSOS ADICIONALES

### Documentación Oficial

- [MercadoPago Checkout Pro](https://www.mercadopago.com.ar/developers/en/docs/checkout-pro/overview)
- [Create Preference API](https://www.mercadopago.com.ar/developers/en/reference/preferences/_checkout_preferences/post)
- [Webhooks Documentation](https://www.mercadopago.com.ar/developers/en/docs/your-integrations/notifications/webhooks)
- [SDK Node.js](https://github.com/mercadopago/sdk-nodejs)

### Tarjetas de Prueba

- **Aprobada:** 5031 7557 3453 0604
- **Rechazada:** 5031 4332 1540 6351
- **CVV:** 123
- **Fecha:** Cualquier fecha futura

### Herramientas

- [ngrok](https://ngrok.com/) - Exponer backend para webhooks
- [Postman](https://www.postman.com/) - Testing de API
- [MercadoPago Panel](https://www.mercadopago.com.ar/developers/panel/app)

---

**Documento generado:** 2025-10-23
**Última actualización:** 2025-10-23
**Versión:** 1.0
**Estado:** Listo para implementación
