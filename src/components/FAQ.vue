<script setup>
import FAQItem from './FAQItem.vue'

const faqs = [
  {
    id: '1',
    question: 'How does Fylo keep my files secure?',
    answer: 'Fylo uses 2-factor authentication and user-controlled encryption to ensure your files are only accessible by you. We use industry-standard encryption protocols for data at rest and in transit.'
  },
  {
    id: '2',
    question: 'Can I access my files offline?',
    answer: 'Yes! Fylo offers a desktop app and mobile app that allows you to sync specific folders for offline access. Any changes you make will automatically sync once you’re back online.'
  },
  {
    id: '3',
    question: 'Is there a limit to how many files I can store?',
    answer: 'Our basic plan starts with 100GB of storage. We offer various tiered plans including a "Pro" plan with 1TB and an "Enterprise" plan with unlimited storage for your entire team.'
  },
  {
    id: '4',
    question: 'How do I share files with others?',
    answer: 'Sharing is easy! Just right-click any file or folder and select "Share". You can generate a secure link or invite people directly via email. You can also set permissions like "View Only" or "Can Edit".'
  }
]
</script>

<template>
  <section id="faq" class="py-24 px-6 lg:px-20 bg-main-bg">
    <div class="max-w-3xl mx-auto">
      <h2 class="text-3xl lg:text-4xl text-center mb-6">
        Frequently Asked Questions
      </h2>
      <p class="text-center text-text-muted mb-12 max-w-xl mx-auto">
        Here are some of our FAQs. If you have any other questions you'd like answered please feel free to email us.
      </p>
      <div class="space-y-2">
        <FAQItem 
          v-for="faq in faqs" 
          :key="faq.id"
          :id="faq.id"
          :question="faq.question"
          :answer="faq.answer"
        />
      </div>
    </div>
  </section>
</template>

<style scoped></style>
