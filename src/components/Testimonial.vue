<script setup>
import quoteIcon from '../assets/images/bg-quotes.png'
import profile1 from '../assets/images/profile-1.jpg'
import profile2 from '../assets/images/profile-2.jpg'
import profile3 from '../assets/images/profile-3.jpg'

const testimonials = [
  {
    quote: 'Fylo has improved our team productivity by an order of magnitude. Since switching our team has become a well-oiled collaboration machine.',
    avatar: profile1,
    name: 'Satish Patel',
    title: 'Founder & CEO, Huddle'
  },
  {
    quote: 'Fylo has improved our team productivity by an order of magnitude. Since switching our team has become a well-oiled collaboration machine.',
    avatar: profile2,
    name: 'Bruce McKenzie',
    title: 'Founder & CEO, Huddle'
  },
  {
    quote: 'Fylo has improved our team productivity by an order of magnitude. Since switching our team has become a well-oiled collaboration machine.',
    avatar: profile3,
    name: 'Iva Boyd',
    title: 'Founder & CEO, Huddle'
  }
]
</script>

<template>
  <section class="py-24 px-6 lg:px-20 bg-main-bg relative overflow-hidden transition-colors duration-300">
    <div class="max-w-6xl mx-auto relative">
      <!-- Decorative Quote Asset -->
      <img :src="quoteIcon" alt="" class="absolute -top-8 left-2 lg:left-0 w-12 opacity-80" aria-hidden="true" />
      
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
        <div v-for="t in testimonials" :key="t.name" class="card flex flex-col justify-between transition-colors duration-300">
          <p class="text-sm lg:text-base leading-relaxed mb-6 text-text-muted">
            {{ t.quote }}
          </p>
          <div class="flex items-center gap-3">
            <img :src="t.avatar" :alt="t.name" class="w-10 h-10 rounded-full" />
            <div>
              <p class="text-xs lg:text-sm font-bold">{{ t.name }}</p>
              <p class="text-[10px] lg:text-xs text-text-muted opacity-70">{{ t.title }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped></style>
