<template>
  <div>
    <BookItem
      v-for="book in books"
      :key="book.id"
      :book="book"
    />
  </div>
</template>

<script setup>
import BookItem from './BookItem.vue'

defineProps({
  books: Array
})
</script>