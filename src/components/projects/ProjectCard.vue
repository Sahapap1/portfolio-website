<script setup>
defineProps({
  project: Object,
});
</script>

<template>
  <div class="group rounded-2xl border border-white/10 bg-[#0B0F29]/80 backdrop-blur-sm p-4 sm:p-5 flex flex-col justify-between transition-all duration-300 hover:-translate-y-1.5 hover:border-purple-500/30 hover:shadow-2xl hover:shadow-purple-500/5">
    <div>
      <div class="overflow-hidden rounded-xl border border-white/5 relative aspect-[16/10]">
        <img 
          :src="project.image" 
          class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105" 
          :alt="project.title"
        />
      </div>

      <div class="mt-5 space-y-2">
        <h3 class="text-white text-xl sm:text-2xl font-bold tracking-tight group-hover:text-purple-300 transition duration-300">
          {{ project.title }}
        </h3>

        <p class="text-gray-400 text-xs sm:text-sm leading-relaxed">
          {{ project.description }}
        </p>
      </div>
    </div>

    <div class="flex justify-between items-center mt-6 pt-4 border-t border-white/5">
      <div class="flex gap-2">
        <div 
          v-for="tag in project.tags" 
          :key="tag" 
          class="w-8 h-8 rounded-full bg-[#151932] border border-white/10 flex items-center justify-center transition-all duration-300 hover:border-purple-400/50 hover:bg-[#1a1f3d]" 
          :title="tag"
        >
          <!-- SVG for React -->
          <svg v-if="tag === 'React'" class="w-4 h-4 text-cyan-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <ellipse cx="12" cy="12" rx="10" ry="4.5" transform="rotate(30 12 12)" />
            <ellipse cx="12" cy="12" rx="10" ry="4.5" transform="rotate(90 12 12)" />
            <ellipse cx="12" cy="12" rx="10" ry="4.5" transform="rotate(150 12 12)" />
            <circle cx="12" cy="12" r="1.5" fill="currentColor" />
          </svg>
          <!-- SVG for Vue -->
          <svg v-else-if="tag === 'Vue'" class="w-3.5 h-3.5 text-emerald-400" viewBox="0 0 24 24" fill="currentColor">
            <path d="M24,1.61H17.47L12,11.1l-5.47-9.49H0L12,22.39,24,1.61Z" />
            <path d="M17.47,1.61H13.68l-1.68,2.91-1.68-2.91H6.53l5.47,9.49,5.47-9.49Z" fill="#35495e" />
          </svg>
          <!-- SVG for Tailwind -->
          <svg v-else-if="tag === 'Tailwind'" class="w-4 h-4 text-cyan-300" viewBox="0 0 24 24" fill="currentColor">
            <path d="M12 6.036c-2.286 0-3.428 1.142-3.428 3.428 0 2.286 1.142 3.428 3.428 3.428 2.286 0 3.428-1.142 3.428-3.428 0-2.286-1.142-3.428-3.428-3.428zm-6.857 6.857c-2.286 0-3.428 1.143-3.428 3.428 0 2.286 1.142 3.429 3.428 3.429 2.286 0 3.428-1.143 3.428-3.429 0-2.286-1.142-3.428-3.428-3.428z" />
            <path d="M12 1.62c-3.8 0-5.7 1.9-5.7 5.7 0 3.8 1.9 5.7 5.7 5.7 3.8 0 5.7-1.9 5.7-5.7 0-3.8-1.9-5.7-5.7-5.7zm-6.857 6.857c-3.8 0-5.7 1.9-5.7 5.7 0 3.8 1.9 5.7 5.7 5.7 3.8 0 5.7-1.9 5.7-5.7 0-3.8-1.9-5.7-5.7-5.7z" opacity="0.5" />
          </svg>
          <!-- SVG for JavaScript -->
          <svg v-else-if="tag === 'JavaScript'" class="w-3.5 h-3.5 text-yellow-400" viewBox="0 0 24 24" fill="currentColor">
            <path d="M0 0h24v24H0V0zm22.034 18.376c-.186-.77-.732-1.393-1.618-1.741-.652-.244-1.423-.332-2.12-.485-.758-.168-1.503-.323-1.503-.984 0-.308.195-.597.683-.717.378-.09.773-.047 1.14.07.411.132.738.441.879.845h1.794c-.161-1.258-.934-2.247-2.164-2.612-.767-.22-1.589-.232-2.355-.035-1.266.326-2.167 1.25-2.167 2.583 0 1.245.965 1.97 2.215 2.26 1.055.244 2.11.458 2.11 1.251 0 .378-.329.684-.897.777-.525.087-1.05-.032-1.488-.344-.453-.322-.686-.816-.763-1.391h-1.853c.125 1.5.992 2.656 2.457 3.018.825.204 1.705.158 2.502-.132 1.341-.486 2.062-1.472 2.062-2.766zm-9.351.05c-.179-.607-.582-1.127-1.127-1.456-.511-.302-1.126-.412-1.706-.413v4.062c.621.002 1.248-.095 1.8-.403.568-.318.918-.891 1.033-1.508.082-.439.082-.882 0-1.282zm-2.833-4.838v2.102c.451-.013.916-.017 1.365.04.428.056.848.21 1.189.497.551.465.807 1.201.815 1.921.008.71-.237 1.417-.759 1.895-.353.322-.797.51-1.262.556-.445.044-.898.016-1.348.006v1.94c.547.014 1.107.039 1.644-.083 1.006-.23 1.922-.841 2.483-1.72.585-.921.758-2.072.585-3.13-.197-1.2-1.005-2.222-2.06-2.809-.59-.328-1.264-.472-1.939-.472-.373 0-.746.06-1.112.06v.382l.398-.224z" />
          </svg>
          <!-- SVG for HTML5 -->
          <svg v-else-if="tag === 'HTML5'" class="w-3.5 h-3.5 text-orange-500" viewBox="0 0 24 24" fill="currentColor">
            <path d="M1.5 0h21l-1.91 21.563L11.977 24l-8.564-2.438L1.5 0zm17.063 6h-11.17l.252 2.925h10.67l-.504 5.603-3.811 1.054-3.844-1.07-.246-2.512H6.843l.478 5.484 4.679 1.328 4.662-1.305 1.901-11.507z" />
          </svg>
          <!-- SVG for CSS3 -->
          <svg v-else-if="tag === 'CSS3'" class="w-3.5 h-3.5 text-blue-500" viewBox="0 0 24 24" fill="currentColor">
            <path d="M1.5 0h21l-1.91 21.563L11.977 24l-8.564-2.438L1.5 0zm17.063 6H6.582l.252 2.925h10.166l-.504 5.603-3.811 1.054-3.844-1.07-.246-2.512H6.843l.478 5.484 4.679 1.328 4.662-1.305 1.901-11.507z" />
          </svg>
          <span v-else class="text-[9px] text-white font-bold">{{ tag }}</span>
        </div>
      </div>

      <a :href="project.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 text-xs sm:text-sm font-semibold text-purple-400 hover:text-purple-300 transition duration-300 group/btn">
        <span>Check Live Site</span>
        <span class="transform transition-transform duration-300 group-hover/btn:translate-x-1">→</span>
      </a>
    </div>
  </div>
</template>

<style scoped></style>