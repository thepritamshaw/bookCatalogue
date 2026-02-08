<script setup>
const heading = 'Harry Potter Book Catalogue'
import logo from '@/assets/HPfullLogo.webp'
</script>

<template>
  <header class="header">
    <img :src="logo" alt="Harry Potter Logo" class="header-logo" />
    <h1 class="header-title">{{ heading }}</h1>
  </header>
</template>

<style scoped>
.header {
  background-color: #151d25;
  color: white;
  padding: 20px;
  text-align: center;
}

.header-logo {
  max-width: 180px;
  height: auto;
  margin-bottom: 12px;
}

.header-title {
  margin: 0;
  font-size: 32px;
}
</style>
