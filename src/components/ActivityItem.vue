
<template>
  <div class="relative flex gap-4">
    <!-- Timeline line / connector -->
    <div class="flex flex-col items-center">
      <div class="h-10 w-10 rounded-2xl border border-red bg-green/5 p-0 grid place-items-center shadow-sm">
        <span class="text-xl" aria-hidden="true">{{ props.icon }}</span>
      </div>

      <div
        v-if="!props.isLast"
        class="mt-2 w-px flex-1 bg-gradient-to-b from-white/20 to-transparent"
        aria-hidden="true"
      ></div>
    </div>

    <div class="pb-6">
      <div class="rounded-2xl bg-white/5 p-4 ring-1 ring-black/10 backdrop-blur-xl">
        <div class="flex items-start justify-between gap-4">
          <div class="min-w-0">
            <p class="font-semibold text-black">{{ props.name }}</p>
            <p class="mt-1 text-sm text-black">{{ props.timestamp }}</p>
          </div>
          <span class="shrink-0 rounded-full px-3 py-2 text-xs font-semibold" :class="toneClass">
            {{ props.tone === 'emerald' ? 'Success' : props.tone === 'amber' ? 'New' : 'Update' }}
          </span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  icon: { type: String, required: true },
  name: { type: String, required: true },
  timestamp: { type: String, required: true },
  tone: { type: String, default: 'indigo' },
  isLast: { type: Boolean, default: false },
})

const toneClass = computed(() => {
  if (props.tone === 'emerald') return 'bg-green-500/10 ring-1 ring-green text-black-100'
  if (props.tone === 'amber') return 'bg-green-500/10 ring-1 ring-green-400/20 text-black-100'
  return 'bg-green-500/20 ring-1 ring-green-400/20 text-black-100'
})
</script>

