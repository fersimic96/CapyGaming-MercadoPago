# 🌐 Configuración de ngrok para Webhooks de MercadoPago

## 📋 Índice

1. [¿Qué es ngrok y por qué lo necesitamos?](#qué-es-ngrok-y-por-qué-lo-necesitamos)
2. [Instalación](#instalación)
3. [Configuración Paso a Paso](#configuración-paso-a-paso)
4. [Configuración en Panel de MercadoPago](#configuración-en-panel-de-mercadopago)
5. [Verificación](#verificación)
6. [Troubleshooting](#troubleshooting)
7. [Alternativas](#alternativas)

---

## 🤔 ¿Qué es ngrok y por qué lo necesitamos?

### El Problema

Cuando desarrollas en local (localhost), tu backend corre en `http://localhost:3001`. Este servidor:

- ✅ Es accesible desde tu navegador
- ✅ Es accesible desde tu frontend local
- ❌ **NO es accesible desde internet**

### Por qué es un problema con MercadoPago

Cuando un usuario completa un pago en MercadoPago, el sistema de MercadoPago necesita:

1. **Enviar un webhook** (notificación HTTP POST) a tu backend
2. Con información del pago (ID, estado, monto, etc.)
3. Para que tu aplicación actualice el estado en la base de datos

Pero MercadoPago está en internet, y tu backend está en localhost → **No se pueden comunicar**.

### La Solución: ngrok

ngrok crea un **túnel público** que redirige tráfico de internet a tu localhost:

```
Internet → ngrok URL pública → Tu localhost:3001
         (https://abc123.ngrok.io)
```

Flujo completo:

```
Usuario paga en MercadoPago
         ↓
MercadoPago procesa pago
         ↓
MercadoPago envía webhook → https://abc123.ngrok-free.dev/api/webhooks/webhook
         ↓
ngrok recibe el webhook
         ↓
ngrok redirige a localhost:3001/api/webhooks/webhook
         ↓
Tu backend procesa el webhook
         ↓
Base de datos se actualiza ✅
```

---

## 💻 Instalación

### macOS

```bash
brew install ngrok
```

### Linux (Ubuntu/Debian)

```bash
snap install ngrok
```

### Windows

1. Descargar de [ngrok.com/download](https://ngrok.com/download)
2. Extraer el `.exe`
3. Agregar al PATH

### Verificar instalación

```bash
ngrok version
```

Deberías ver algo como: `ngrok version 3.x.x`

---

## 🚀 Configuración Paso a Paso

### Paso 1: Iniciar tu backend

Primero asegúrate de que tu backend esté corriendo:

```bash
docker-compose up -d
```

Verifica que esté activo:

```bash
curl http://localhost:3001/health
```

### Paso 2: Iniciar ngrok

En una **nueva terminal** (deja el backend corriendo), ejecuta:

```bash
ngrok http 3001
```

Verás algo como esto:

```
ngrok

Session Status                online
Account                       tu-email@mail.com (Plan: Free)
Version                       3.5.0
Region                        United States (us)
Latency                       12ms
Web Interface                 http://127.0.0.1:4040
Forwarding                    https://abc123.ngrok-free.dev -> http://localhost:3001

Connections                   ttl     opn     rt1     rt5     p50     p90
                              0       0       0.00    0.00    0.00    0.00
```

### Paso 3: Copiar la URL pública

De la salida anterior, copia la URL `Forwarding` (la parte HTTPS):

```
https://abc123.ngrok-free.dev
```

⚠️ **IMPORTANTE**: Esta URL es **temporal** y cambia cada vez que reinicias ngrok.

### Paso 4: Actualizar tu `.env`

Edita tu archivo `.env` y actualiza la variable `BACKEND_URL`:

```bash
BACKEND_URL=https://abc123.ngrok-free.dev
```

### Paso 5: Recrear el contenedor de backend

Para que Docker cargue la nueva variable de entorno:

```bash
docker-compose up -d --force-recreate backend
```

⚠️ **NO uses `docker-compose restart`** porque no recarga el archivo `.env`

### Paso 6: Verificar que funcionó

Prueba que ngrok esté redirigiendo correctamente:

```bash
curl https://abc123.ngrok-free.dev/health
```

Deberías ver la misma respuesta que con `localhost:3001/health`

---

## 🔧 Configuración en Panel de MercadoPago

Ahora necesitas decirle a MercadoPago que envíe webhooks a tu URL de ngrok.

### Paso 1: Ir al Panel de Desarrolladores

1. Ir a [https://www.mercadopago.com.ar/developers/panel](https://www.mercadopago.com.ar/developers/panel)
2. Hacer login con tu cuenta de MercadoPago
3. Seleccionar tu aplicación (o crear una nueva)

### Paso 2: Configurar Webhooks

1. En el menú lateral, ir a **"Webhooks"**
2. Hacer click en **"Configurar webhooks"** o **"Editar"**
3. En el campo **"URL de producción"**, poner:

   ```
   https://abc123.ngrok-free.dev/api/webhooks/webhook
   ```

   (Reemplazar `abc123` con tu URL de ngrok)

4. En **"Eventos"**, seleccionar:
   - ✅ `payment` (Pagos)

5. Copiar el **"Secret"** generado
   - Se ve como: `646d600bbf9b364b0996331838699cf8f0eaa9b4e0b422b6faf36747e8246d23`

6. Hacer click en **"Guardar"**

### Paso 3: Actualizar el Webhook Secret en tu `.env`

Edita tu `.env` y agrega el secret:

```bash
MERCADOPAGO_WEBHOOK_SECRET=646d600bbf9b364b0996331838699cf8f0eaa9b4e0b422b6faf36747e8246d23
```

### Paso 4: Recrear backend otra vez

```bash
docker-compose up -d --force-recreate backend
```

---

## ✅ Verificación

### 1. Verificar que ngrok esté corriendo

```bash
curl http://localhost:4040/api/tunnels
```

Deberías ver un JSON con información del túnel.

### 2. Verificar variables de entorno en Docker

```bash
docker exec capygaming-backend printenv | grep BACKEND_URL
```

Debería mostrar tu URL de ngrok.

### 3. Ver el dashboard de ngrok

Abre en tu navegador:

```
http://localhost:4040
```

Aquí verás todas las peticiones que llegan a ngrok en tiempo real.

### 4. Probar un pago de prueba

1. Ir a tu frontend: `http://localhost:5173`
2. Agregar productos al carrito
3. Completar el checkout con una tarjeta de prueba:
   - Número: `5031 7557 3453 0604`
   - CVV: `123`
   - Fecha: Cualquier fecha futura
4. Completar el pago

### 5. Verificar logs del backend

```bash
docker logs capygaming-backend --follow | grep -i webhook
```

Deberías ver:

```
✅ Firma de webhook VALIDA
✅ Webhook procesado exitosamente: 130527115855
```

### 6. Verificar base de datos

```bash
docker exec capygaming-db psql -U postgres -d capygaming -c "SELECT payment_id, status FROM pago_mercadopago ORDER BY id_pago DESC LIMIT 1;"
```

Deberías ver tu pago con `status = approved`

---

## 🐛 Troubleshooting

### Problema 1: "Firma de webhook INVALIDA"

**Causa:** El `MERCADOPAGO_WEBHOOK_SECRET` en tu `.env` no coincide con el del panel de MercadoPago.

**Solución:**

1. Ir al panel de MercadoPago → Webhooks
2. Copiar el secret EXACTAMENTE (sin espacios extra)
3. Actualizar `.env`
4. Recrear backend:
   ```bash
   docker-compose up -d --force-recreate backend
   ```

### Problema 2: "Webhook no llega al backend"

**Causa 1:** ngrok no está corriendo

**Solución:**

```bash
# Verificar si ngrok está corriendo
curl http://localhost:4040/status

# Si no responde, iniciar ngrok:
ngrok http 3001
```

**Causa 2:** URL en panel de MP no coincide con ngrok

**Solución:**

1. Verificar URL actual de ngrok:
   ```bash
   curl http://localhost:4040/api/tunnels | grep public_url
   ```
2. Actualizar en panel de MercadoPago

### Problema 3: "ngrok session expired"

**Causa:** ngrok free tiene límite de 2 horas por sesión.

**Solución temporal:** Reiniciar ngrok y actualizar URLs (pasos 2-6 de Configuración)

**Solución permanente:** Crear cuenta gratis en ngrok para sesiones sin límite:

```bash
# 1. Crear cuenta en https://ngrok.com
# 2. Obtener authtoken
# 3. Configurar:
ngrok config add-authtoken <tu-token>

# Ahora puedes iniciar ngrok sin límite de tiempo
ngrok http 3001
```

### Problema 4: "Docker no carga las variables del .env"

**Causa:** Usaste `docker-compose restart` en lugar de recrear el contenedor.

**Solución:**

```bash
# ❌ INCORRECTO (no recarga .env)
docker-compose restart backend

# ✅ CORRECTO (recarga .env)
docker-compose up -d --force-recreate backend
```

### Problema 5: "Error connecting to ngrok"

**Causa:** Puerto 3001 ya en uso o backend no está corriendo.

**Solución:**

```bash
# Verificar que el backend esté corriendo
docker ps | grep capygaming-backend

# Si no está corriendo:
docker-compose up -d

# Luego iniciar ngrok
ngrok http 3001
```

---

## 🔄 Flujo completo de actualización de ngrok

Si necesitas reiniciar ngrok (porque se cerró o cambió la URL):

```bash
# 1. Iniciar ngrok
ngrok http 3001

# 2. Copiar la nueva URL (ej: https://xyz789.ngrok-free.dev)

# 3. Actualizar .env
# BACKEND_URL=https://xyz789.ngrok-free.dev

# 4. Actualizar panel de MercadoPago
# Webhooks → URL: https://xyz789.ngrok-free.dev/api/webhooks/webhook

# 5. Recrear backend
docker-compose up -d --force-recreate backend

# 6. Verificar
docker exec capygaming-backend printenv | grep BACKEND_URL
```

---

## 🎯 ngrok con URL fija (Recomendado)

Para evitar estar cambiando URLs constantemente:

### Opción 1: ngrok con cuenta gratuita

```bash
# 1. Crear cuenta en https://dashboard.ngrok.com/signup
# 2. Obtener authtoken
ngrok config add-authtoken <tu-authtoken>

# 3. Solicitar un dominio estático gratis
# Ir a: https://dashboard.ngrok.com/cloud-edge/domains
# Crear dominio como: capygaming.ngrok-free.app

# 4. Usar ese dominio fijo:
ngrok http 3001 --domain=capygaming.ngrok-free.app

# Ahora siempre tendrás la misma URL: https://capygaming.ngrok-free.app
```

Ventajas:

- ✅ URL no cambia
- ✅ No necesitas actualizar MercadoPago cada vez
- ✅ No necesitas actualizar `.env` constantemente
- ✅ Sesiones sin límite de tiempo

---

## 🔀 Alternativas a ngrok

### 1. **LocalTunnel** (más simple, menos estable)

```bash
npm install -g localtunnel
lt --port 3001
```

### 2. **Serveo** (SSH tunnel, sin instalación)

```bash
ssh -R 80:localhost:3001 serveo.net
```

### 3. **Cloudflare Tunnel** (más robusto, requiere cuenta)

```bash
cloudflared tunnel --url http://localhost:3001
```

### 4. **Desplegar en servidor real** (para producción)

Para producción, deberías desplegar en un servidor con IP pública:

- **Railway**: [railway.app](https://railway.app)
- **Render**: [render.com](https://render.com)
- **Heroku**: [heroku.com](https://heroku.com)
- **AWS EC2**: [aws.amazon.com/ec2](https://aws.amazon.com/ec2)
- **DigitalOcean**: [digitalocean.com](https://digitalocean.com)

---

## 📊 Comparativa de soluciones

| Característica       | ngrok Free | ngrok Paid | LocalTunnel | Cloudflare | Servidor Real |
| -------------------- | ---------- | ---------- | ----------- | ---------- | ------------- |
| **Precio**           | Gratis     | $8/mes     | Gratis      | Gratis     | $5-50/mes     |
| **URL Fija**         | ❌         | ✅         | ❌          | ✅         | ✅            |
| **Límite de tiempo** | 2h         | ∞          | ∞           | ∞          | ∞             |
| **Estabilidad**      | ⭐⭐⭐⭐    | ⭐⭐⭐⭐⭐   | ⭐⭐        | ⭐⭐⭐⭐    | ⭐⭐⭐⭐⭐      |
| **Fácil setup**      | ⭐⭐⭐⭐⭐   | ⭐⭐⭐⭐⭐   | ⭐⭐⭐⭐⭐    | ⭐⭐⭐      | ⭐⭐          |
| **Para desarrollo**  | ✅ Ideal   | ✅ Ideal   | ✅ OK       | ✅ OK      | ❌            |
| **Para producción**  | ❌         | ⚠️         | ❌          | ⚠️         | ✅ Ideal      |

---

## 📝 Resumen - Checklist de Configuración

Usa este checklist cada vez que configures ngrok:

- [ ] Backend corriendo: `docker-compose up -d`
- [ ] ngrok corriendo: `ngrok http 3001`
- [ ] URL de ngrok copiada
- [ ] `.env` actualizado con `BACKEND_URL`
- [ ] Panel MercadoPago actualizado con URL webhook
- [ ] Webhook secret copiado a `.env`
- [ ] Backend recreado: `docker-compose up -d --force-recreate backend`
- [ ] Variables verificadas: `docker exec capygaming-backend printenv | grep MERCADOPAGO`
- [ ] Dashboard ngrok abierto: `http://localhost:4040`
- [ ] Pago de prueba realizado
- [ ] Logs verificados: `docker logs capygaming-backend --follow | grep webhook`
- [ ] Base de datos verificada: pago con status `approved`

---

## 🎓 Recursos Adicionales

- **Documentación oficial de ngrok:** [https://ngrok.com/docs](https://ngrok.com/docs)
- **Documentación de webhooks MercadoPago:** [https://www.mercadopago.com.ar/developers/es/docs/your-integrations/notifications/webhooks](https://www.mercadopago.com.ar/developers/es/docs/your-integrations/notifications/webhooks)
- **Dashboard de ngrok (ver peticiones en tiempo real):** [http://localhost:4040](http://localhost:4040)

---

**Última actualización:** 2025-10-24
**Estado:** ✅ Validado y funcionando
**Última URL ngrok funcional:** `https://russ-aerobiological-bankruptly.ngrok-free.dev`
