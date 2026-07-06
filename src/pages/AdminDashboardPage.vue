<template>
  <q-page class="admin-dashboard">
    <div class="page-header">
      <div>
        <h1 class="page-title font-display">Dashboard</h1>
        <p class="page-subtitle">Panel de control administrativo</p>
      </div>
      <q-btn
        flat
        dense
        icon="refresh"
        class="refresh-btn"
        @click="fetchEstadisticas"
        :loading="loading"
      />
    </div>

    <div class="ticker-bar glass-card">
      <div class="ticker-container">
        <div class="ticker-track">
          <span class="ticker-content">{{ tickerText }}</span>
          <span class="ticker-content">{{ tickerText }}</span>
        </div>
      </div>
    </div>

    <div class="stats-grid q-mb-lg">
      <div class="stat-card-wrapper" v-if="loading">
        <div class="stat-card stat-hero glass-card shimmer">
          <div class="stat-card-inner">
            <div class="stat-icon-placeholder"></div>
            <div class="stat-body-placeholder">
              <div class="stat-value-placeholder"></div>
              <div class="stat-label-placeholder"></div>
            </div>
          </div>
        </div>
      </div>
      <div class="stat-card-wrapper" v-else>
        <div class="stat-card glass-card glow stat-enter" style="--delay: 0s">
          <div class="stat-card-inner spaced">
            <div class="stat-body">
              <div class="stat-value text-gradient">{{
                stats.usuarios ?? '—'
              }}</div>
              <div class="stat-label">Usuarios Registrados</div>
            </div>
            <div
              class="stat-icon-wrapper"
              style="background: rgba(124, 58, 237, 0.15)"
            >
              <q-icon name="people" color="primary" size="28px" />
            </div>
          </div>
        </div>
      </div>

      <div
        class="stat-card-wrapper"
        v-for="(s, i) in smallStats"
        :key="s.label"
      >
        <div v-if="loading" class="stat-card glass-card shimmer">
          <div class="stat-card-inner">
            <div class="stat-icon-placeholder"></div>
            <div class="stat-body-placeholder">
              <div class="stat-value-placeholder"></div>
              <div class="stat-label-placeholder"></div>
            </div>
          </div>
        </div>
        <div
          v-else
          class="stat-card glass-card stat-enter"
          :style="{ '--delay': `${(i + 1) * 0.1}s` }"
        >
          <div class="stat-card-inner spaced">
            <div class="stat-body">
              <div class="stat-value mono" :style="{ color: s.valueColor }">{{
                s.value
              }}</div>
              <div class="stat-label">{{ s.label }}</div>
            </div>
            <div class="stat-icon-wrapper" :style="{ background: s.bg }">
              <q-icon :name="s.icon" :color="s.color" size="22px" />
            </div>
          </div>
        </div>
      </div>
    </div>

    <div v-if="error" class="error-state glass-card">
      <q-icon name="cloud_off" size="32px" color="negative" />
      <span>No se pudieron cargar las estadísticas</span>
      <q-btn
        flat
        dense
        label="Reintentar"
        color="primary"
        no-caps
        @click="fetchEstadisticas"
      />
    </div>

    <!-- Sección de Gráficos Analíticos -->
    <div class="charts-grid q-mb-lg" v-if="!loading && !error">
      <!-- Card 1: Tendencia Histórica (Line Chart Interactivo) -->
      <div class="chart-card glass-card">
        <div class="chart-header-row">
          <div class="chart-header-title-wrap">
            <h4 class="chart-title font-display">Tendencia Histórica</h4>
            <p class="chart-subtitle">Evolución en tiempo real de métricas clave</p>
          </div>
          <div class="chart-selectors">
            <!-- Selector de Métricas -->
            <div class="metric-selector">
              <button 
                v-for="m in metricOptions" 
                :key="m.value" 
                class="metric-pill"
                :class="{ active: selectedMetric === m.value }"
                @click="selectedMetric = m.value"
              >
                {{ m.label }}
              </button>
            </div>
            <!-- Selector de Periodo -->
            <div class="metric-selector period-selector">
              <button 
                v-for="p in periodOptions" 
                :key="p.value" 
                class="metric-pill"
                :class="{ active: selectedPeriod === p.value }"
                @click="selectedPeriod = p.value"
              >
                {{ p.label }}
              </button>
            </div>
          </div>
        </div>
        <div class="chart-container">
          <svg viewBox="0 0 500 200" class="line-chart-svg">
            <defs>
              <linearGradient id="chart-grad" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" :stop-color="metricColor" stop-opacity="0.4"/>
                <stop offset="100%" :stop-color="metricColor" stop-opacity="0.0"/>
              </linearGradient>
            </defs>
            
            <line x1="40" y1="20" x2="480" y2="20" stroke="rgba(255,255,255,0.05)" />
            <line x1="40" y1="70" x2="480" y2="70" stroke="rgba(255,255,255,0.05)" />
            <line x1="40" y1="120" x2="480" y2="120" stroke="rgba(255,255,255,0.05)" />
            <line x1="40" y1="170" x2="480" y2="170" stroke="rgba(255,255,255,0.1)" />

            <text x="30" y="24" fill="rgba(255,255,255,0.4)" font-size="10" text-anchor="end" class="font-mono">{{ Math.round(maxTrxVal) }}</text>
            <text x="30" y="74" fill="rgba(255,255,255,0.4)" font-size="10" text-anchor="end" class="font-mono">{{ Math.round(maxTrxVal * 0.6) }}</text>
            <text x="30" y="124" fill="rgba(255,255,255,0.4)" font-size="10" text-anchor="end" class="font-mono">{{ Math.round(maxTrxVal * 0.3) }}</text>
            <text x="30" y="174" fill="rgba(255,255,255,0.4)" font-size="10" text-anchor="end" class="font-mono">0</text>

            <!-- Nombres de los Ejes -->
            <text x="40" y="12" fill="rgba(255,255,255,0.35)" font-size="8" font-weight="700" letter-spacing="0.05em" text-anchor="start">↑ CANTIDAD</text>

            <path :d="areaPath" fill="url(#chart-grad)" />
            <path :d="linePath" fill="none" :stroke="metricColor" stroke-width="3" stroke-linecap="round" />
            <circle v-for="(pt, idx) in chartPoints" :key="idx" :cx="pt.x" :cy="pt.y" r="5" :fill="metricColor" stroke="var(--color-bg)" stroke-width="2" />

            <!-- Zonas de Hover transparentes para facilitar la interacción táctil y de mouse -->
            <circle 
              v-for="(pt, idx) in chartPoints" 
              :key="'hover-' + idx" 
              :cx="pt.x" 
              :cy="pt.y" 
              r="15" 
              fill="transparent" 
              style="cursor: pointer"
              @mouseover="activePointIndex = idx"
              @mouseleave="activePointIndex = null"
              @click="activePointIndex = idx"
            />

            <!-- Burbuja emergente (Tooltip) con el valor del punto -->
            <g v-if="activePointIndex !== null" style="pointer-events: none">
              <rect 
                :x="chartPoints[activePointIndex].x - 25" 
                :y="chartPoints[activePointIndex].y - 32" 
                width="50" 
                height="20" 
                rx="5" 
                fill="rgba(15, 23, 42, 0.95)" 
                stroke="var(--color-border)" 
                stroke-width="1.5"
              />
              <text 
                :x="chartPoints[activePointIndex].x" 
                :y="chartPoints[activePointIndex].y - 19" 
                fill="white" 
                font-size="10" 
                font-weight="700" 
                text-anchor="middle"
                class="font-mono"
              >
                {{ chartPoints[activePointIndex].value }}
              </text>
            </g>

            <text v-for="(label, idx) in chartLabels" :key="idx" :x="getXCoordinate(idx, chartLabels.length)" y="185" fill="rgba(255,255,255,0.4)" font-size="10" text-anchor="middle" class="font-mono">
              {{ label }}
            </text>
          </svg>
        </div>
      </div>

      <!-- Card 2: Distribución y Soporte (Donut Chart Interactivo) -->
      <div class="chart-card glass-card">
        <div class="chart-header-row">
          <h4 class="chart-title font-display">Distribución y Soporte</h4>
          <div class="metric-selector">
            <button 
              v-for="d in donutOptions" 
              :key="d.value" 
              class="metric-pill"
              :class="{ active: selectedDonutMetric === d.value }"
              @click="selectedDonutMetric = d.value"
            >
              {{ d.label }}
            </button>
          </div>
        </div>
        <div class="chart-container donut-layout">
          <div class="donut-svg-wrap">
            <svg viewBox="0 0 100 100" class="donut-chart-svg">
              <circle cx="50" cy="50" r="40" fill="none" stroke="rgba(255,255,255,0.05)" stroke-width="12" />
              <circle cx="50" cy="50" r="40" fill="none" :stroke="donutColor1" stroke-width="12" 
                :stroke-dasharray="`${dashActive} 251.3`" stroke-dashoffset="0" />
              <circle cx="50" cy="50" r="40" fill="none" :stroke="donutColor2" stroke-width="12" 
                :stroke-dasharray="`${dashCompleted} 251.3`" :stroke-dashoffset="`-${dashActive}`" />
            </svg>
            <div class="donut-center">
              <span class="donut-center-val">{{ totalActiveItems }}</span>
              <span class="donut-center-label">Total</span>
            </div>
          </div>
          <div class="donut-legend">
            <div class="legend-item">
              <span class="legend-dot" :style="{ background: donutColor1 }"></span>
              <div class="legend-info">
                <span class="legend-name">{{ donutLabel1 }}</span>
                <span class="legend-val">{{ donutValue1 }} ({{ Math.round((donutValue1 / totalActiveItems) * 100) }}%)</span>
              </div>
            </div>
            <div class="legend-item">
              <span class="legend-dot" :style="{ background: donutColor2 }"></span>
              <div class="legend-info">
                <span class="legend-name">{{ donutLabel2 }}</span>
                <span class="legend-val">{{ donutValue2 }} ({{ Math.round((donutValue2 / totalActiveItems) * 100) }}%)</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="activity-section glass-card">
      <h3 class="activity-title font-display">Actividad Reciente</h3>
      <div class="activity-list">
        <div class="activity-item" v-for="(item, i) in activityFeed" :key="i">
          <div class="activity-dot" :style="{ background: item.color }"></div>
          <div class="activity-content">
            <span class="activity-text">{{ item.text }}</span>
            <span class="activity-time">{{ item.time }}</span>
          </div>
        </div>
      </div>
    </div>
  </q-page>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import adminService from '@/services/adminService'

