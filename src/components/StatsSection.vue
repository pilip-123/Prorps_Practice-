<script setup>
import StatCard from './StatCard.vue'

const props = defineProps({
  stats: {
    type: Array,
    required: true,
    // Expected shape: { title, value, icon, gradientFrom, gradientTo }
  },
})
</script>

<template>
<section id="stats">
  <h3 class="mb-4 text-lg font-semibold text-black-900 dark:text-black-100">Learning Statistics</h3>

    <!-- Mobile: horizontal scroll; Desktop: 4 columns; Tablet: 2 columns -->
    <div class="relative">
      <div
        class="flex gap-4 overflow-x-auto pb-2 [-ms-overflow-style:none] [scrollbar-width:none] [&::-webkit-scrollbar]:hidden sm:grid sm:grid-cols-2 sm:overflow-x-visible"
      >
        <div v-for="stat in props.stats" :key="stat.title" class="min-w-[260px] sm:min-w-0">
          <StatCard
            :title="stat.title"
            :value="stat.value"
            :icon="stat.icon"
            :gradient-from="stat.gradientFrom"
            :gradient-to="stat.gradientTo"
          />
        </div>
      </div>

      <div class="mt-2 text-xs text-black-300/70">Tip: cards scroll horizontally on mobile.</div>
    </div>
  </section>
</template>

