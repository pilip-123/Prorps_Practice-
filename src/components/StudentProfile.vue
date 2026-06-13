<script setup>
import { computed } from 'vue'
const props = defineProps({
  // kept for backward compatibility, but avatar display now uses the local avatar image
  avatarUrl: { type: String, required: true },
  fullName: { type: String, required: true },
  email: { type: String, required: true },
  batch: { type: String, required: true },
  track: { type: String, required: true },
})

const emailHref = computed(() => `mailto:${props.email}`)
</script>


<template>
  <section aria-label="Student profile">
    <div class="rounded-3xl border border-indigo-500/20 bg-white/70 p-6 shadow-lg shadow-indigo-500/10 backdrop-blur-xl dark:bg-white/5">
      <div class="flex flex-col items-center gap-4 text-center">
        <img :src="props.avatarUrl" :alt="`${props.fullName} avatar`" class="h-24 w-24 rounded-3xl object-cover ring-1 ring-white/10" />

        <div>
          <h3 class="text-xl font-semibold text-black">{{ props.fullName }}</h3>
          <p class="mt-1 text-sm text-black-200/80">
            <a :href="emailHref" class="underline decoration-black/20 underline-offset-4 hover:decoration-white/60">{{ props.email }}</a>
          </p>
        </div>

        <div class="flex flex-wrap justify-center gap-2">
          <span class="rounded-full bg-indigo-500/15 px-3 py-2 text-xs font-semibold text-black-100/20 ring-1 ring-indigo-400/20">
            Batch {{ props.batch }}
          </span>
          <span class="rounded-full bg-purple-500/15 px-3 py-2 text-xs font-semibold text-black-100/20 ring-1 ring-purple-400/20">
            {{ props.track }}
          </span>
        </div>

        <p class="mt-2 text-xs text-black-300/70">
          Your progress is updated in real-time as you complete assignments.
        </p>
      </div>

      <div class="mt-6 grid grid-cols-2 gap-3">
        <div class="rounded-2xl border border-white/10 bg-white/5 p-4">
          <p class="text-xs font-semibold uppercase tracking-widest text-black-300/70">Current focus</p>
          <p class="mt-2 text-sm font-semibold text-black">Props & State</p>
        </div>
        <div class="rounded-2xl border border-white/10 bg-white/5 p-4">
          <p class="text-xs font-semibold uppercase tracking-widest text-black-300/70">Learning mode</p>
          <p class="mt-2 text-sm font-semibold text-black">Project-based</p>
        </div>
      </div>
    </div>
  </section>
</template>

