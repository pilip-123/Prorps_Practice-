<script setup>
import { computed } from 'vue'

const props = defineProps({
  title: { type: String, required: true },
  dueDate: { type: String, required: true },
  status: { type: String, required: true, validator: (v) => ['Completed', 'Pending'].includes(v) },
})

const statusMeta = computed(() => {
  if (props.status === 'Completed') {
    return {
      badgeClass: 'bg-emerald-500/15 text-black-100/20 ring-1 ring-emerald-400/20',
      dotClass: 'bg-emerald-400',
    }
  }
  return {
    badgeClass: 'bg-amber-500/15 text-black-100/20 ring-1 ring-amber-400/20',
    dotClass: 'bg-amber-400',
  }
})
</script>

<template>
<article class="group rounded-2xl border border-emerald-500/20 bg-emerald-50/40 p-5 shadow-lg shadow-black/5 backdrop-blur-xl transition hover:-translate-y-1 hover:bg-emerald-50/60 dark:bg-white/5">
    <div class="flex items-start justify-between gap-4">
      <div class="min-w-0">
<h4 class="truncate text-base font-semibold text-black-100 dark:text-black">{{ props.title }}</h4>
<p class="mt-1 text-sm text-black-700 dark:text-black-200/80">Due: <span class="font-semibold text-slate-900 dark:text-black-100">{{ props.dueDate }}</span></p>
      </div>

      <div class="flex items-center gap-2">
        <span :class="['h-2.5 w-2.5 rounded-full', statusMeta.dotClass]" aria-hidden="true"></span>
        <span class="rounded-full px-3 py-2 text-xs font-semibold" :class="statusMeta.badgeClass">
          {{ props.status }}
        </span>
      </div>
    </div>

    <div class="mt-4 h-px w-full bg-white/10"></div>
    <div class="mt-3 flex items-center justify-between">
<span class="text-xs font-semibold text-black-600 dark:text-black-300/70">Vue Props Practice</span>
      <span class="text-xs font-semibold text-black/70 transition group-hover:text-black">Open →</span>
    </div>
  </article>
</template>