const loading = ref(true)
const error = ref(false)
const stats = ref({})

const smallStats = computed(() => [
  {
    label: 'Ofertas Activas',
    value: stats.value.ofertas ?? '—',
    icon: 'sell',
    color: 'accent',
    valueColor: 'var(--color-accent)',
    bg: 'rgba(34, 211, 238, 0.12)'
  },
  {
    label: 'Transacciones Completadas',
    value: stats.value.transacciones ?? '—',
    icon: 'swap_horiz',
    color: 'positive',
    valueColor: 'var(--color-positive)',
    bg: 'rgba(16, 185, 129, 0.12)'
  },
  {
    label: 'Disputas Pendientes',
    value: stats.value.disputas ?? '—',
    icon: 'gavel',
    color: 'negative',
    valueColor: 'var(--color-negative)',
    bg: 'rgba(244, 63, 94, 0.12)'
  }
])

const tickerText = computed(() => {
  const s = stats.value
  return (
    [
      'ESTADO DE LA PLATAFORMA: OPERATIVO',
      `USUARIOS ACTIVOS: ${s.usuarios ?? '...'}`,
      `OFERTAS: ${s.ofertas ?? '...'}`,
      `TRANSACCIONES COMPLETADAS: ${s.transacciones ?? '...'}`,
      `DISPUTAS PENDIENTES: ${s.disputas ?? '...'}`
    ].join('  •  ') + '  •  '
  )
})

