<template>
  <main class="relative z-10 flex flex-col items-center min-h-[80vh] pb-12">

    <!--PAGE HEADER-->
    <h1 class="text-5xl font-extrabold text-center text-rose-950">
      Tech Stack
    </h1>

    <!--TECH STACK DESIGN-->
    <div class="flex flex-col items-center gap-16 mt-8">

      <section
        v-for="category in techCategories"
        :key="category.title"
        class="flex flex-col items-center"
      >
        <h2 class="text-2xl text-center text-rose-950 font-extrabold">
          {{ category.title }}
        </h2>

        <div class="flex flex-wrap justify-center gap-8 px-10 pt-2 pb-4">
          <Techstack
            v-for="item in category.items"
            :key="item.name"
            :name="item.name"
            :image="item.image"
          />
        </div>
      </section>
    <!--BUTTON TO GO TO GITHUB DEVELOPER ACTIVITY DASHBOARD ECHART PAGE-->
      <NuxtLink to="github-activity-dashboard" class="inline-flex items-center gap-2 bg-rose-900 text-white px-6 py-3 rounded-xl hover:bg-rose-950 hover:-translate-1 transition duration-300 shadow-lg shadow-rose-950/30">
        <PhGithubLogo :size="22" weight="fill" />
        Explore My Github Developer Activity
        <span></span>
      </NuxtLink>
    </div>

  </main>
</template>

<!--PAGE TITLE-->
<script setup>
import { PhGithubLogo } from '@phosphor-icons/vue';


/* LINKED TO TECHSTACK COMPONENTS SO THAT IMAGE AND NAME WILL CHANGE */
const techCategories = [
  {
    title: 'Languages',
    items: [
      { name: 'Java', image: '/images/tech-stack/java.png' },
      { name: 'HTML', image: '/images/tech-stack/html.png' },
      { name: 'CSS', image: '/images/tech-stack/css.png' },
      { name: 'JavaScript', image: '/images/tech-stack/java-script.png' }
    ]
  },
  {
    title: 'Databases',
    items: [
      { name: 'PostgreSQL', image: '/images/tech-stack/postgresql.png' },
      { name: 'MongoDB', image: '/images/tech-stack/mongodb.png' }
    ]
  },
  {
    title: 'Tools',
    items: [
      { name: 'Git', image: '/images/tech-stack/git.png' },
      { name: 'GitHub', image: '/images/tech-stack/git-hub.png' },
      { name: 'VS Code', image: '/images/tech-stack/vscode.png' },
      { name: 'Android Studio', image: '/images/tech-stack/android-studio.png' }
    ]
  }
]

useHead({
  title: 'Tech Stack | Yesha Opon',
})

useSeoMeta({
  title: 'Tech Stack | Yesha Opon',
  description: 'Languages, Databases, and Tools that I use.',
  ogTitle: 'Tech Stack | Yesha Opon',
  ogDescription: 'Languages, Databases, and Tools that I use.',
})
</script>