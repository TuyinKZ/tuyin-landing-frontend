<!-- src/components/Header.vue -->
<template>
  <header class="flex justify-between items-center px-8 py-4 shadow-md bg-white">
    <div class="text-2xl font-bold text-blue-600">
      TÜÝIN
    </div>
    <nav class="hidden md:flex gap-6 text-gray-700 font-medium">
      <a href="#services" class="hover:text-blue-600">Қызметтер</a>
      <a href="#about" class="hover:text-blue-600">Біз туралы</a>
      <a href="#cases" class="hover:text-blue-600">Кейстер</a>
      <a href="#contact" class="hover:text-blue-600">Байланыс</a>
    </nav>
    <button class="md:hidden text-blue-600">
      ☰
    </button>
  </header>
</template>

<script setup>
// навигация пока статичная
</script>

<style scoped>
/* можно позже добавить меню-бургер */
</style>
