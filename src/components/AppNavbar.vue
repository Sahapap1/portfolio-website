<template>
  <div class="fixed inset-x-0 top-4 z-50 flex justify-center px-4 sm:px-6">
    <div
      class="w-fit max-w-5xl p-[1px] rounded-2xl bg-linear-[-76deg] from-white/20 to-white/5"
    >
      <nav class="bg-darkBlue/90 backdrop-blur-md rounded-2xl px-4 py-3 sm:px-6 sm:py-4 shadow-xl shadow-black/30 border border-white/5">
        <ul class="flex justify-center items-center gap-6 sm:gap-10 text-xs sm:text-sm font-medium tracking-wide text-gray-300">
          <li>
            <a href="#about" class="transition-all duration-300 hover:text-purple-400 hover:scale-105 inline-block">About</a>
          </li>
          <li>
            <a href="#projects" class="transition-all duration-300 hover:text-purple-400 hover:scale-105 inline-block">Projects</a>
          </li>
          <li>
            <a href="#contact" class="transition-all duration-300 hover:text-purple-400 hover:scale-105 inline-block">Contact</a>
          </li>
        </ul>
      </nav>
    </div>
  </div>
</template>