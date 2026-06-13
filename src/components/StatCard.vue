<script setup>
import { computed } from 'vue'

const props = defineProps({
  title: { type: String, required: true },
  value: { type: String, required: true },
  icon: { type: String, required: true },
  gradientFrom: { type: String, default: 'black' },
  gradientTo: { type: String, default: 'black' },
})

const styleObj = computed(() => ({
  backgroundImage: `linear-gradient(135deg, ${props.gradientFrom}, ${props.gradientTo})`,
}))
</script>

<template>
  <div
    class="group relative rounded-2xl border border-emerald-500/20 bg-black-50/40 p-5 shadow-lg shadow-black/10 backdrop-blur-xl transition hover:-translate-y-1 hover:shadow-emerald-500/20 dark:bg-white/5"
  >
    <div class="absolute inset-0 rounded-2xl opacity-0 transition-opacity duration-300 group-hover:opacity-100" :style="styleObj"></div>
    <div class="relative">
      <div class="flex items-center justify-between gap-4">
        <div class="inline-flex items-center gap-3">
          <div class="grid h-11 w-11 place-items-center rounded-2xl bg-emerald-50/60 ring-1 ring-emerald-500/20 transition group-hover:bg-emerald-50/80 dark:bg-white/10 dark:ring-white/10">
            <span class="text-xl" aria-hidden="true">{{ props.icon }}</span>
          </div>
          <div>
            <p class="text-sm font-semibold text-black-100 dark:text-black-100/90">{{ props.title }}</p>
          </div>
        </div>
        <div class="hidden text-xs font-semibold text-black/80 sm:block">
          <span class="rounded-full bg-emerald-500/15 px-2 py-1 text-black-900 ring-1 ring-emerald-500/30 dark:bg-white/10 dark:text-white dark:ring-white/10">Live</span>
        </div>
      </div>

      <p class="mt-4 text-3xl font-bold tracking-tight text-black-900 dark:text-white">
        {{ props.value }}
      </p>
    </div>
  </div>
</template>

