<template>
  <div class="bg-white p-4 rounded shadow">
    <h3 class="text-gray-500 text-sm">{{ title }}</h3>
    <p class="text-2xl font-bold mt-1">{{ value }}</p>
    <p v-if="change !== undefined" :class="`text-xs mt-1 ${change >= 0 ? 'text-green-500' : 'text-red-500'}`">
      {{ change >= 0 ? '↑' : '↓' }} {{ Math.abs(change) }}% за неделю
    </p>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  value: [String, Number],
  change: Number
})
</script>