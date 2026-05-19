<template>
  <div class="book">
    <h3>{{ book.title }}</h3>
    <p>Автор: {{ book.author }}</p>
    <p>Категория: {{ book.category }}</p>
    <router-link :to="'/books/' + book.id">Подробнее</router-link>
  </div>
</template>

<script setup>
defineProps({
  book: Object
})
</script>

<style scoped>
.book {
  border: 1px solid #ccc;
  padding: 10px;
  margin-bottom: 10px;
}
</style>