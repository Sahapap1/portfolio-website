<script setup>
import AppNavbar from './components/AppNavbar.vue';
import HeroSection from "./components/hero/HeroSection.vue";
import ProjectsSection from "./components/projects/ProjectsSection.vue";
import FooterSection from "./components/footer/FooterSection.vue";
</script>

<template>
  <main class="relative min-h-screen overflow-x-hidden bg-darkBlue text-white pt-28">
    <div class="pointer-events-none absolute left-1/2 top-0 h-[280px] w-[280px] sm:h-[480px] sm:w-[480px] -translate-x-1/2 rounded-full bg-purple-500/10 blur-3xl" />
    <div class="pointer-events-none absolute right-0 top-32 h-[250px] w-[250px] sm:h-[420px] sm:w-[420px] rounded-full bg-cyan-400/10 blur-3xl" />

    <AppNavbar />
    
    <div class="max-w-5xl mx-auto w-full px-4 sm:px-6 lg:px-8 relative z-10">
      <HeroSection />
      <ProjectsSection />
      <FooterSection />
    </div>
  </main>
</template>

<style scoped></style>

