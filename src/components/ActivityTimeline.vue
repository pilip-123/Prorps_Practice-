<script setup>
import ActivityItem from './ActivityItem.vue'

const props = defineProps({
  activities: {
    type: Array,
    required: true,
    // Expected: { icon, name, timestamp, tone }
  },
})
</script>

<template>
  <section id="activity">
    <div class="rounded-3xl border border-white/10 bg-white/5 p-4 shadow-lg shadow-indigo-500/10 backdrop-blur-xl">
      <div class="relative">
        <div class="space-y-0">
          <ActivityItem
            v-for="(item, idx) in props.activities"
            :key="item.name"
            :icon="item.icon"
            :name="item.name"
            :timestamp="item.timestamp"
            :tone="item.tone"
            :is-last="idx === props.activities.length - 1"
          />
        </div>
      </div>
    </div>
  </section>
</template>