const activityFeed = [
  {
    text: 'Nuevo usuario registrado',
    time: 'hace 2 min',
    color: 'var(--color-primary)'
  },
  {
    text: 'Transacción #1284 completada',
    time: 'hace 8 min',
    color: 'var(--color-positive)'
  },
  {
    text: 'Disputa #42 resuelta',
    time: 'hace 15 min',
    color: 'var(--color-positive)'
  },
  {
    text: 'Nueva oferta creada en el mercado',
    time: 'hace 22 min',
    color: 'var(--color-accent)'
  },
  {
    text: 'Feedback recibido de usuario',
    time: 'hace 35 min',
    color: 'var(--color-warning)'
  },
  {
    text: 'Retiro procesado: S/ 2,500',
    time: 'hace 1 h',
    color: 'var(--color-accent)'
  }
]

const fetchEstadisticas = async () => {
  loading.value = true
  error.value = false
  try {
    const data = await adminService.getEstadisticas()
    stats.value = {
      usuarios:
        data.usuarios ??
        data.totalUsuarios ??
        data.Usuarios ??
        data.usuariosRegistrados ??
        0,
      ofertas:
        data.ofertas ??
        data.totalOfertas ??
        data.Ofertas ??
        data.ofertasActivas ??
        0,
      transacciones:
        data.transacciones ??
        data.totalTransacciones ??
        data.Transacciones ??
        data.transaccionesCompletadas ??
        0,
      disputas:
        data.disputas ??
        data.pendientes ??
        data.Disputas ??
        data.disputasPendientes ??
        0,
      feedback:
        data.feedback ??
        data.feedbackPendientes ??
        data.FeedbackPendientes ??
        0
    }
  } catch (err) {
    console.error('Error loading stats:', err.response?.data ?? err)
    error.value = true
  } finally {
    loading.value = false
  }
}

