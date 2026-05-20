<script setup>
import ProjectCard from "./ProjectCard.vue";

import project1 from "../../assets/img/project-img/project1.png";
import project2 from "../../assets/img/project-img/project2.png";
import project3 from "../../assets/img/project-img/project3.png";

const projects = [
  {
    title: "Pizza Company UI Clone",
    description: "A detailed responsive user interface clone of The Pizza Company web application.",
    image: project1,
    link: "https://pizza-company-clone-ui.vercel.app/",
    tags: ["HTML5", "CSS3", "JavaScript"]
  },
  {
    title: "Game shoot-an-alien",
    description: "An interactive arcade web game where players shoot incoming alien spaceships.",
    image: project2,
    link: "https://int-250-shoot-an-alien.vercel.app/",
    tags: ["Vue", "Tailwind", "JavaScript"]
  },
  {
    title: "Learn - Space Exploration",
    description: "An educational web application showcasing interactive space, planet, and galaxy details.",
    image: project3,
    link: "https://int-250-learn-space.vercel.app/",
    tags: ["Vue", "Tailwind", "JavaScript"]
  },
];
</script>

<template>
  <section id="projects" class="pt-20 sm:pt-28">
    <h2
      class="text-white text-3xl sm:text-4xl md:text-5xl font-extrabold text-center tracking-tight"
    >
      A small selection of
      <span class="bg-gradient-to-r from-purple-400 via-pink-400 to-purple-500 bg-clip-text text-transparent">
        recent projects
      </span>
    </h2>

    <div class="mt-10 sm:mt-16 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 md:gap-8">
      <ProjectCard
        v-for="project in projects"
        :key="project.title"
        :project="project"
        :link="project.link"
      />
    </div>
  </section>
</template>