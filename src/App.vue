<script setup>
import Home from './components/Home.vue'
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'
import CustomCursor from './components/CustomCursor.vue'
</script>

<template>
  <CustomCursor />
  <div class="min-h-screen bg-[#16171d] flex flex-col">
    <Header />
    <main class="flex-1">
    <Home />
    </main>
    <Footer />
  </div>
  
</template>

<style>
/* Oculta o cursor nativo apenas em dispositivos com mouse */
@media (hover: hover) and (pointer: fine) {
  * {
    cursor: none !important;
  }
}
</style>
