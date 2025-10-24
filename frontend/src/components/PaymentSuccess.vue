<template>
  <div class="payment-status success">
    <div class="status-card">
      <!-- Loading state -->
      <div v-if="loading" class="loading-container">
        <div class="spinner"></div>
        <p>Verificando pago...</p>
      </div>

      <!-- Error state -->
      <div v-else-if="error" class="error-container">
        <div class="icon-container error">
          <span class="icon">✕</span>
        </div>
        <h1>Error al verificar el pago</h1>
        <p>{{ error }}</p>
        <div class="actions">
          <button @click="goToHome" class="btn-primary">Volver al inicio</button>
        </div>
      </div>

      <!-- Success state -->
      <div v-else-if="paymentInfo">
        <div class="icon-container success">
          <span class="icon">✓</span>
        </div>
        <h1>¡Pago exitoso!</h1>
        <p>Tu compra ha sido procesada correctamente.</p>

        <div class="payment-info">
          <div class="info-row">
            <span class="label">ID de Orden:</span>
            <span class="value">{{ paymentInfo.orderId }}</span>
          </div>
          <div class="info-row">
            <span class="label">Estado:</span>
            <span class="value status-badge" :class="paymentInfo.status">
              {{ statusText(paymentInfo.status) }}
            </span>
          </div>
          <div class="info-row" v-if="paymentInfo.transactionAmount">
            <span class="label">Total:</span>
            <span class="value">${{ formatAmount(paymentInfo.transactionAmount) }}</span>
          </div>
          <div class="info-row" v-if="paymentInfo.paymentMethod">
            <span class="label">Método de pago:</span>
            <span class="value">{{ paymentInfo.paymentMethod }}</span>
          </div>
          <div class="info-row" v-if="paymentInfo.dateApproved">
            <span class="label">Fecha:</span>
            <span class="value">{{ formatDate(paymentInfo.dateApproved) }}</span>
          </div>
        </div>

        <div class="actions">
          <button @click="goToHome" class="btn-primary">Volver al inicio</button>
          <button @click="viewOrders" class="btn-secondary">Ver mis pedidos</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted } from 'vue';
import { useRouter, useRoute } from 'vue-router';
import { usePayment } from '../composables/usePayment';
import { clearCart } from '../utils/cartUtils';

export default {
  name: 'PaymentSuccess',
  setup() {
    const router = useRouter();
    const route = useRoute();
    const { checkPaymentStatus, loading, error } = usePayment();

    const paymentInfo = ref(null);

    onMounted(async () => {
      try {
        // 1. Obtener parámetros de la URL que envía MercadoPago
        const paymentId = route.query.payment_id;
        const status = route.query.status;
        const preferenceId = route.query.preference_id;

        // 2. Obtener orderId del localStorage (guardado en usePayment.js)
        const orderId = localStorage.getItem('currentOrderId');

        console.log('Parámetros recibidos de MercadoPago:', {
          paymentId,
          status,
          preferenceId,
          orderId
        });

        // 3. Consultar estado real del pago en el backend
        if (orderId) {
          console.log('Consultando estado del pago para orden:', orderId);

          const paymentStatus = await checkPaymentStatus(orderId);

          paymentInfo.value = paymentStatus;
          console.log('Estado del pago obtenido:', paymentStatus);

          // 4. Solo limpiar carrito si el pago está aprobado
          if (paymentStatus.status === 'approved') {
            console.log('Pago aprobado - Limpiando carrito');
            clearCart();
            localStorage.removeItem('currentOrderId');
          } else {
            console.warn('Pago no aprobado - Carrito NO limpiado. Estado:', paymentStatus.status);
          }
        } else {
          console.error('No se encontró orderId en localStorage');
          error.value = 'No se pudo verificar el estado del pago';
        }

      } catch (err) {
        console.error('Error al consultar estado del pago:', err);
        error.value = err.message || 'Error al verificar el estado del pago';
      }
    });

    const goToHome = () => {
      router.push('/');
    };

    const viewOrders = () => {
      router.push('/');
    };

    const statusText = (status) => {
      const statusMap = {
        'approved': 'Aprobado',
        'pending': 'Pendiente',
        'rejected': 'Rechazado',
        'cancelled': 'Cancelado',
        'refunded': 'Reembolsado',
        'charged_back': 'Contracargo'
      };
      return statusMap[status] || status;
    };

    const formatAmount = (amount) => {
      if (!amount) return '0';
      return parseFloat(amount).toLocaleString('es-AR', {
        minimumFractionDigits: 2,
        maximumFractionDigits: 2
      });
    };

    const formatDate = (dateString) => {
      if (!dateString) return '';
      const date = new Date(dateString);
      return date.toLocaleDateString('es-AR', {
        year: 'numeric',
        month: 'long',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
      });
    };

    return {
      loading,
      error,
      paymentInfo,
      goToHome,
      viewOrders,
      statusText,
      formatAmount,
      formatDate
    };
  }
};
</script>

<style scoped>
@import url(../assets/styles/base.css);

.payment-status {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background: var(--color-background);
}

.status-card {
  background: var(--color-card);
  border-radius: 12px;
  padding: 40px;
  max-width: 500px;
  width: 100%;
  text-align: center;
  border: 1px solid var(--color-border);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
}

.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}

.spinner {
  border: 4px solid rgba(255, 255, 255, 0.1);
  border-top: 4px solid var(--color-primary);
  border-radius: 50%;
  width: 50px;
  height: 50px;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.icon-container {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 20px;
}

.icon-container.success {
  background: #4caf50;
}

.icon-container.error {
  background: #f44336;
}

.icon {
  font-size: 3rem;
  color: white;
}

h1 {
  color: var(--color-foreground);
  margin-bottom: 10px;
  font-size: 1.8rem;
}

p {
  color: var(--color-muted-foreground);
  margin-bottom: 20px;
}

.payment-info {
  background: var(--color-accent);
  border-radius: 8px;
  padding: 20px;
  margin: 20px 0;
  border: 1px solid var(--color-border);
}

.info-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 0;
  border-bottom: 1px solid var(--color-border);
}

.info-row:last-child {
  border-bottom: none;
}

.label {
  color: var(--color-muted-foreground);
  font-weight: 600;
}

.value {
  color: var(--color-foreground);
}

.status-badge {
  padding: 4px 12px;
  border-radius: 12px;
  font-size: 0.85rem;
  font-weight: 600;
  text-transform: uppercase;
}

.status-badge.approved {
  background: #4caf50;
  color: white;
}

.status-badge.pending {
  background: #ff9800;
  color: white;
}

.status-badge.rejected {
  background: #f44336;
  color: white;
}

.actions {
  display: flex;
  gap: 10px;
  margin-top: 30px;
}

.btn-primary, .btn-secondary {
  flex: 1;
  padding: 12px 20px;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-primary {
  background: var(--color-primary);
  color: var(--color-primary-foreground);
}

.btn-primary:hover {
  background: var(--sidebar-ring);
  transform: translateY(-2px);
}

.btn-secondary {
  background: var(--color-accent);
  color: var(--color-foreground);
  border: 1px solid var(--color-border);
}

.btn-secondary:hover {
  background: var(--color-muted);
}

.error-container {
  text-align: center;
}
</style>
