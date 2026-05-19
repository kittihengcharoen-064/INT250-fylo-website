<script setup>
import { ref, onMounted } from 'vue'

const isDark = ref(false)

onMounted(() => {
  // Check localStorage or system preference
  if (localStorage.getItem('color-theme') === 'dark' || 
      (!localStorage.getItem('color-theme') && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
    isDark.value = true
    document.documentElement.classList.add('dark')
  } else {
    isDark.value = false
    document.documentElement.classList.remove('dark')
  }
})

const toggleDarkMode = () => {
  isDark.value = !isDark.value
  if (isDark.value) {
    document.documentElement.classList.add('dark')
    localStorage.setItem('color-theme', 'dark')
  } else {
    document.documentElement.classList.remove('dark')
    localStorage.setItem('color-theme', 'light')
  }
}
</script>

<template>
  <nav class="flex items-center justify-between p-6 lg:px-20 bg-transparent absolute top-0 left-0 right-0 z-50">
      <a href="#" class="flex items-center gap-2">
        <img v-if="isDark" src="../assets/images/logo-dark-mode.svg" alt="Fylo Logo" class="w-24 lg:w-32" />
        <img v-else src="../assets/images/logo-light-mode.svg" alt="Fylo Logo" class="w-24 lg:w-32" />
      </a>

    <div class="flex items-center gap-6 lg:gap-12">
      <ul class="hidden sm:flex items-center gap-6 lg:gap-12 font-heading">
        <li><a href="#features" class="hover:text-accent-cyan transition-colors">Features</a></li>
        <li><a href="#faq" class="hover:text-accent-cyan transition-colors">FAQs</a></li>
        <li><a href="#testimonial" class="hover:text-accent-cyan transition-colors">Testimonials</a></li>
      </ul>

      <!-- Dark Mode Toggle -->
      <button 
        @click="toggleDarkMode" 
        class="p-2 rounded-lg hover:bg-gray-100 dark:hover:bg-gray-700 transition-colors"
        aria-label="Toggle dark mode"
      >
        <svg v-if="isDark" class="w-6 h-6 text-yellow-400" fill="currentColor" viewBox="0 0 20 20">
          <path d="M10 2a1 1 0 011 1v1a1 1 0 11-2 0V3a1 1 0 011-1zm4 8a4 4 0 11-8 0 4 4 0 018 0zm-.464 4.95l.707.707a1 1 0 001.414-1.414l-.707-.707a1 1 0 00-1.414 1.414zm2.12-10.607a1 1 0 010 1.414l-.706.707a1 1 0 11-1.414-1.414l.707-.707a1 1 0 011.414 0zM17 11a1 1 0 100-2h-1a1 1 0 100 2h1zm-7 4a1 1 0 011 1v1a1 1 0 11-2 0v-1a1 1 0 011-1zM5.05 6.464A1 1 0 106.464 5.05l-.707-.707a1 1 0 00-1.414 1.414l.707.707zm1.414 8.486l-.707.707a1 1 0 01-1.414-1.414l.707-.707a1 1 0 011.414 1.414zM4 11a1 1 0 100-2H3a1 1 0 000 2h1z" fill-rule="evenodd" clip-rule="evenodd"></path>
        </svg>
        <svg v-else class="w-6 h-6 text-gray-700" fill="currentColor" viewBox="0 0 20 20">
          <path d="M17.293 13.293A8 8 0 016.707 2.707a8.001 8.001 0 1010.586 10.586z"></path>
        </svg>
      </button>
    </div>
  </nav>
</template>

<style scoped>
.mask-logo {
  background-color: currentColor;
}
</style>
