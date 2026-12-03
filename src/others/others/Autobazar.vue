<script setup>
import { ref } from 'vue';

const auta = ref([
  { nazov: "• Skoda Octavia", cena: 15000 },
  { nazov: "• Volkswagen Golf", cena: 12000 },
  { nazov: "• Audi A4", cena: 20000 }
]);

const pridajBMWX6 = () => {
  auta.value.push({ nazov: "• BMW X6", cena: 60000 });
};

const odstranVsetkyAuta = () => {
  auta.value = [];
};

const navys20percent = () => {
  auta.value.forEach(auto => {
    auto.cena *= 1.2;
  });
};

</script>

<template>
<h1>Autobazar</h1>

<div v-for="(auto, index) in auta" :key="index">
    <span class="auto">{{ auto.nazov }} - <span class="cena">{{ auto.cena }}€</span></span>
  </div>

  <button @click="pridajBMWX6">Pridať BMW X6</button>
  <button @click="odstranVsetkyAuta">Odstrániť všetky autá</button>
  <button @click="navys20">Navýšiť cenu o 20%</button>

</template>

<style>
h1 {
  color: #333;
  font-size: 24px;
  margin-bottom: 12px;
}

.auto {
  font: bold 15px Arial;
}

.cena {
    font: 15px Calibri;
}

button {
  margin-right: 5px;
}

</style>