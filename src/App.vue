<!-- src/App.vue -->
<template>
  <div class="font-sans text-gray-900">
    <Header />
    <Hero />
    <Services />
    <About />
    <Cases />
    <Footer />
  </div>
</template>

<script setup>
import Header from './components/Header.vue'
import Hero from './components/Hero.vue'
import Services from './components/Services.vue'
import About from './components/About.vue'
import Cases from './components/Cases.vue'
import Footer from './components/Footer.vue'
</script>

<style>
/* Можно добавить глобальные стили или просто использовать Tailwind */
</style>