const selectedMetric = ref('transacciones')
const activePointIndex = ref(null)

const metricOptions = [
  { value: 'usuarios', label: 'Usuarios' },
  { value: 'ofertas', label: 'Ofertas' },
  { value: 'transacciones', label: 'Transacciones' },
  { value: 'disputas', label: 'Disputas' },
  { value: 'feedback', label: 'Feedback' }
]

const metricColor = computed(() => {
  const map = {
    usuarios: 'var(--color-primary)',
    ofertas: 'var(--color-accent)',
    transacciones: 'var(--color-positive)',
    disputas: 'var(--color-negative)',
    feedback: 'var(--color-warning)'
  }
  return map[selectedMetric.value] || 'var(--color-primary)'
})

const currentMetricValue = computed(() => {
  const val = stats.value[selectedMetric.value]
  return typeof val === 'number' ? val : 10
})

const maxTrxVal = computed(() => {
  const val = currentMetricValue.value
  return Math.max(val * 1.5, 10)
})

// Configuración de Periodo (Semana, Mes, Año)
const selectedPeriod = ref('semana')

const periodOptions = [
  { value: 'semana', label: 'Semana' },
  { value: 'mes', label: 'Mes' },
  { value: 'ano', label: 'Año' }
]

const last7Days = computed(() => {
  const days = []
  const locale = 'es-PE'
  for (let i = 6; i >= 0; i--) {
    const d = new Date()
    d.setDate(d.getDate() - i)
    days.push(d.toLocaleDateString(locale, { weekday: 'short' }).replace('.', ''))
  }
  return days
})

const last6Months = computed(() => {
  const months = []
  const locale = 'es-PE'
  for (let i = 5; i >= 0; i--) {
    const d = new Date()
    d.setMonth(d.getMonth() - i)
    const name = d.toLocaleDateString(locale, { month: 'short' }).replace('.', '')
    months.push(name.charAt(0).toUpperCase() + name.slice(1))
  }
  return months
})

const last5Years = computed(() => {
  const years = []
  const currentYear = new Date().getFullYear()
  for (let i = 4; i >= 0; i--) {
    years.push((currentYear - i).toString())
  }
  return years
})

const chartLabels = computed(() => {
  if (selectedPeriod.value === 'semana') {
    return last7Days.value
  } else if (selectedPeriod.value === 'mes') {
    return last6Months.value
  } else {
    return last5Years.value
  }
})

