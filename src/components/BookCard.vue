<script setup>
defineProps({
  book: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <div class="book-card">
    <div class="book-text">
      <h3 class="book-title">{{ book.title }}</h3>
      <p class="book-author">{{ book.author }}</p>
      <p class="book-description">{{ book.description }}</p>

      <a
        :href="book.link"
        target="_blank"
        class="buy-btn"
        :class="{ disabled: book.isBtnDisabled }"
        :aria-disabled="book.isBtnDisabled"
        @click.prevent="book.isBtnDisabled"
      >
        Buy
      </a>
    </div>

    <img
      :src="book.coverImage"
      :alt="book.title"
      class="book-cover"
    />
  </div>
</template>


<style scoped>
.book-card {
  display: grid;
  grid-template-columns: 1fr 120px;
  gap: 16px;
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 16px;
  width: 90%;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.book-text {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.book-cover {
  width: 120px;
  height: auto;
  border-radius: 4px;
  object-fit: cover;
}

.book-title {
  font-size: 18px;
  font-weight: bold;
  margin: 0;
}

.book-author {
  font-size: 14px;
  color: #555;
  margin: 0;
}

.book-description {
  font-size: 13px;
  color: #666;
  line-height: 1.4;
}

.buy-btn {
  margin-top: 8px;
  padding: 8px 12px;
  width: fit-content;
  background-color: #021d3f;
  color: white;
  border-radius: 4px;
  font-size: 13px;
  text-decoration: none;
  transition: background-color 0.3s;
}

.buy-btn:hover {
  background-color: #104274;
}

.buy-btn.disabled {
  background-color: #ccc;
  color: #666;
  pointer-events: none;
}

</style>