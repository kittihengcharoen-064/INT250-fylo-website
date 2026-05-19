<script setup>
import logo from '../assets/images/logo-dark-mode.svg'
import locationIcon from '../assets/images/icon-location.svg'
import phoneIcon from '../assets/images/icon-phone.svg'
import emailIcon from '../assets/images/icon-email.svg'
</script>

<template>
  <footer class="pt-60 pb-12 px-6 lg:px-20 bg-footer-bg text-white">
    <div class="max-w-7xl mx-auto">
      <!-- Logo -->
      <div class="mb-12">
        <img :src="logo" alt="Fylo Logo" class="w-32" />
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-12">
        <!-- Contact Info -->

        <div class="space-y-4">
          <div class="flex items-center gap-6">
            <img :src="phoneIcon" alt="" class="w-4" />
            <p class="text-sm opacity-80">+1-543-123-4567</p>
          </div>
          <div class="flex items-center gap-6">
            <img :src="emailIcon" alt="" class="w-4" />
            <p class="text-sm opacity-80">example@fylo.com</p>
          </div>
        </div>

        <!-- Links -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <ul class="space-y-4 text-sm opacity-80">
            <li><a href="#" class="hover:font-bold transition-all">About Us</a></li>
            <li><a href="#" class="hover:font-bold transition-all">Jobs</a></li>
            <li><a href="#" class="hover:font-bold transition-all">Press</a></li>
            <li><a href="#" class="hover:font-bold transition-all">Blog</a></li>
          </ul>
          <ul class="space-y-4 text-sm opacity-80">
            <li><a href="#" class="hover:font-bold transition-all">Contact Us</a></li>
            <li><a href="#" class="hover:font-bold transition-all">Terms</a></li>
            <li><a href="#" class="hover:font-bold transition-all">Privacy</a></li>
          </ul>
        </div>

        <!-- Social Media -->
        <div class="flex justify-center lg:justify-end gap-4">
          <a href="#" class="w-8 h-8 rounded-full border border-white flex items-center justify-center hover:text-accent-cyan hover:border-accent-cyan transition-colors">
            <i class="fab fa-facebook-f text-xs"></i>
          </a>
          <a href="#" class="w-8 h-8 rounded-full border border-white flex items-center justify-center hover:text-accent-cyan hover:border-accent-cyan transition-colors">
            <i class="fab fa-twitter text-xs"></i>
          </a>
          <a href="#" class="w-8 h-8 rounded-full border border-white flex items-center justify-center hover:text-accent-cyan hover:border-accent-cyan transition-colors">
            <i class="fab fa-instagram text-xs"></i>
          </a>
        </div>
      </div>
    </div>
  </footer>
</template>

<style scoped></style>
