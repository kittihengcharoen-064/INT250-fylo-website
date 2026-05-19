<script setup>
import { ref } from 'vue'

const props = defineProps({
  question: String,
  answer: String,
  id: String
})

const isOpen = ref(false)

const toggle = () => {
  isOpen.value = !isOpen.value
}
</script>

<template>
  <div class="border-b border-gray-200 dark:border-gray-700">
    <button
      @click="toggle"
      class="w-full flex items-center justify-between py-6 text-left focus:outline-none group"
      :aria-expanded="isOpen"
      :aria-controls="`faq-answer-${id}`"
    >
      <span class="text-lg font-medium group-hover:text-accent-cyan transition-colors">
        {{ question }}
      </span>
      <svg
        class="w-6 h-6 transition-transform duration-300"
        :class="{ 'rotate-180': isOpen }"
        fill="none"
        stroke="currentColor"
        viewBox="0 0 24 24"
      >
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
      </svg>
    </button>
    <div
      :id="`faq-answer-${id}`"
      v-show="isOpen"
      class="pb-6 transition-all duration-300"
      role="region"
    >
      <p class="text-text-muted leading-relaxed">
        {{ answer }}
      </p>
    </div>
  </div>
</template>

<style scoped></style>
