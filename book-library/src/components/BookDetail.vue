<template>
  <div v-if="book">
    <h1>{{ book.title }}</h1>
    <p>Автор: {{ book.author }}</p>
    <p>Категория: {{ book.category }}</p>
    <p>{{ book.description }}</p>
    <router-link to="/books">Назад к списку книг</router-link>
  </div>

  <div v-else>
    <h1>Книга не найдена</h1>
    <router-link to="/books">Назад к списку книг</router-link>
  </div>
</template>

<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()

const books = [
  {
    id: 1,
    title: 'Мастер и Маргарита',
    author: 'Михаил Булгаков',
    category: 'Роман',
    description: 'Роман о добре, зле, любви и свободе.'
  },
  {
    id: 2,
    title: 'Преступление и наказание',
    author: 'Фёдор Достоевский',
    category: 'Классика',
    description: 'Роман о преступлении, совести и наказании.'
  },
  {
    id: 3,
    title: 'Гарри Поттер',
    author: 'Джоан Роулинг',
    category: 'Фэнтези',
    description: 'История о юном волшебнике и его друзьях.'
  }
]

const book = books.find(item => item.id === Number(route.params.id))
</script>