const getXCoordinate = (idx, totalPoints) => {
  const total = totalPoints ?? 7
  if (total <= 1) return 40
  return 40 + idx * ((480 - 40) / (total - 1))
}

const chartPoints = computed(() => {
  const val = currentMetricValue.value
  const baseCurves = {
    semana: {
      usuarios: [0.6, 0.7, 0.75, 0.8, 0.88, 0.95, 1.0],
      ofertas: [0.3, 0.5, 0.4, 0.7, 0.6, 0.85, 1.0],
      transacciones: [0.2, 0.4, 0.3, 0.65, 0.5, 0.8, 1.0],
      disputas: [0.5, 0.8, 0.6, 0.9, 0.4, 0.7, 1.0],
      feedback: [0.4, 0.3, 0.5, 0.6, 0.8, 0.7, 1.0]
    },
    mes: {
      usuarios: [0.3, 0.5, 0.65, 0.8, 0.9, 1.0],
      ofertas: [0.6, 0.8, 0.5, 0.9, 0.7, 1.0],
      transacciones: [0.4, 0.6, 0.5, 0.8, 0.7, 1.0],
      disputas: [0.8, 0.6, 0.9, 0.5, 0.7, 1.0],
      feedback: [0.5, 0.7, 0.6, 0.8, 0.9, 1.0]
    },
    ano: {
      usuarios: [0.1, 0.3, 0.5, 0.8, 1.0],
      ofertas: [0.4, 0.6, 0.7, 0.9, 1.0],
      transacciones: [0.2, 0.5, 0.6, 0.8, 1.0],
      disputas: [0.6, 0.9, 0.8, 0.7, 1.0],
      feedback: [0.3, 0.5, 0.7, 0.8, 1.0]
    }
  }
  
  const periodCurve = baseCurves[selectedPeriod.value] || baseCurves.semana
  const curve = periodCurve[selectedMetric.value] || periodCurve.transacciones
  const values = curve.map(multiplier => Math.round(val * multiplier))
  
  const max = maxTrxVal.value
  return values.map((v, idx) => {
    const x = getXCoordinate(idx, values.length)
    const y = 170 - (v / max) * (170 - 20)
    return { x, y, value: v }
  })
})

const linePath = computed(() => {
  const pts = chartPoints.value
  if (pts.length === 0) return ''
  return pts.reduce((path, pt, idx) => {
    return idx === 0 ? `M ${pt.x} ${pt.y}` : `${path} L ${pt.x} ${pt.y}`
  }, '')
})

const areaPath = computed(() => {
  const pts = chartPoints.value
  if (pts.length === 0) return ''
  const line = linePath.value
  const first = pts[0]
  const last = pts[pts.length - 1]
  return `${line} L ${last.x} 170 L ${first.x} 170 Z`
})

// Configuración de Donut Chart interactivo
const selectedDonutMetric = ref('operaciones')

const donutOptions = [
  { value: 'operaciones', label: 'Operaciones' },
  { value: 'soporte', label: 'Soporte' }
]

const donutColor1 = computed(() => {
  return 'var(--color-primary)'
})

const donutColor2 = computed(() => {
  return selectedDonutMetric.value === 'operaciones' ? 'var(--color-positive)' : 'var(--color-warning)'
})

const donutLabel1 = computed(() => {
  return selectedDonutMetric.value === 'operaciones' ? 'Ofertas Activas' : 'Disputas Pendientes'
})

const donutLabel2 = computed(() => {
  return selectedDonutMetric.value === 'operaciones' ? 'Transacciones Exitosas' : 'Feedback Pendientes'
})

const donutValue1 = computed(() => {
  const o = typeof stats.value.ofertas === 'number' ? stats.value.ofertas : 0
  const d = typeof stats.value.disputas === 'number' ? stats.value.disputas : 0
  return selectedDonutMetric.value === 'operaciones' ? o : d
})

const donutValue2 = computed(() => {
  const t = typeof stats.value.transacciones === 'number' ? stats.value.transacciones : 0
  const f = typeof stats.value.feedback === 'number' ? stats.value.feedback : 0
  return selectedDonutMetric.value === 'operaciones' ? t : f
})

