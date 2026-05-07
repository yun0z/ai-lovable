<script setup>
defineProps({
  label: String,
  value: [String, Number],
  icon: String,
  variant: { type: String, default: 'brand' }
})
const fmt = (v) => typeof v === 'number' ? v.toLocaleString('ko-KR') + '원' : v
</script>

<template>
  <div class="card stat-card p-3 h-100">
    <div class="d-flex align-items-center gap-3">
      <div class="icon-wrap" :class="`bg-gradient-${variant}`">
        <i :class="icon"></i>
      </div>
      <div>
        <div class="text-muted small">{{ label }}</div>
        <div class="fs-4 fw-bold">{{ fmt(value) }}</div>
      </div>
    </div>
  </div>
</template>
