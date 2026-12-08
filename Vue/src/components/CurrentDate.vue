<script setup>
const dnes = new Date().toLocaleDateString('sk-SK')
</script>

<template>
  <div class="datum-box">
    <p>Dnešný dátum: <strong>{{ dnes }}</strong></p>
  </div>
</template>

<style scoped>
.datum-box {
  padding: 10px 15px;
  border: 1px solid #ccc;
  border-radius: 8px;
  display: inline-block;
}
</style>