const totalActiveItems = computed(() => {
  const v1 = donutValue1.value
  const v2 = donutValue2.value
  return v1 + v2 || 1
})

const dashActive = computed(() => {
  const v1 = donutValue1.value
  const total = totalActiveItems.value
  return (v1 / total) * 251.3
})

const dashCompleted = computed(() => {
  const v2 = donutValue2.value
  const total = totalActiveItems.value
  return (v2 / total) * 251.3
})

onMounted(fetchEstadisticas)
</script>

<style scoped>
.admin-dashboard {
  padding: 28px 32px;
  max-width: 1200px;
  margin: 0 auto;
}

.page-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 24px;
}

.page-title {
  font-size: 1.5rem;
  font-weight: 700;
  margin: 0 0 4px;
  color: var(--color-text);
}

.page-subtitle {
  font-family: var(--font-body);
  font-size: 0.9rem;
  color: var(--color-text-secondary);
  margin: 0;
}

.refresh-btn {
  color: var(--color-text-muted);
  border-radius: var(--radius-sm);
}

/* Ticker */
.ticker-bar {
  overflow: hidden;
  padding: 10px 0;
  margin-bottom: 24px;
}

.ticker-container {
  overflow: hidden;
  white-space: nowrap;
}

.ticker-track {
  display: inline-block;
  white-space: nowrap;
  animation: ticker-scroll 40s linear infinite;
}

.ticker-content {
  display: inline-block;
  font-family: var(--font-mono);
  font-size: 0.78rem;
  color: var(--color-text-secondary);
  letter-spacing: 0.03em;
}

@keyframes ticker-scroll {
  0% {
    transform: translateX(0);
  }
  100% {
    transform: translateX(-50%);
  }
}

/* Stats */
.stats-grid {
  margin-top: 8px;
  display: grid;
  grid-template-columns: repeat(4, minmax(250px, 1fr));
  gap: 18px;
}

@media (max-width: 959px) {
  .stats-grid {
    grid-template-columns: repeat(2, minmax(240px, 1fr));
  }
}

@media (max-width: 599px) {
  .stats-grid {
    grid-template-columns: 1fr;
  }
}

.stat-card-wrapper {
  width: 100%;
}

.stat-card {
  padding: 24px;
  transition:
    border-color 0.3s ease,
    box-shadow 0.3s ease;
  position: relative;
  overflow: hidden;
  width: 100%;
  min-width: 0;
  box-sizing: border-box;
  min-height: 170px;
  background: rgba(13, 16, 33, 0.88);
  border: 1px solid rgba(124, 58, 237, 0.25);
  border-radius: 24px;
  backdrop-filter: blur(20px);
}

.stat-card::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  padding: 1px;
  background: linear-gradient(
    135deg,
    rgba(124, 58, 237, 0.35),
    rgba(16, 185, 129, 0.15)
  );
  -webkit-mask:
    linear-gradient(#fff 0 0) content-box,
    linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  transition: background 0.4s ease;
  pointer-events: none;
}

.stat-card:hover::before {
  background: linear-gradient(
    135deg,
    var(--color-primary),
    var(--color-accent),
    transparent 70%
  );
}

.stat-card-inner {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 14px;
}

.stat-card-inner.spaced {
  gap: 18px;
}

.stat-hero {
  min-height: 90px;
}

.stat-hero .stat-card-inner {
  gap: 18px;
}

.stat-icon-wrapper {
  width: 52px;
  height: 52px;
  border-radius: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 22px;
  right: 22px;
  flex-shrink: 0;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.12);
}

.stat-hero .stat-icon-wrapper {
  width: 52px;
  height: 52px;
  border-radius: 14px;
}

.stat-body {
  display: flex;
  flex-direction: column;
  gap: 6px;
  min-width: 0;
  padding-right: 80px;
}

