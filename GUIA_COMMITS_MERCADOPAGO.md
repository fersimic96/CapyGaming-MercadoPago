# 📝 GUÍA DE COMMITS - CORRECCIONES MERCADOPAGO

**Branch:** `feature/CAPY-MP-001-mercadopago-integration`
**Developer:** Developer 2 (Frontend)
**Fecha:** 2025-10-23

---

## 🎯 ESTRATEGIA DE COMMITS

Según el estándar del proyecto (CLAUDE.md), vamos a hacer **commits atómicos** - un commit por cambio lógico.

Total de commits a realizar: **2**

---

## 📦 COMMIT #1: Frontend - Corregir estructura de datos en usePayment

### Archivos a incluir:
- `frontend/src/composables/usePayment.js`

### Comando Git:

```bash
git add frontend/src/composables/usePayment.js

git commit -m "fix(payment): corregir estructura de datos para API de MercadoPago

Modificar composable usePayment para enviar datos en formato correcto
según documentación oficial de MercadoPago.

Cambios:
- Corregir estructura de payer.identification (object con type y number)
- Agregar validación de tipos en items (String, parseInt, parseFloat)
- Eliminar clearCart() antes de redirección (prevenir pérdida de carrito)
- Usar undefined en vez de '' para campos opcionales

Archivos modificados:
- frontend/src/composables/usePayment.js (líneas 28-64)

Problema resuelto:
- MercadoPago rechazaba requests por estructura incorrecta de identification
- Usuario perdía carrito si cancelaba pago o había error de redirección

Basado en:
- MercadoPago API Reference oficial
- ANALISIS_CRITICO_MERCADOPAGO.md

Developer: Developer 2 (Frontend)"
```

---

## 📦 COMMIT #2: Backend - Corregir integración con SDK de MercadoPago

### Archivos a incluir:
- `backend/services/mercadopagoService.js`

### Comando Git:

```bash
git add backend/services/mercadopagoService.js

git commit -m "fix(payment): corregir integración con SDK de MercadoPago

Modificar servicio de MercadoPago para seguir mejores prácticas del SDK
oficial y prevenir errores de duplicación.

Cambios:
- Eliminar idempotencyKey hardcoded de config global
- Generar idempotencyKey único por request con crypto.randomBytes
- Corregir back_urls (/payment/* en vez de /pago-*)
- Cambiar auto_return de 'approved' a 'all'
- Pasar idempotencyKey en requestOptions de cada llamada
- Aumentar timeout de 5000 a 15000ms
- Mejorar manejo de errores (throw Error en vez de objects)

Archivos modificados:
- backend/services/mercadopagoService.js (líneas 18-97, 137)

Problemas resueltos:
- Segunda compra del día fallaba por idempotencyKey duplicado
- Usuario veía 404 después de pagar por URLs incorrectas
- Usuario debía hacer click manual si pago era rechazado/pendiente

Basado en:
- MercadoPago SDK Node.js oficial
- ANALISIS_CRITICO_MERCADOPAGO.md

Developer: Developer 2 (Frontend)"
```

---

## 📦 COMMIT #3 (OPCIONAL): Documentación de cambios

### Archivos a incluir:
- `CAMBIOS_MERCADOPAGO_CORRECCION.md`
- `GUIA_COMMITS_MERCADOPAGO.md` (este archivo)

### Comando Git:

```bash
git add CAMBIOS_MERCADOPAGO_CORRECCION.md GUIA_COMMITS_MERCADOPAGO.md

git commit -m "docs(payment): documentar correcciones de integración MercadoPago

Agregar documentación detallada de cambios realizados en integración
de MercadoPago basados en análisis de documentación oficial.

Archivos agregados:
- CAMBIOS_MERCADOPAGO_CORRECCION.md: Resumen de cambios y razones
- GUIA_COMMITS_MERCADOPAGO.md: Guía de commits para el equipo

Incluye:
- Comparación antes/después de cada cambio
- Referencias a documentación oficial de MercadoPago
- Estadísticas de cambios realizados
- Próximos pasos pendientes

Developer: Developer 2 (Frontend)"
```

---

## 🔄 FLUJO COMPLETO DE COMMITS

### Paso 1: Verificar estado

```bash
# Ver rama actual
git branch --show-current
# Debe mostrar: feature/CAPY-MP-001-mercadopago-integration

# Ver archivos modificados
git status
```

### Paso 2: Commit del frontend

```bash
git add frontend/src/composables/usePayment.js

git commit -m "fix(payment): corregir estructura de datos para API de MercadoPago

Modificar composable usePayment para enviar datos en formato correcto
según documentación oficial de MercadoPago.

Cambios:
- Corregir estructura de payer.identification (object con type y number)
- Agregar validación de tipos en items (String, parseInt, parseFloat)
- Eliminar clearCart() antes de redirección (prevenir pérdida de carrito)
- Usar undefined en vez de '' para campos opcionales

Archivos modificados:
- frontend/src/composables/usePayment.js (líneas 28-64)

Problema resuelto:
- MercadoPago rechazaba requests por estructura incorrecta de identification
- Usuario perdía carrito si cancelaba pago o había error de redirección

Basado en:
- MercadoPago API Reference oficial
- ANALISIS_CRITICO_MERCADOPAGO.md

Developer: Developer 2 (Frontend)"
```

### Paso 3: Commit del backend

