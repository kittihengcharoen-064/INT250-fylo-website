<script setup>
import illustration from '../assets/images/illustration-stay-productive.png'
import arrowIcon from '../assets/images/icon-arrow.svg'
</script>

<template>
  <section id="productive" class="py-24 px-6 lg:px-20 bg-main-bg transition-colors duration-300">
    <div class="max-w-6xl mx-auto flex flex-col md:flex-row items-center gap-12 lg:gap-16">
      <!-- Illustration -->
      <div class="flex-1">
        <img :src="illustration" alt="Stay Productive" class="w-full h-auto" />
      </div>

      <!-- Content -->
      <div class="flex-1">
        <h2 class="text-2xl lg:text-4xl leading-tight mb-6">
          Stay productive, wherever you are
        </h2>
        <div class="space-y-4 mb-6 text-text-muted">
          <p>
            Never let location be an issue when accessing your files. Fylo has you covered for all of your file storage needs.
          </p>
          <p>
            Securely share files and folders with friends, family and colleagues for live collaboration. No email attachments required.
          </p>
        </div>

        <a href="#" class="link-accent">
          See how Fylo works
          <img :src="arrowIcon" alt="" class="w-5 h-5 inline-block" />
        </a>
      </div>
    </div>
  </section>
</template>

<style scoped></style>
