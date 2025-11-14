<template>
  <div class="min-h-screen bg-gray-100 p-6">
    <h1 class="text-2xl font-bold text-gray-800 mb-6">Аналитическая панель</h1>

    <!-- KPI Cards -->
    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
      <KpiCard title="Выручка" value="₽124,500" :change="12" />
      <KpiCard title="Активные пользователи" value="3,210" :change="5" />
      <KpiCard title="Конверсия" value="4.8%" :change="-2" />
    </div>

    <!-- Chart -->
    <div class="bg-white p-4 rounded shadow">
      <h3 class="text-gray-700 font-medium mb-3">Динамика выручки (последние 7 дней)</h3>
      <div class="chart-container">
        <LineChart :labels="chartLabels" :data="chartData" />
      </div>
    </div>
  </div>
</template>

<script setup>
import KpiCard from './components/KpiCard.vue'
import LineChart from './components/LineChart.vue'

const chartLabels = ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс']
const chartData = [12000, 19000, 15000, 22000, 18000, 25000, 30000]
</script>

<style scoped>
.chart-container {
  height: 300px;
}
</style>