```bash
git add backend/services/mercadopagoService.js

git commit -m "fix(payment): corregir integración con SDK de MercadoPago

Modificar servicio de MercadoPago para seguir mejores prácticas del SDK
oficial y prevenir errores de duplicación.

Cambios:
- Eliminar idempotencyKey hardcoded de config global
- Generar idempotencyKey único por request con crypto.randomBytes
- Corregir back_urls (/payment/* en vez de /pago-*)
- Cambiar auto_return de 'approved' a 'all'
- Pasar idempotencyKey en requestOptions de cada llamada
- Aumentar timeout de 5000 a 15000ms
- Mejorar manejo de errores (throw Error en vez de objects)

Archivos modificados:
- backend/services/mercadopagoService.js (líneas 18-97, 137)

Problemas resueltos:
- Segunda compra del día fallaba por idempotencyKey duplicado
- Usuario veía 404 después de pagar por URLs incorrectas
- Usuario debía hacer click manual si pago era rechazado/pendiente

Basado en:
- MercadoPago SDK Node.js oficial
- ANALISIS_CRITICO_MERCADOPAGO.md

Developer: Developer 2 (Frontend)"
```

### Paso 4: Commit de documentación (opcional)

```bash
git add CAMBIOS_MERCADOPAGO_CORRECCION.md GUIA_COMMITS_MERCADOPAGO.md

git commit -m "docs(payment): documentar correcciones de integración MercadoPago

Agregar documentación detallada de cambios realizados en integración
de MercadoPago basados en análisis de documentación oficial.

Archivos agregados:
- CAMBIOS_MERCADOPAGO_CORRECCION.md: Resumen de cambios y razones
- GUIA_COMMITS_MERCADOPAGO.md: Guía de commits para el equipo

Incluye:
- Comparación antes/después de cada cambio
- Referencias a documentación oficial de MercadoPago
- Estadísticas de cambios realizados
- Próximos pasos pendientes

Developer: Developer 2 (Frontend)"
```

### Paso 5: Pull con rebase (antes de push)

```bash
# IMPORTANTE: Siempre pull con rebase antes de push
git pull origin feature/CAPY-MP-001-mercadopago-integration --rebase

# Si hay conflictos, resolverlos y luego:
# git add .
# git rebase --continue
```

### Paso 6: Push de cambios

```bash
git push origin feature/CAPY-MP-001-mercadopago-integration
```

---

## 📊 VERIFICACIÓN POST-COMMIT

### Después de hacer los commits, verificar:

```bash
# Ver los últimos 3 commits
git log --oneline -3

# Debería mostrar algo como:
# abc1234 docs(payment): documentar correcciones de integración MercadoPago
# def5678 fix(payment): corregir integración con SDK de MercadoPago
# ghi9012 fix(payment): corregir estructura de datos para API de MercadoPago
```

---

## ✅ CHECKLIST PRE-COMMIT

Antes de hacer cada commit, verificar:

- [ ] Código compila sin errores
- [ ] No hay console.log de debugging innecesarios
- [ ] Imports están limpios (sin imports sin usar)
- [ ] Código sigue estándares del proyecto
- [ ] Mensaje de commit sigue formato del proyecto
- [ ] Solo incluye archivos relacionados con el cambio

---

## 🚫 ERRORES COMUNES A EVITAR

### ❌ NO hacer:

```bash
# ❌ Commit genérico sin descripción
git commit -m "fix stuff"

# ❌ Commit con múltiples cambios no relacionados
git add .
git commit -m "varios cambios"

# ❌ Push sin pull rebase primero
git push  # SIN hacer pull --rebase antes

# ❌ Commitear archivos sin revisar
git add .  # sin revisar qué archivos están incluidos
```

### ✅ SÍ hacer:

```bash
# ✅ Commits atómicos con descripción detallada
git add archivo-especifico.js
git commit -m "fix(scope): descripción clara

Explicación detallada...

Developer: Developer 2"

# ✅ Pull rebase antes de push
git pull origin branch --rebase
git push origin branch

# ✅ Revisar archivos antes de agregar
git status
git diff
git add archivo1.js archivo2.js
```

---

## 📝 FORMATO DE COMMIT DEL PROYECTO

Según `CLAUDE.md`, el formato es:

```
<tipo>(<scope>): <descripción corta>

<descripción larga opcional>
<detalles de implementación>
<archivos modificados>

Developer: [Developer 1/2/3]
```

### Tipos válidos:
- `feat`: Nueva funcionalidad
- `fix`: Corrección de bugs
- `refactor`: Refactorización de código
- `test`: Añadir o modificar tests
- `docs`: Documentación
- `chore`: Tareas de mantenimiento
- `style`: Cambios de formato
- `perf`: Mejoras de performance

### Scopes comunes para este proyecto:
- `payment`: Sistema de pagos
- `api`: Backend endpoints
- `ui`: Frontend components
- `database`: Cambios en BD
- `router`: Rutas frontend
- `deps`: Dependencias

---

## 🎯 RESUMEN

**Total de commits a realizar:** 2-3

1. **fix(payment):** Correcciones en frontend (`usePayment.js`)
2. **fix(payment):** Correcciones en backend (`mercadopagoService.js`)
3. **docs(payment):** Documentación (opcional)

**Archivos modificados totales:** 2
- `frontend/src/composables/usePayment.js`
- `backend/services/mercadopagoService.js`

**Archivos nuevos (docs):** 2
- `CAMBIOS_MERCADOPAGO_CORRECCION.md`
- `GUIA_COMMITS_MERCADOPAGO.md`

---

**¡Listo para commitear!** 🚀

Seguí estos pasos en orden y tu historial de Git quedará limpio y profesional.
