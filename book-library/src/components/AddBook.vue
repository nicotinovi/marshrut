<template>
  <form @submit.prevent="submitBook">
    <input v-model="title" placeholder="Название книги">
    <input v-model="author" placeholder="Автор">
    <input v-model="category" placeholder="Категория">
    <textarea v-model="description" placeholder="Описание"></textarea>
    <button type="submit">Добавить книгу</button>
  </form>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add-book'])

const title = ref('')
const author = ref('')
const category = ref('')
const description = ref('')

function submitBook() {
  emit('add-book', {
    title: title.value,
    author: author.value,
    category: category.value,
    description: description.value
  })

  title.value = ''
  author.value = ''
  category.value = ''
  description.value = ''
}
</script>

<style scoped>
form {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 20px;
}

input,
textarea,
button {
  padding: 8px;
}
</style>