<script setup>
import NavBar from './components/NavBar.vue'
import Hero from './components/Hero.vue'
import Productive from './components/Productive.vue'
import FAQ from './components/FAQ.vue'
import Testimonial from './components/Testimonial.vue'
import EarlyAccess from './components/EarlyAccess.vue'
import Footer from './components/Footer.vue'
</script>

<template>
  <div class="min-h-screen">
    <NavBar />
    <main>
      <Hero />
      <Productive />
      <FAQ id="faq" />
      <Testimonial id="testimonial" />
      <EarlyAccess id="signin" />
    </main>
    <Footer />
  </div>
</template>

<style>
/* Global styles can be added here if needed, 
   but most are in assets/style.css */
html {
  scroll-behavior: smooth;
}
</style>
