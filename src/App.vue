
<template>
  <div class="min-h-screen bg-gradient-to-b from-indigo-50 via-white to-purple-50 text-slate-900 dark:from-slate-950 dark:via-slate-950 dark:to-slate-950 dark:text-slate-100">
    <div class="mx-auto max-w-6xl px-4 py-8 sm:px-6 lg:px-8">
      <Header
        title="Student Dashboard"
        :avatar-url="student.avatarUrl"
        avatar-alt="Student avatar"
        :notification-count="3"
      />

      <div class="grid gap-6 lg:grid-cols-12">
        <!-- Left (Desktop): Student Profile -->
        <div class="lg:col-span-3">
          <CourseInfo
            class="lg:hidden"
            :course-name="course.courseName"
            :instructor="course.instructor"
            :progress="course.progress"
          />

          <StudentProfile
            :avatar-url="student.avatarUrl"
            :full-name="student.fullName"
            :email="student.email"
            :batch="student.batch"
            :track="student.track"
          />

          <div class="mt-6 hidden lg:block">
            <CourseInfo
              :course-name="course.courseName"
              :instructor="course.instructor"
              :progress="course.progress"
            />
          </div>
        </div>

        <!-- Middle (Desktop): Assignments -->
        <div class="lg:col-span-5">
          <div class="space-y-6">
            <StatsSection :stats="stats" />
            <AssignmentList :assignments="assignments" />
          </div>
        </div>

        <!-- Right (Desktop): Activity Timeline -->
        <div class="lg:col-span-4">
          <ActivityTimeline :activities="activities" />
        </div>
      </div>

      <Footer />
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import Header from './components/Header.vue'
import CourseInfo from './components/CourseInfo.vue'
import StatsSection from './components/StatsSection.vue'
import StudentProfile from './components/StudentProfile.vue'
import AssignmentList from './components/AssignmentList.vue'
import ActivityTimeline from './components/ActivityTimeline.vue'

import studentAvatar from './assets/hero.png'

// Mock data lives in App.vue per requirements.
const course = {
  courseName: 'Frontend Frameworks (Vue 3)',
  instructor: 'Prof. Evans',
  progress: 60,
}

const student = {
  avatarUrl: studentAvatar,
  fullName: 'Chavy Yom',
  email: 'chavyyom@gmail.com',
  batch: '2026-B',
  track: 'Frontend Development',
}

const stats = computed(() => [
  {
    title: 'Lessons Completed',
    value: '12/20',
    icon: '📚',
    gradientFrom: '#4F46E5',
    gradientTo: '#7C3AED',
  },
  {
    title: 'Exercises Done',
    value: '8/10',
    icon: '🧠',
    gradientFrom: '#7C3AED',
    gradientTo: '#4F46E5',
  },
  {
    title: 'Current Score',
    value: '92%',
    icon: '🏆',
    gradientFrom: '#10B981',
    gradientTo: '#4F46E5',
  },
  {
    title: 'Attendance Rate',
    value: '95%',
    icon: '🗓️',
    gradientFrom: '#F59E0B',
    gradientTo: '#7C3AED',
  },
])

const assignments = [
  {
    title: 'Composition API Quiz',
    dueDate: 'Completed',
    status: 'Completed',
  },
  {
    title: 'Props Lab Exercise',
    dueDate: 'June 15',
    status: 'Pending',
  },
]

const activities = [
  {
    icon: '✅',
    name: 'Submitted Exercise',
    timestamp: '2 mins ago',
    tone: 'emerald',
  },
  {
    icon: '🧪',
    name: 'Quiz Completed',
    timestamp: '1 hour ago',
    tone: 'indigo',
  },
  {
    icon: '✨',
    name: 'New Lesson Unlocked',
    timestamp: 'Today',
    tone: 'amber',
  },
]
</script>


