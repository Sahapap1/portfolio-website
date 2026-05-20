<template>
  <div
    class="rounded-2xl border border-white/10 bg-[#0B0F29]/80 backdrop-blur-sm p-6 sm:p-8 flex flex-col justify-between h-full transition-all duration-300 hover:border-purple-500/30"
  >
    <div>
      <h3 class="text-white text-2xl sm:text-3xl font-bold tracking-tight">
        My tech stack
      </h3>
      <p class="text-gray-400 text-xs sm:text-sm mt-1">
        Technologies I frequently work with.
      </p>
    </div>

    <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-2 lg:grid-cols-3 gap-3 mt-6 sm:mt-8">
      <div class="tech">ReactJS</div>
      <div class="tech">VueJS</div>
      <div class="tech">Express</div>
      <div class="tech">Tailwind</div>
      <div class="tech">JavaScript</div>
      <div class="tech">MySQL</div>
    </div>
  </div>
</template>

<style scoped>

</style>