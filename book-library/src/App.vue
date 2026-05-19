<template>
  <div>
    <nav>
      <router-link to="/">Главная</router-link>
      <router-link to="/books">Книги</router-link>
    </nav>

    <router-view />
  </div>
</template>

<style scoped>
nav {
  display: flex;
  gap: 15px;
  margin-bottom: 20px;
}

a {
  color: #2c3e50;
}
</style>