<script setup>
import { onMounted, computed } from 'vue'
import { GChart } from 'vue-google-charts'
import { useTransactionStore } from '../stores/transactions'
import StatCard from '../components/StatCard.vue'

const store = useTransactionStore()
onMounted(() => store.fetchAll())

const fmt = (v) => v.toLocaleString('ko-KR') + '원'

// Google Charts 데이터
const pieData = computed(() => {
  const rows = Object.entries(store.expenseByCategory).map(([k, v]) => [k, v])
  return [['카테고리', '금액'], ...rows]
})
const pieOptions = {
  title: '카테고리별 지출',
  pieHole: 0.45,
  chartArea: { width: '90%', height: '80%' },
  colors: ['#4f46e5','#06b6d4','#10b981','#f59e0b','#ef4444','#8b5cf6','#ec4899','#14b8a6','#f97316','#64748b'],
  legend: { position: 'right', textStyle: { fontSize: 12 } }
}

const barData = computed(() => {
  const rows = store.monthlySummary.map(m => [m.month, m.income, m.expense])
  return [['월', '수입', '지출'], ...rows]
})
const barOptions = {
  title: '월별 수입/지출',
  colors: ['#10b981', '#ef4444'],
  chartArea: { width: '85%', height: '70%' },
  legend: { position: 'top' },
  bar: { groupWidth: '60%' }
}

const lineData = computed(() => {
  let bal = 0
  const rows = store.monthlySummary.map(m => {
    bal += (m.income - m.expense)
    return [m.month, bal]
  })
  return [['월', '누적 잔액'], ...rows]
})
const lineOptions = {
  title: '잔액 추이',
  colors: ['#6366f1'],
  chartArea: { width: '85%', height: '70%' },
  legend: { position: 'none' },
  curveType: 'function'
}
</script>

<template>
  <div v-if="store.loading" class="text-center py-5">
    <div class="spinner-border text-primary"></div>
    <p class="mt-2 text-muted">데이터 로딩 중...</p>
  </div>
  <div v-else-if="store.error" class="alert alert-danger">
    <i class="fa-solid fa-triangle-exclamation me-2"></i>
    json-server 연결 실패: {{ store.error }} <br/>
    <small>터미널에서 <code>npm run server</code> 를 실행했는지 확인하세요.</small>
  </div>
  <template v-else>
    <h2 class="mb-4 fw-bold"><i class="fa-solid fa-chart-pie me-2 text-primary"></i>대시보드</h2>

    <div class="row g-3 mb-4">
      <div class="col-md-6 col-xl-3">
        <StatCard label="총 수입" :value="store.totalIncome" icon="fa-solid fa-arrow-trend-up" variant="income"/>
      </div>
      <div class="col-md-6 col-xl-3">
        <StatCard label="총 지출" :value="store.totalExpense" icon="fa-solid fa-arrow-trend-down" variant="expense"/>
      </div>
      <div class="col-md-6 col-xl-3">
        <StatCard label="잔액" :value="store.balance" icon="fa-solid fa-sack-dollar" variant="balance"/>
      </div>
      <div class="col-md-6 col-xl-3">
        <StatCard label="거래 건수" :value="store.txCount + '건'" icon="fa-solid fa-receipt" variant="brand"/>
      </div>
    </div>

    <div class="row g-3 mb-4">
      <div class="col-lg-7">
        <div class="card chart-card p-3">
          <GChart type="ColumnChart" :data="barData" :options="barOptions" :resize-debounce="50" style="height: 340px;"/>
        </div>
      </div>
      <div class="col-lg-5">
        <div class="card chart-card p-3">
          <GChart type="PieChart" :data="pieData" :options="pieOptions" :resize-debounce="50" style="height: 340px;"/>
        </div>
      </div>
    </div>

    <div class="row g-3">
      <div class="col-lg-7">
        <div class="card chart-card p-3">
          <GChart type="AreaChart" :data="lineData" :options="lineOptions" :resize-debounce="50" style="height: 320px;"/>
        </div>
      </div>
      <div class="col-lg-5">
        <div class="card chart-card p-3">
          <h6 class="fw-bold mb-3"><i class="fa-solid fa-clock-rotate-left me-2 text-primary"></i>최근 거래</h6>
          <ul class="list-group list-group-flush">
            <li v-for="t in store.recent" :key="t.id" class="list-group-item d-flex justify-content-between align-items-center px-0">
              <div>
                <span class="badge badge-cat me-2">{{ t.category }}</span>
                <small class="text-muted">{{ t.date }}</small>
                <div class="small">{{ t.memo }}</div>
              </div>
              <span :class="t.type === 'income' ? 'amount-income' : 'amount-expense'">
                {{ t.type === 'income' ? '+' : '-' }}{{ fmt(t.amount) }}
              </span>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </template>
</template>
