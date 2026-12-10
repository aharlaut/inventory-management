<template>
  <div class="backlog">
    <div class="page-header">
      <h2>{{ t('backlog.title') }}</h2>
      <p>{{ t('backlog.description') }}</p>
    </div>

    <div v-if="loading" class="loading" role="status">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error" role="alert">{{ error }}</div>
    <div v-else>
      <div class="stats-grid">
        <div class="stat-card danger">
          <div class="stat-label">{{ t('backlog.stats.high') }}</div>
          <div class="stat-value">{{ formatInteger(getBacklogByPriority('high').length) }}</div>
        </div>
        <div class="stat-card warning">
          <div class="stat-label">{{ t('backlog.stats.medium') }}</div>
          <div class="stat-value">{{ formatInteger(getBacklogByPriority('medium').length) }}</div>
        </div>
        <div class="stat-card info">
          <div class="stat-label">{{ t('backlog.stats.low') }}</div>
          <div class="stat-value">{{ formatInteger(getBacklogByPriority('low').length) }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">{{ t('backlog.stats.total') }}</div>
          <div class="stat-value">{{ formatInteger(backlogItems.length) }}</div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('backlog.table.title') }}</h3>
        </div>
        <div v-if="backlogItems.length === 0" class="empty-state">
          <p class="empty-text">{{ t('backlog.empty') }}</p>
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th scope="col">{{ t('backlog.table.orderId') }}</th>
                <th scope="col">{{ t('backlog.table.sku') }}</th>
                <th scope="col">{{ t('backlog.table.itemName') }}</th>
                <th scope="col">{{ t('backlog.table.quantityNeeded') }}</th>
                <th scope="col">{{ t('backlog.table.quantityAvailable') }}</th>
                <th scope="col">{{ t('backlog.table.shortage') }}</th>
                <th scope="col">{{ t('backlog.table.daysDelayed') }}</th>
                <th scope="col">{{ t('backlog.table.priority') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in backlogItems" :key="item.id">
                <td><strong>{{ item.order_id }}</strong></td>
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ translateProductName(item.item_name) }}</td>
                <td>{{ formatInteger(item.quantity_needed) }}</td>
                <td>{{ formatInteger(item.quantity_available) }}</td>
                <td>
                  <span class="badge danger">
                    {{ t('backlog.unitsShort', { count: formatInteger(getShortage(item)) }) }}
                  </span>
                </td>
                <td>
                  <span :class="item.days_delayed > 7 ? 'delay-severe' : 'delay-moderate'">
                    {{ t('backlog.daysCount', { count: formatInteger(item.days_delayed) }) }}
                  </span>
                </td>
                <td>
                  <span :class="['badge', item.priority]">
                    {{ translatePriority(item.priority) }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useFilters } from '../composables/useFilters'
import { useI18n } from '../composables/useI18n'

const { t, currentLocale, translateProductName } = useI18n()
const { selectedLocation, selectedCategory, getCurrentFilters } = useFilters()

const loading = ref(true)
const error = ref(null)
const allBacklogItems = ref([])
const inventoryItems = ref([])

// BCP 47 tag for Intl formatting, follows the active language
const numberLocale = computed(() => (currentLocale.value === 'ja' ? 'ja-JP' : 'en-US'))
const formatInteger = (value) => Number(value ?? 0).toLocaleString(numberLocale.value)

// Shortage is never negative, even if stock exceeds the requested quantity
const getShortage = (item) => Math.max(0, item.quantity_needed - item.quantity_available)

// Falls back to the raw value when the API returns an unknown priority
const translatePriority = (priority) => {
  const key = String(priority ?? '').toLowerCase()
  return ['high', 'medium', 'low'].includes(key) ? t(`priority.${key}`) : priority
}

// Backlog has no server-side filters: narrow it client-side to SKUs present in the filtered inventory
const backlogItems = computed(() => {
  if (selectedLocation.value === 'all' && selectedCategory.value === 'all') {
    return allBacklogItems.value
  }
  const validSkus = new Set(inventoryItems.value.map(item => item.sku))
  return allBacklogItems.value.filter(b => validSkus.has(b.item_sku))
})

const getBacklogByPriority = (priority) =>
  backlogItems.value.filter(item => item.priority === priority)

// Guards against out-of-order responses when filters change quickly
let requestId = 0

const loadBacklog = async () => {
  const currentRequest = ++requestId
  loading.value = true
  // Clear a previous error so a successful reload is not hidden behind it
  error.value = null
  try {
    const filters = getCurrentFilters()
    const [backlogData, inventoryData] = await Promise.all([
      api.getBacklog(),
      api.getInventory({
        warehouse: filters.warehouse,
        category: filters.category
      })
    ])
    // Ignore stale responses from a superseded request
    if (currentRequest !== requestId) return
    allBacklogItems.value = backlogData
    inventoryItems.value = inventoryData
  } catch (err) {
    if (currentRequest !== requestId) return
    error.value = t('backlog.loadError') + ': ' + err.message
    console.error('Backlog load error:', err)
  } finally {
    if (currentRequest === requestId) loading.value = false
  }
}

// Reload when warehouse or category filters change
watch([selectedLocation, selectedCategory], loadBacklog)

onMounted(loadBacklog)
</script>

<style scoped>
.empty-state {
  padding: 3rem;
  text-align: center;
}

.empty-text {
  font-size: 1.125rem;
  color: #10b981;
  font-weight: 600;
}

.delay-severe {
  color: #ef4444;
}

.delay-moderate {
  color: #f59e0b;
}
</style>