.stat-value {
  font-size: 2rem;
  font-weight: 700;
  line-height: 1.05;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.stat-hero .stat-value {
  font-size: 2rem;
}

.stat-value.mono {
  font-family: var(--font-mono);
}

.stat-label {
  font-family: var(--font-body);
  font-size: 0.92rem;
  color: var(--color-text-muted);
  white-space: normal;
  overflow: visible;
  text-overflow: unset;
  font-weight: 600;
  line-height: 1.4;
}

/* Entrance animation */
.stat-enter {
  animation: stat-fade-in 0.5s ease both;
  animation-delay: var(--delay, 0s);
}

@keyframes stat-fade-in {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Shimmer placeholders */
.shimmer .stat-icon-placeholder {
  width: 44px;
  height: 44px;
  border-radius: 12px;
  flex-shrink: 0;
}

.shimmer .stat-body-placeholder {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.shimmer .stat-value-placeholder {
  height: 24px;
  width: 80px;
}

.shimmer .stat-label-placeholder {
  height: 14px;
  width: 120px;
}

/* Error state */
.error-state {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 16px 20px;
  color: var(--color-text-secondary);
  font-size: 0.9rem;
}

/* Activity feed */
.activity-section {
  padding: 20px;
}

.activity-title {
  font-size: 1rem;
  font-weight: 600;
  color: var(--color-text);
  margin: 0 0 16px;
}

.activity-list {
  display: flex;
  flex-direction: column;
  gap: 0;
}

.activity-item {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  padding: 10px 0;
  border-bottom: 1px solid var(--color-border);
}

.activity-item:last-child {
  border-bottom: none;
}

.activity-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  margin-top: 6px;
  flex-shrink: 0;
  box-shadow: 0 0 6px currentColor;
}

.activity-content {
  display: flex;
  flex-direction: column;
  gap: 2px;
  flex: 1;
  min-width: 0;
}

.activity-text {
  font-family: var(--font-body);
  font-size: 0.88rem;
  color: var(--color-text);
}

.activity-time {
  font-family: var(--font-body);
  font-size: 0.75rem;
  color: var(--color-text-muted);
}

@media (max-width: 768px) {
  .admin-dashboard {
    padding: 20px 16px;
  }

  .stat-hero .stat-value {
    font-size: 1.6rem;
  }
}

/* Estilos de los Gráficos Analíticos */
.charts-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

@media (max-width: 1024px) {
  .charts-grid {
    grid-template-columns: 1fr;
  }
}

.chart-card {
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.chart-header-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
}

.chart-header-title-wrap {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.chart-subtitle {
  font-family: var(--font-body);
  font-size: 0.72rem;
  color: var(--color-text-secondary);
  margin: 0;
}

.chart-selectors {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  align-items: center;
}

.period-selector {
  border-color: rgba(255, 255, 255, 0.08);
}

.metric-selector {
  display: flex;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  padding: 2px;
}

.metric-pill {
  background: transparent;
  border: none;
  color: var(--color-text-secondary);
  font-family: var(--font-body);
  font-size: 0.72rem;
  font-weight: 600;
  padding: 6px 12px;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.metric-pill:hover {
  color: var(--color-text);
}

.metric-pill.active {
  background: var(--color-primary);
  color: white;
}

.chart-title {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--color-text);
  margin: 0;
}

.chart-container {
  min-height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.line-chart-svg {
  width: 100%;
  height: auto;
  overflow: visible;
}

.donut-layout {
  display: flex;
  align-items: center;
  justify-content: space-around;
  flex-wrap: wrap;
  gap: 24px;
  padding: 10px 0;
}

.donut-svg-wrap {
  position: relative;
  width: 130px;
  height: 130px;
}

.donut-chart-svg {
  width: 100%;
  height: 100%;
  transform: rotate(-90deg);
  transform-origin: center;
}

.donut-center {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.donut-center-val {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--color-text);
  line-height: 1;
}

.donut-center-label {
  font-size: 0.68rem;
  color: var(--color-text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-top: 2px;
}

.donut-legend {
  display: flex;
  flex-direction: column;
  gap: 12px;
  flex: 1;
  min-width: 180px;
}

.legend-item {
  display: flex;
  align-items: flex-start;
  gap: 10px;
}

.legend-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  margin-top: 4px;
  flex-shrink: 0;
}

.legend-info {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.legend-name {
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--color-text-secondary);
}

.legend-val {
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--color-text);
  font-family: var(--font-mono);
}
</style>
