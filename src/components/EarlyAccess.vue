<script setup>
import { ref } from 'vue'

const email = ref('')
const error = ref('')

const validateEmail = () => {
  const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email.value) {
    error.value = 'Email cannot be empty'
  } else if (!re.test(email.value)) {
    error.value = 'Please enter a valid email address'
  } else {
    error.value = ''
    alert('Thank you for signing up!')
    email.value = ''
  }
}
</script>

<template>
  <section class="px-6 lg:px-20 relative z-10 -mb-40 transition-colors duration-300">
    <div class="max-w-4xl mx-auto bg-intro-bg p-10 lg:p-16 rounded-xl shadow-2xl text-center transition-colors duration-300">
      <h2 class="text-2xl lg:text-4xl mb-6">Get early access today</h2>
      <p class="mb-10 text-text-muted max-w-2xl mx-auto">
        It only takes a minute to sign up and our free starter tier is extremely generous. 
        If you have any questions, our support team would be happy to help you.
      </p>

      <form @submit.prevent="validateEmail" class="flex flex-col lg:flex-row gap-6">
        <div class="flex-1 relative">
          <input 
            v-model="email"
            type="email" 
            placeholder="email@example.com" 
            class="w-full px-8 py-4 rounded-full bg-white text-gray-900 border border-gray-200 dark:border-transparent focus:outline-none focus:ring-2 focus:ring-accent-cyan"
            aria-label="Email for early access"
          />
          <p v-if="error" class="text-error-red text-xs mt-2 text-left px-8 absolute">
            {{ error }}
          </p>
        </div>
        <button type="submit" class="btn-primary lg:w-max">
          Get Started For Free
        </button>
      </form>
    </div>
  </section>
</template>

<style scoped></style>
