<template>
  <div class="book-list">
    <h2>Daftar Buku</h2>
    <div class="books">
      <BookItem
        v-for="book in books"
        :key="book.id"
        :book="book"
        @add-to-cart="$emit('add-to-cart', $event)"
      />
    </div>
  </div>
</template>

<script>
import BookItem from './BookItem.vue';

export default {
  name: 'BookList',
  components: {
    BookItem,
  },
  props: {
    books: {
      type: Array,
      required: true,
    },
  },
};
</script>

<style scoped>
.book-list h2 {
  font-size: 1.5rem;
  color: #2c3e50;
  margin-bottom: 20px;
  border-bottom: 3px solid #3498db;
  display: inline-block;
  padding-bottom: 5px;
}

.books {
  display: grid;
  /* Grid otomatis: Mengisi kolom sebanyak mungkin dengan minimal lebar 220px */
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
}
</style>