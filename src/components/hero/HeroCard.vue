<script setup>
import profileImg from "../../assets/img/profile.png";
</script>

<template>
  <div
    class="rounded-2xl border border-white/10 bg-[#0B0F29]/80 backdrop-blur-sm overflow-hidden p-6 sm:p-8 flex flex-col md:flex-row items-center gap-6 justify-between transition-all duration-300 hover:border-purple-500/30"
  >
    <div class="flex-1 space-y-4 text-center md:text-left">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-purple-500/10 border border-purple-500/20 text-xs text-purple-300 font-medium">
        <span class="w-1.5 h-1.5 rounded-full bg-purple-400 animate-pulse"></span>
        Available for Freelance & Full-time
      </div>
      <h3 class="text-white text-xl sm:text-2xl font-bold leading-relaxed">
        I focus on driving innovation by transforming routine workflows using IT knowledge and modern technologies.
      </h3>
    </div>

    <div class="relative group shrink-0">
      <div class="absolute inset-0 bg-gradient-to-tr from-purple-500 to-cyan-400 rounded-2xl blur opacity-30 group-hover:opacity-50 transition duration-500"></div>
      <div class="relative w-32 h-32 sm:w-40 sm:h-40 md:w-44 md:h-44 rounded-2xl overflow-hidden border border-white/15 bg-darkBlue flex items-center justify-center">
        <img
          :src="profileImg"
          alt="Sahaphap Profile"
          class="w-full h-full object-cover scale-105 group-hover:scale-110 transition duration-500"
        />
      </div>
    </div>
  </div>
</template>