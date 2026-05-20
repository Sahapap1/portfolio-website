<script setup>
import HeroCard from "./HeroCard.vue";
import TechStackCard from "./TechStackCard.vue";
</script>

<template>
  <section id="about" class="pt-10 sm:pt-16">
    <h1
      class="text-white text-3xl sm:text-4xl md:text-5xl lg:text-6xl font-extrabold text-center leading-tight sm:leading-none tracking-tight"
    >
      A showcase of
      <span class="bg-gradient-to-r from-purple-400 via-pink-400 to-purple-500 bg-clip-text text-transparent">
        my work, skills,
        and projects.
      </span>
    </h1>

    <p class="text-center text-gray-400 text-sm sm:text-base md:text-lg mt-4 sm:mt-6 max-w-2xl mx-auto px-4">
      Hi! I'm Sahaphap, a passionate Full-stack Developer.
    </p>

    <div class="mt-10 sm:mt-14 grid grid-cols-1 md:grid-cols-5 gap-6">
      <HeroCard class="md:col-span-3" />
      <TechStackCard class="md:col-span-2" />
    </div>
  </section>
</template>