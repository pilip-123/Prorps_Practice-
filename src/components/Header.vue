
<template>
  <header class="sticky top-0 z-20 mb-6">
    <div class="rounded-3xl border border-indigo-500/20 bg-white/70 px-4 py-4 shadow-lg shadow-indigo-500/10 backdrop-blur-xl dark:bg-black/5">
      <div class="flex items-center justify-between gap-4">
        <div class="flex min-w-0 items-center gap-3">
          <!-- Vue logo (inline svg via src/assets is also fine; here we use a simple mark for speed) -->
          <div class="grid h-10 w-10 place-items-center rounded-2xl bg-gradient-to-br from-indigo-500/30 to-purple-500/30 ring-1 ring-black/10">
            <span aria-hidden="true" class="text-xl">🟩</span>
          </div>
          <div class="min-w-0">
            <p class="text-xs font-semibold uppercase tracking-widest text-black-200/80">Arangement of student</p>
            <h1 class="truncate text-lg font-semibold text-black-100 sm:text-xl">
              {{ props.title }}
            </h1>
          </div>
        </div>

        <nav class="hidden items-center gap-3 md:flex">
          <a href="#course" class="rounded-full px-4 py-2 text-sm font-semibold text-black-200/90 transition hover:bg-green/5 hover:text-green">Course</a>
          <a href="#stats" class="rounded-full px-4 py-2 text-sm font-semibold text-black-200/90 transition hover:bg-green/5 hover:text-green">Stats</a>
          <a href="#assignments" class="rounded-full px-4 py-2 text-sm font-semibold text-black-200/90 transition hover:bg-green/5 hover:text-green">Assignments</a>
          <a href="#activity" class="rounded-full px-4 py-2 text-sm font-semibold text-black-200/90 transition hover:bg-green/5 hover:text-green">Activity</a>
        </nav>

        <div class="flex items-center gap-3">
          <button
            type="button"
            class="relative inline-flex h-11 w-11 items-center justify-center rounded-2xl border border-white/10 bg-green/5 text-black-200 transition hover:-translate-y-0.5 hover:bg-green/10 hover:shadow-lg hover:shadow-indigo-500/10"
            aria-label="Notifications"
          >
            <span aria-hidden="true">🔔</span>
            <span
              v-if="props.notificationCount > 0"
              class="absolute -right-1 -top-1 grid h-5 min-w-5 place-items-center rounded-full bg-gradient-to-br from-indigo-500 to-purple-500 px-1 text-[11px] font-bold text-green ring-2 ring-black-50"
            >
              {{ badgeText }}
            </span>
          </button>

          <img
            :src="props.avatarUrl"
            :alt="props.avatarAlt"
            class="h-11 w-11 rounded-2xl object-cover ring-1 ring-black/10"
          />
        </div>
      </div>
    </div>
  </header>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  title: { type: String, required: true },
  avatarUrl: { type: String, required: true },
  avatarAlt: { type: String, default: 'Student avatar' },
  notificationCount: { type: Number, default: 3 },
})

const badgeText = computed(() => {
  if (props.notificationCount <= 99) return String(props.notificationCount)
  return '99+'
})
</script>

