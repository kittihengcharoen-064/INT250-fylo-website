<script setup>
import iconAccess from "../assets/images/icon-access-anywhere.svg";
import iconSecurity from "../assets/images/icon-security.svg";
import iconCollaboration from "../assets/images/icon-collaboration.svg";
import iconAnyFile from "../assets/images/icon-any-file.svg";

const features = [
  {
    icon: iconAccess,
    title: "Access your files from anywhere",
    desc: "The ability to use a smartphone, tablet, or computer to access your account means your files follow you everywhere.",
  },
  {
    icon: iconSecurity,
    title: "Security you can trust",
    desc: "2-factor authentication and user-controlled encryption are just a couple of the security features we allow to help secure your files.",
  },
  {
    icon: iconCollaboration,
    title: "Real-time collaboration",
    desc: "Securely share files and folders with friends, family and colleagues for live collaboration. No email attachments required.",
  },
  {
    icon: iconAnyFile,
    title: "Any file, anywhere",
    desc: "Whether you're sharing holidays photos or work documents, Fylo has you covered allowing for all file types to be securely stored and shared.",
  },
];
</script>

<template>
  <section class="relative transition-colors duration-300">
    <!-- Intro Area -->
    <div
      class="pt-48 pb-32 px-6 lg:px-20 flex flex-col items-center text-center relative curvy-divider bg-bottom bg-contain bg-no-repeat"
    >
      <!-- Illustration -->
      <div class="max-w-2xl mb-12 relative z-10">
        <img
          src="../assets/images/illustration-intro.png"
          alt="Fylo Introduction"
          class="w-full h-auto"
        />
      </div>

      <!-- Content -->
      <div class="max-w-3xl relative z-10">
        <h1 class="text-3xl lg:text-5xl leading-tight mb-8">
          All your files in one secure location, accessible anywhere.
        </h1>
        <p
          class="text-lg lg:text-xl mb-10 text-text-muted px-4 max-w-2xl mx-auto"
        >
          Fylo stores all your most important files in one secure location.
          Access them wherever you need, share and collaborate with friends
          family, and co-workers.
        </p>

        <div class="mb-12">
          <button class="btn-primary">Get Started</button>
        </div>
      </div>

     
    </div>

    <!-- Features Area -->
    <div id="features" class="pb-24 px-6 bg-intro-bg lg:px-20 relative z-10">
      <div
        class="max-w-5xl mx-auto grid grid-cols-1 md:grid-cols-2 gap-x-20 gap-y-24"
      >
        <div
          v-for="feature in features"
          :key="feature.title"
          class="flex flex-col items-center text-center"
        >
          <div class="h-16 mb-6 flex items-center justify-center">
            <img :src="feature.icon" :alt="feature.title" class="max-h-full" />
          </div>
          <h3 class="text-xl mb-3 font-bold">{{ feature.title }}</h3>
          <p class="max-w-sm text-text-muted text-sm lg:text-base">
            {{ feature.desc }}
          </p>
        </div>

      </div>
       <!-- Curvy Divider Overlay -->
      <!-- <div
        class="absolute left-0 right-0 w-full h-24 lg:h-96 bg-no-repeat bg-bottom bg-cover curvy-divider pointer-events-none translate-y-px"
      ></div> -->
    </div>
  </section>
</template>

<style scoped>
.curvy-divider {
  background-image: var(--background-image-curvy);
}
</style>
