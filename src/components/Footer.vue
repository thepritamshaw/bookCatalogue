<script setup>
const href = 'https://github.com/thepritamshaw/bookCatalogue'
</script>

<template>
  <footer class="footer">
    <span>"He who must not be named"</span>
    <a :href>GitHub</a>
  </footer>
</template>

<style scoped>
.footer {
  background-color: #1f2937;
  color: #d1d5db;
  padding: 14px 24px 50px 24px;

  display: flex;
  justify-content: center;
  gap: 16px;
  align-items: center;

  font-size: 18px;
}

.footer a {
  color: #e0ecfa;
  font-size: 20px;
  text-decoration: none;
}

.footer a:hover {
  text-decoration: underline;
}
</style>
