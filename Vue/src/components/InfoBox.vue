<script setup>
defineProps({
  title: String,
  description: String,
  trieda: String
})
</script>

<template>
  <div class="info-box" :class="trieda">
    <h2>{{ title }}</h2>
    <p>{{ description }}</p>
  </div>
</template>


<style scoped>
.info-box {
  border: 2px solid #cbd5e1;
  padding: 16px;
  border-radius: 8px;
  margin-bottom: 12px;
}

.info-box h2 {
  margin: 0 0 8px 0;
}

.info-box p {
  margin: 0;
}

.modra {
  background-color: #dbeafe;
}

.zlta {
  background-color: #fef3c7;
}

.zelena {
  background-color: #dcfce7;
}
</style>