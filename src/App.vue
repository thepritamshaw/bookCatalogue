<script setup>
import Header from './components/Header.vue'
import BookCatalogue from './components/BookCatalogue.vue'
import Footer from './components/Footer.vue'
</script>

<template>
  <div class="app">
    <Header />
    <BookCatalogue />
    <Footer />
  </div>
</template>

<style scoped>
.app {
  display: flex;
  flex-direction: column;
  width: 100%;
  min-height: 100vh;
}
</style>