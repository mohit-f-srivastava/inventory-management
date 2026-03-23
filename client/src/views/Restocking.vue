<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <template v-else>
      <div v-if="successMessage" class="success-banner">{{ successMessage }}</div>

      <!-- Budget card -->
      <div class="card" style="margin-bottom: 1.5rem;">
        <div class="budget-label">
          <span class="budget-label-text">{{ t('restocking.budget') }}</span>
          <span class="budget-value">{{ formatCurrency(budget) }}</span>
        </div>
        <input
          type="range"
          class="budget-slider"
          :min="0"
          :max="maxBudget"
          :step="1000"
          v-model.number="budget"
        />
        <div class="budget-stats">
          <div class="budget-stat">
            <div class="budget-stat-label">{{ t('restocking.totalCost') }}</div>
            <div class="budget-stat-value">{{ formatCurrency(totalCost) }}</div>
          </div>
          <div class="budget-stat">
            <div class="budget-stat-label">{{ t('restocking.budgetRemaining') }}</div>
            <div class="budget-stat-value">{{ formatCurrency(budget - totalCost) }}</div>
          </div>
        </div>
      </div>

      <!-- Recommended items card -->
      <div class="card" style="margin-bottom: 1.5rem;">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.recommendedItems') }}</h3>
        </div>

        <div v-if="selectedItems.length === 0" class="no-items">
          {{ t('restocking.noItems') }}
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.sku') }}</th>
                <th>{{ t('restocking.item') }}</th>
                <th>{{ t('restocking.currentDemand') }}</th>
                <th>{{ t('restocking.forecastedDemand') }}</th>
                <th>{{ t('restocking.qtyToOrder') }}</th>
                <th>{{ t('restocking.unitCost') }}</th>
                <th>{{ t('restocking.lineTotal') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in selectedItems" :key="item.sku">
                <td><strong>{{ item.sku }}</strong></td>
                <td>{{ item.name }}</td>
                <td>{{ item.current_demand.toLocaleString() }}</td>
                <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                <td>{{ item.quantity.toLocaleString() }}</td>
                <td>{{ formatCurrency(item.unit_cost) }}</td>
                <td>{{ formatCurrency(item.line_total) }}</td>
              </tr>
            </tbody>
            <tfoot>
              <tr>
                <td colspan="6">{{ t('restocking.totalCost') }}</td>
                <td>{{ formatCurrency(totalCost) }}</td>
              </tr>
            </tfoot>
          </table>
        </div>
      </div>

      <!-- Place Order button -->
      <button
        class="btn-primary"
        :disabled="selectedItems.length === 0 || submitting"
        @click="placeOrder"
      >
        {{ t('restocking.placeOrder') }}
      </button>
    </template>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t } = useI18n()

    const allRecommendations = ref([])
    const loading = ref(true)
    const error = ref(null)
    const submitting = ref(false)
    const successMessage = ref('')
    const budget = ref(0)

    const maxBudget = computed(() =>
      Math.ceil(allRecommendations.value.reduce((sum, i) => sum + i.line_total, 0))
    )

    const selectedItems = computed(() => {
      let remaining = budget.value
      const selected = []
      for (const item of allRecommendations.value) {
        if (item.line_total <= remaining) {
          selected.push(item)
          remaining -= item.line_total
        }
      }
      return selected
    })

    const totalCost = computed(() =>
      selectedItems.value.reduce((sum, i) => sum + i.line_total, 0)
    )

    const formatCurrency = (value) =>
      value.toLocaleString('en-US', { style: 'currency', currency: 'USD' })

    const loadRecommendations = async () => {
      loading.value = true
      error.value = null
      try {
        const data = await api.getRestockingRecommendations()
        allRecommendations.value = data
        budget.value = Math.ceil(maxBudget.value * 0.5)
      } catch (err) {
        error.value = 'Failed to load restocking recommendations'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      if (selectedItems.value.length === 0 || submitting.value) return
      submitting.value = true
      try {
        await api.createRestockingOrder({ items: selectedItems.value })
        successMessage.value = t('restocking.orderPlaced')
        budget.value = Math.ceil(maxBudget.value * 0.5)
        setTimeout(() => {
          successMessage.value = ''
        }, 3000)
      } catch (err) {
        error.value = 'Failed to submit restocking order'
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(loadRecommendations)

    return {
      t,
      loading,
      error,
      submitting,
      successMessage,
      budget,
      maxBudget,
      selectedItems,
      totalCost,
      formatCurrency,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 2rem;
}

.page-header {
  margin-bottom: 2rem;
}

.page-header h2 {
  font-size: 1.875rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0 0 0.25rem 0;
}

.page-header p {
  color: #64748b;
  margin: 0;
}

.card {
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  padding: 1.25rem;
}

.card-header {
  margin-bottom: 1rem;
}

.card-title {
  font-size: 1rem;
  font-weight: 600;
  color: #0f172a;
  margin: 0;
}

.budget-label {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
}

.budget-label-text {
  font-size: 0.875rem;
  font-weight: 600;
  color: #475569;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.budget-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
}

.budget-slider {
  width: 100%;
  accent-color: #2563eb;
  height: 6px;
  cursor: pointer;
}

.budget-stats {
  display: flex;
  gap: 2rem;
  margin-top: 1rem;
}

.budget-stat-label {
  font-size: 0.8rem;
  color: #64748b;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 0.25rem;
}

.budget-stat-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
}

.no-items {
  padding: 3rem;
  text-align: center;
  color: #64748b;
  font-size: 1rem;
}

.table-container {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: #f8fafc;
}

th {
  text-align: left;
  padding: 0.75rem 1rem;
  font-size: 0.75rem;
  font-weight: 600;
  color: #475569;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  border-bottom: 1px solid #e2e8f0;
}

td {
  padding: 0.75rem 1rem;
  font-size: 0.875rem;
  color: #334155;
  border-bottom: 1px solid #f1f5f9;
}

tfoot td {
  font-weight: 700;
  color: #0f172a;
  border-top: 2px solid #e2e8f0;
  border-bottom: none;
}

.btn-primary {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.75rem 2rem;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
}

.btn-primary:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.btn-primary:not(:disabled):hover {
  background: #1d4ed8;
}

.success-banner {
  background: #d1fae5;
  border: 1px solid #a7f3d0;
  color: #065f46;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1rem;
  font-weight: 500;
}

.loading {
  padding: 3rem;
  text-align: center;
  color: #64748b;
}

.error {
  padding: 1rem;
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #b91c1c;
  border-radius: 8px;
  font-size: 0.875rem;
}
</style>
