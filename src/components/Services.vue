<!-- src/components/Services.vue -->
<template>
  <section class="py-20 px-6 bg-white" id="services">
    <div class="max-w-6xl mx-auto text-center">
      <h2 class="text-3xl font-bold text-blue-800 mb-12">
        Қызметтеріміз
      </h2>
      <div class="grid md:grid-cols-3 gap-10">
        <div v-for="service in services" :key="service.title" class="bg-blue-50 p-6 rounded-xl shadow hover:shadow-lg transition">
          <div class="text-4xl mb-4 text-blue-600">
            {{ service.icon }}
          </div>
          <h3 class="text-xl font-semibold mb-2 text-gray-900">
            {{ service.title }}
          </h3>
          <p class="text-gray-600">
            {{ service.description }}
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const services = [
  {
    icon: '💻',
    title: 'Веб-сайт әзірлеу',
    description: 'Бизнесіңізге арналған заманауи, мобильге ыңғайлы сайттар.'
  },
  {
    icon: '📱',
    title: 'Мобильді қосымшалар',
    description: 'iOS және Android үшін кросс-платформалы шешімдер.'
  },
  {
    icon: '☁️',
    title: 'Бұлтты шешімдер',
    description: 'DevOps, хостинг және серверлік инфрақұрылымды орнату.'
  },
  {
    icon: '🔒',
    title: 'Киберқауіпсіздік',
    description: 'Бизнесіңізді ішкі және сыртқы қауіптерден қорғаңыз.'
  },
  {
    icon: '🧠',
    title: 'AI/ML жобалар',
    description: 'Жасанды интеллект пен машиналық оқыту негізінде шешімдер.'
  },
  {
    icon: '🧭',
    title: 'IT консалтинг',
    description: 'Жобалық басқару, аудит және стратегия.'
  }
]
</script>

<style scoped>
/* Responsive layout is handled via Tailwind */
</style>
