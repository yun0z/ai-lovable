<script setup>
import { onMounted, ref, computed } from 'vue'
import { useTransactionStore } from '../stores/transactions'

const store = useTransactionStore()
onMounted(() => store.fetchAll())

const filter = ref('all')
const search = ref('')

const filtered = computed(() => {
  return store.transactions.filter(t => {
    const matchType = filter.value === 'all' || t.type === filter.value
    const q = search.value.toLowerCase()
    const matchSearch = !q || t.category.toLowerCase().includes(q) || t.memo.toLowerCase().includes(q)
    return matchType && matchSearch
  })
})

const fmt = (v) => v.toLocaleString('ko-KR') + '원'

const onDelete = async (id) => {
  if (confirm('정말 삭제하시겠습니까?')) await store.removeTransaction(id)
}
</script>

<template>
  <h2 class="mb-4 fw-bold"><i class="fa-solid fa-list-ul me-2 text-primary"></i>거래 내역</h2>

  <div class="card chart-card p-3 mb-3">
    <div class="row g-2">
      <div class="col-md-6">
        <div class="input-group">
          <span class="input-group-text bg-white"><i class="fa-solid fa-magnifying-glass"></i></span>
          <input v-model="search" class="form-control" placeholder="카테고리/메모 검색"/>
        </div>
      </div>
      <div class="col-md-6">
        <div class="btn-group w-100">
          <button @click="filter='all'" class="btn" :class="filter==='all'?'btn-primary':'btn-outline-primary'">전체</button>
          <button @click="filter='income'" class="btn" :class="filter==='income'?'btn-success':'btn-outline-success'"><i class="fa-solid fa-plus me-1"></i>수입</button>
          <button @click="filter='expense'" class="btn" :class="filter==='expense'?'btn-danger':'btn-outline-danger'"><i class="fa-solid fa-minus me-1"></i>지출</button>
        </div>
      </div>
    </div>
  </div>

  <div class="card chart-card p-3">
    <div class="table-responsive">
      <table class="table tx-table align-middle">
        <thead>
          <tr class="text-muted small">
            <th>날짜</th><th>구분</th><th>카테고리</th><th>메모</th><th class="text-end">금액</th><th></th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="t in filtered" :key="t.id">
            <td>{{ t.date }}</td>
            <td>
              <span class="badge" :class="t.type==='income'?'bg-success':'bg-danger'">
                {{ t.type === 'income' ? '수입' : '지출' }}
              </span>
            </td>
            <td><span class="badge badge-cat">{{ t.category }}</span></td>
            <td class="text-muted">{{ t.memo }}</td>
            <td class="text-end" :class="t.type==='income'?'amount-income':'amount-expense'">
              {{ t.type === 'income' ? '+' : '-' }}{{ fmt(t.amount) }}
            </td>
            <td class="text-end">
              <button class="btn btn-sm btn-outline-danger" @click="onDelete(t.id)">
                <i class="fa-solid fa-trash"></i>
              </button>
            </td>
          </tr>
          <tr v-if="!filtered.length">
            <td colspan="6" class="text-center text-muted py-4">결과가 없습니다.</td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="text-muted small">총 {{ filtered.length }}건</div>
  </div>
</template>
