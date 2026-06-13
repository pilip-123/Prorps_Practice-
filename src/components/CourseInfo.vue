<template>
  <section id="course" class="mb-6">
    <div class="rounded-3xl border border-indigo-500/20 bg-white/70 p-6 shadow-lg shadow-indigo-500/10 backdrop-blur-xl dark:bg-white/5">
      <div class="flex flex-col gap-5 sm:flex-row sm:items-start sm:justify-between">
        <div class="min-w-0">
          <h2 class="text-xl font-semibold text-black">
            {{ props.courseName }}
          </h2>
          <p class="mt-1 text-sm text-black">
            Instructor: <span class="font-semibold text-black">{{ props.instructor }}</span>
          </p>
        </div>

        <div class="flex items-center gap-3 ">
          <span class="inline-flex items-center gap-2 rounded-full bg-indigo-500/15 px-3 py-2 text-sm font-semibold text-black-100 ring-1 ring-black-400/20">
            <span class="h-2 w-2 rounded-full bg-indigo-400" aria-hidden="true"></span>
            {{ props.progress }}% Progress
          </span>
        </div>
      </div>

      <div class="mt-5">
        <div class="flex items-center justify-between">
          <span class="text-xs font-semibold uppercase tracking-widest text-black-300/70">Learning Progress</span>
          <span class="text-xs font-semibold text-black-200/70">{{ progressWidth }}</span>
        </div>

        <div class="mt-3 h-4 w-full overflow-hidden rounded-full bg-green-200/10 ring-1 ring-black/10">
          <div
            class="h-full rounded-full bg-green-100/10 from-indigo-500 to-purple-500 transition-all duration-1000"
            :style="{ width: progressWidth }"
            aria-label="Course progress"
            role="progressbar"
            :aria-valuenow="props.progress"
            aria-valuemin="0"
            aria-valuemax="100"
          ></div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  courseName: { type: String, required: true },
  instructor: { type: String, required: true },
  progress: { type: Number, required: true, validator: (v) => v >= 0 && v <= 100 },
})

const progressWidth = computed(() => `${props.progress}%`)
</script>

