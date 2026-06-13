<script setup>
import AssignmentCard from './AssignmentCard.vue'

const props = defineProps({
  assignments: {
    type: Array,
    required: true,
    // Expected: { title, dueDate, status }
  },
})
</script>

<template>
  <section id="assignments">
    <div class="mb-4 flex items-end justify-between gap-4">
      <div>
        <h3 class="text-lg font-semibold text-black-100">Assignments</h3>
        <p class="mt-1 text-xs text-black-300/70">Track due dates and completion status.</p>
      </div>
      <span class="rounded-full bg-black/5 px-3 py-2 text-xs font-semibold text-black-200/80 ring-1 ring-green/10">{{ props.assignments.length }} items</span>
    </div>

    <div class="grid gap-4">
      <AssignmentCard
        v-for="a in props.assignments"
        :key="a.title"
        :title="a.title"
        :due-date="a.dueDate"
        :status="a.status"
      />
    </div>
  </section>
</template>

