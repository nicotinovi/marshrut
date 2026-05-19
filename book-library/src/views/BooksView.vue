<template>
  <div>
    <h1>Список книг</h1>

    <AddBook @add-book="addBook" />

    <CategoryFilter
      :categories="categories"
      @filter-category="filterCategory"
    />

    <BookList :books="filteredBooks" />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import BookList from '../components/BookList.vue'
import AddBook from '../components/AddBook.vue'
import CategoryFilter from '../components/CategoryFilter.vue'

const books = ref([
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
])

const selectedCategory = ref('Все')

const categories = computed(() => {
  return ['Все', ...new Set(books.value.map(book => book.category))]
})

const filteredBooks = computed(() => {
  if (selectedCategory.value === 'Все') {
    return books.value
  }

  return books.value.filter(book => book.category === selectedCategory.value)
})

function filterCategory(category) {
  selectedCategory.value = category
}

function addBook(book) {
  books.value.push({
    id: Date.now(),
    ...book
  })
}
</script>