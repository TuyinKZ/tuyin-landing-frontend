<!-- src/components/Cases.vue -->
<template>
  <section class="py-20 px-6 bg-white" id="cases">
    <div class="max-w-6xl mx-auto text-center">
      <h2 class="text-3xl font-bold text-blue-800 mb-12">
        Жобаларымыз
      </h2>
      <div class="grid md:grid-cols-3 gap-8">
        <div v-for="caseItem in cases" :key="caseItem.title" class="rounded-xl overflow-hidden shadow hover:shadow-lg transition bg-white">
          <div class="bg-gray-100 h-40 flex items-center justify-center text-4xl text-blue-400">
            {{ caseItem.icon }}
          </div>
          <div class="p-5 text-left">
            <h3 class="text-xl font-semibold text-gray-800 mb-2">{{ caseItem.title }}</h3>
            <p class="text-gray-600">{{ caseItem.description }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const cases = [
  {
    icon: '🛍️',
    title: 'Sunqar Market',
    description: 'TikTok пен Instagram-ға бағытталған онлайн сауда платформасы.'
  },
  {
    icon: '🏥',
    title: 'MedCenter CRM',
    description: 'Медициналық мекемелер үшін пациенттерді басқару жүйесі.'
  },
  {
    icon: '🏫',
    title: 'EduPro LMS',
    description: 'Онлайн оқыту платформасы және оқу курстары.'
  }
]
</script>

<style scoped>
/* Стилизация карточек через Tailwind */
</style>
