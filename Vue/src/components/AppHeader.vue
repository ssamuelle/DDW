<script setup>
import CurrentDate from './CurrentDate.vue'
</script>

<template>
  <header>
    <h1>DDW4</h1>
    <nav>
      <a href="#">Domov</a>
      <a href="#">O nás</a>
      <a href="https://www.instagram.com/matusgrivalsky/">Kontakt</a>
    </nav>

    <CurrentDate />
    
  </header>
</template>

<style scoped>
header {
  background-color: #222;
  color: white;
  padding: 15px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

a {
  color: white;
  margin-right: 15px;
  text-decoration: none;
  font-size: 20px;
}
</style>