<script setup>
import BookCard from './BookCard.vue'

import book1 from '@/assets/book1.jpg'
import book2 from '@/assets/book2.jpg'
import book3 from '@/assets/book3.jpg'
import book4 from '@/assets/book4.jpg'
import book5 from '@/assets/book5.jpg'
import book6 from '@/assets/book6.jpg'
import book7 from '@/assets/book7.jpg'

const books = [
  {
    title: "Harry Potter and the Philosopher's Stone",
    author: 'J. K. Rowling',
    coverImage: book1,
    description: 'Harry discovers he is a wizard and begins his journey at Hogwarts.',
    link: 'https://www.amazon.in/Harry-Potter-Philosophers-Stone-Rowling-ebook/dp/B019PIOJYU',
    isBtnDisabled: true
  },
  {
    title: "Harry Potter and the Chamber of Secrets",
    author: 'J. K. Rowling',
    coverImage: book2,
    description: 'A dark force is unleashed within Hogwarts, petrifying students.',
    link: 'https://www.amazon.in/Harry-Potter-Chamber-Secrets-Rowling-ebook/dp/B019PIOJY0',
    isBtnDisabled: false
  },
  {
    title: 'Harry Potter and the Prisoner of Azkaban',
    author: 'J. K. Rowling',
    coverImage: book3,
    description: "A dangerous prisoner escapes Azkaban with ties to Harry's past.",
    link: 'https://www.amazon.in/Harry-Potter-Prisoner-Azkaban-Rowling-ebook/dp/B019PIOJZ4',
    isBtnDisabled: false
  },
  {
    title: 'Harry Potter and the Goblet of Fire',
    author: 'J. K. Rowling',
    coverImage: book4,
    description: 'Harry is forced into the deadly Triwizard Tournament.',
    link: 'https://www.amazon.in/Harry-Potter-Goblet-Fire-Rowling-ebook/dp/B019PIOJWW',
    isBtnDisabled: false
  },
  {
    title: 'Harry Potter and the Order of the Phoenix',
    author: 'J. K. Rowling',
    coverImage: book5,
    description: 'Harry faces denial, rebellion, and growing darkness.',
    link: 'https://www.amazon.in/Harry-Potter-Order-Phoenix-Rowling-ebook/dp/B019PIOJV8',
    isBtnDisabled: true
  },
  {
    title: 'Harry Potter and the Half-Blood Prince',
    author: 'J. K. Rowling',
    coverImage: book6,
    description: "Secrets of Voldemort's past begin to surface.",
    link: 'https://www.amazon.in/Harry-Potter-Half-Blood-Prince-Rowling-ebook/dp/B019PIOJZE',
    isBtnDisabled: true
  },
  {
    title: 'Harry Potter and the Deathly Hallows',
    author: 'J. K. Rowling',
    coverImage: book7,
    description: 'The final battle between good and evil.',
    link: 'https://www.amazon.in/Harry-Potter-Deathly-Hallows-Rowling-ebook/dp/B019PIOJVI',
    isBtnDisabled: true
  }
]
</script>

<template>
  <div class="catalogue">
    <BookCard
      v-for="book in books"
      :key="book.title"
      :book="book"
    />
  </div>
</template>

<style>
.catalogue {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
  margin: 0 auto;
  padding: 24px;
}

@media (max-width: 768px) {
  .catalogue {
    grid-template-columns: 1fr;
  }
}
</style>
