<template>
  <div class="reports">
    <div class="page-header">
      <h2>{{ t('reports.title') }}</h2>
      <p>{{ t('reports.description') }}</p>
    </div>

    <div v-if="loading" class="loading" role="status">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error" role="alert">{{ error }}</div>
    <div v-else-if="quarterlyData.length === 0 && monthlyData.length === 0" class="card empty-state">
      {{ t('reports.noData') }}
    </div>
    <div v-else>
      <!-- Quarterly Performance -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('reports.quarterly.title') }}</h3>
        </div>
        <div class="table-container">
          <table class="reports-table">
            <thead>
              <tr>
                <th scope="col">{{ t('reports.quarterly.quarter') }}</th>
                <th scope="col">{{ t('reports.quarterly.totalOrders') }}</th>
                <th scope="col">{{ t('reports.quarterly.totalRevenue') }}</th>
                <th scope="col">{{ t('reports.quarterly.avgOrderValue') }}</th>
                <th scope="col">{{ t('reports.quarterly.fulfillmentRate') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="q in quarterlyData" :key="q.quarter">
                <td><strong>{{ formatQuarter(q.quarter) }}</strong></td>
                <td>{{ formatInteger(q.total_orders) }}</td>
                <td>{{ formatMoney(q.total_revenue) }}</td>
                <td>{{ formatMoney(q.avg_order_value) }}</td>
                <td>
                  <span :class="getFulfillmentClass(q.fulfillment_rate)">
                    {{ formatPercent(q.fulfillment_rate) }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Monthly Trends Chart (custom SVG) -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('reports.trend.title') }}</h3>
        </div>
        <div v-if="chartBars.length === 0" class="empty-state">{{ t('reports.noData') }}</div>
        <div v-else class="chart-container">
          <svg
            :viewBox="`0 0 ${CHART_WIDTH} ${CHART_HEIGHT}`"
            class="trend-chart"
            role="img"
            :aria-label="t('reports.trend.ariaLabel')"
          >
            <g v-for="bar in chartBars" :key="bar.month">
              <rect
                class="trend-bar"
                :x="bar.x"
                :y="bar.y"
                :width="bar.width"
                :height="bar.height"
                rx="3"
                tabindex="0"
                role="img"
                :aria-label="`${bar.label}: ${bar.value}`"
              >
                <title>{{ bar.label }}: {{ bar.value }}</title>
              </rect>
              <text class="trend-label" :x="bar.x + bar.width / 2" :y="CHART_HEIGHT - 8">{{ bar.label }}</text>
            </g>
            <line class="trend-axis" x1="0" :x2="CHART_WIDTH" :y1="BASELINE_Y" :y2="BASELINE_Y" />
          </svg>
        </div>
      </div>

      <!-- Month-over-Month Comparison -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('reports.mom.title') }}</h3>
        </div>
        <div class="table-container">
          <table class="reports-table">
            <thead>
              <tr>
                <th scope="col">{{ t('reports.mom.month') }}</th>
                <th scope="col">{{ t('reports.mom.orders') }}</th>
                <th scope="col">{{ t('reports.mom.revenue') }}</th>
                <th scope="col">{{ t('reports.mom.change') }}</th>
                <th scope="col">{{ t('reports.mom.growthRate') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="row in monthRows" :key="row.month">
                <td><strong>{{ formatMonth(row.month) }}</strong></td>
                <td>{{ formatInteger(row.order_count) }}</td>
                <td>{{ formatMoney(row.revenue) }}</td>
                <td>
                  <span v-if="row.change !== null" :class="getChangeClass(row.change)">
                    {{ formatChange(row.change) }}
                  </span>
                  <span v-else>-</span>
                </td>
                <td>
                  <span v-if="row.change !== null" :class="getChangeClass(row.change)">
                    {{ formatGrowth(row.growth) }}
                  </span>
                  <span v-else>-</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Summary Stats -->
      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-label">{{ t('reports.summary.totalRevenue') }}</div>
          <div class="stat-value">{{ formatMoney(totalRevenue) }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">{{ t('reports.summary.avgMonthlyRevenue') }}</div>
          <div class="stat-value">{{ formatMoney(avgMonthlyRevenue) }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">{{ t('reports.summary.totalOrders') }}</div>
          <div class="stat-value">{{ formatInteger(totalOrders) }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">{{ t('reports.summary.bestQuarter') }}</div>
          <div class="stat-value">{{ bestQuarter ? formatQuarter(bestQuarter) : '-' }}</div>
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
import { formatCurrencyWithDecimals } from '../utils/currency'

const { t, currentLocale, currentCurrency } = useI18n()
const {
  selectedPeriod,
  selectedLocation,
  selectedCategory,
  selectedStatus,
  getCurrentFilters
} = useFilters()

const loading = ref(true)
const error = ref(null)
const quarterlyData = ref([])
const monthlyData = ref([])

// SVG chart geometry (viewBox units)
const CHART_WIDTH = 640
const CHART_HEIGHT = 260
const BASELINE_Y = 232
const CHART_TOP = 12

// BCP 47 tag for Intl formatting, follows the active language
const numberLocale = computed(() => (currentLocale.value === 'ja' ? 'ja-JP' : 'en-US'))

// Guards against out-of-order responses when filters change quickly
let requestId = 0

const loadData = async () => {
  const currentRequest = ++requestId
  loading.value = true
  error.value = null
  try {
    const filters = getCurrentFilters()
    const [quarterly, monthly] = await Promise.all([
      api.getQuarterlyReports(filters),
      api.getMonthlyTrends(filters)
    ])
    // Ignore stale responses from a superseded request
    if (currentRequest !== requestId) return
    quarterlyData.value = quarterly
    monthlyData.value = monthly
  } catch (err) {
    if (currentRequest !== requestId) return
    error.value = t('reports.loadError') + ': ' + err.message
    console.error('Reports load error:', err)
  } finally {
    if (currentRequest === requestId) loading.value = false
  }
}

// Reload whenever any global filter changes (watchers are auto-stopped on unmount)
watch([selectedPeriod, selectedLocation, selectedCategory, selectedStatus], loadData)

onMounted(loadData)

// Summary stats derived from the loaded data
const totalRevenue = computed(() => monthlyData.value.reduce((sum, m) => sum + m.revenue, 0))
const totalOrders = computed(() => monthlyData.value.reduce((sum, m) => sum + m.order_count, 0))
const avgMonthlyRevenue = computed(() =>
  monthlyData.value.length > 0 ? totalRevenue.value / monthlyData.value.length : 0
)
const bestQuarter = computed(() => {
  let best = ''
  let bestRevenue = 0
  for (const q of quarterlyData.value) {
    if (q.total_revenue > bestRevenue) {
      bestRevenue = q.total_revenue
      best = q.quarter
    }
  }
  return best
})

// Month rows with change vs the previous month (null for the first row).
// growth is null when the previous month has no revenue (undefined rate).
const monthRows = computed(() =>
  monthlyData.value.map((m, i) => {
    if (i === 0) return { ...m, change: null, growth: null }
    const prev = monthlyData.value[i - 1].revenue
    return {
      ...m,
      change: m.revenue - prev,
      growth: prev === 0 ? null : ((m.revenue - prev) / prev) * 100
    }
  })
)

// Chart bars computed once per data/locale change instead of per render
const chartBars = computed(() => {
  const data = monthlyData.value
  if (data.length === 0) return []
  const maxRevenue = Math.max(...data.map(m => m.revenue))
  const slot = CHART_WIDTH / data.length
  const barWidth = Math.min(slot * 0.6, 56)
  const plotHeight = BASELINE_Y - CHART_TOP
  return data.map((m, i) => {
    const height = maxRevenue > 0 ? (m.revenue / maxRevenue) * plotHeight : 0
    return {
      month: m.month,
      label: formatMonth(m.month),
      value: formatMoney(m.revenue),
      x: i * slot + (slot - barWidth) / 2,
      y: BASELINE_Y - height,
      width: barWidth,
      height
    }
  })
})

const formatMoney = (usdAmount) =>
  formatCurrencyWithDecimals(usdAmount, currentCurrency.value, 2)

const formatInteger = (n) => n.toLocaleString(numberLocale.value)

const formatPercent = (rate) =>
  rate.toLocaleString(numberLocale.value, { minimumFractionDigits: 1, maximumFractionDigits: 1 }) + '%'

// "2025-03" -> localized short month + 2-digit year; falls back to the raw string if invalid
const formatMonth = (monthStr) => {
  const [year, month] = String(monthStr).split('-').map(Number)
  const date = new Date(Date.UTC(year, month - 1, 1))
  if (!year || !month || isNaN(date.getTime())) return String(monthStr)
  return date.toLocaleDateString(numberLocale.value, { month: 'short', year: '2-digit', timeZone: 'UTC' })
}

// "Q1-2025" -> localized "Q1 2025" / "2025年 Q1"
const formatQuarter = (quarterStr) => {
  const [quarter, year] = String(quarterStr).split('-')
  if (!quarter || !year) return String(quarterStr)
  return t('reports.quarterLabel', { quarter, year })
}

const getFulfillmentClass = (rate) => {
  if (rate >= 90) return 'badge success'
  if (rate >= 75) return 'badge warning'
  return 'badge danger'
}

const getChangeClass = (change) => {
  if (change > 0) return 'positive-change'
  if (change < 0) return 'negative-change'
  return ''
}

const formatChange = (change) => {
  const sign = change > 0 ? '+' : change < 0 ? '-' : ''
  return sign + formatMoney(Math.abs(change))
}

const formatGrowth = (growth) => {
  if (growth === null) return t('reports.notAvailable')
  const sign = growth > 0 ? '+' : ''
  return sign + growth.toLocaleString(numberLocale.value, { minimumFractionDigits: 1, maximumFractionDigits: 1 }) + '%'
}
</script>

<style scoped>
.reports {
  padding: 0;
}

.card {
  background: white;
  border-radius: 12px;
  padding: 1.5rem;
  margin-bottom: 1.5rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.card-header {
  margin-bottom: 1.5rem;
}

.card-title {
  font-size: 1.25rem;
  font-weight: 600;
  color: #0f172a;
  margin: 0;
}

.reports-table {
  width: 100%;
  border-collapse: collapse;
}

.reports-table th {
  white-space: nowrap;
  background: #f8fafc;
  padding: 0.75rem;
  text-align: left;
  font-weight: 600;
  color: #64748b;
  border-bottom: 2px solid #e2e8f0;
}

.reports-table td {
  padding: 0.75rem;
  border-bottom: 1px solid #e2e8f0;
}

.reports-table tr:hover {
  background: #f8fafc;
}

.chart-container {
  padding: 1rem 0;
}

.trend-chart {
  width: 100%;
  height: auto;
  max-height: 300px;
}

.trend-bar {
  fill: #3b82f6;
  transition: fill 0.2s;
}

.trend-bar:hover,
.trend-bar:focus {
  fill: #2563eb;
  outline: none;
}

.trend-axis {
  stroke: #e2e8f0;
  stroke-width: 1;
}

.trend-label {
  font-size: 11px;
  fill: #64748b;
  text-anchor: middle;
}

.empty-state {
  text-align: center;
  padding: 2rem;
  color: #64748b;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
  margin-top: 1.5rem;
}

.stat-card {
  background: white;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  border-left: 4px solid #3b82f6;
}

.stat-label {
  font-size: 0.875rem;
  color: #64748b;
  margin-bottom: 0.5rem;
}

.stat-value {
  font-size: 1.875rem;
  font-weight: 700;
  color: #0f172a;
}

.badge {
  padding: 0.25rem 0.75rem;
  border-radius: 9999px;
  font-size: 0.875rem;
  font-weight: 500;
}

.badge.success {
  background: #dcfce7;
  color: #166534;
}

.badge.warning {
  background: #fef3c7;
  color: #92400e;
}

.badge.danger {
  background: #fee2e2;
  color: #991b1b;
}

.positive-change {
  color: #16a34a;
  font-weight: 600;
}

.negative-change {
  color: #dc2626;
  font-weight: 600;
}

.loading {
  text-align: center;
  padding: 3rem;
  color: #64748b;
}

.error {
  background: #fee2e2;
  color: #991b1b;
  padding: 1rem;
  border-radius: 8px;
  margin: 1rem 0;
}
</style>
