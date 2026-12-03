<script setup>
import { ref } from 'vue'
let vek = ref(5)
let vystup = ref('')
if(vek.value <= 6) {
  vystup.value = '0€ = GRATIS'
} else if(vek.value >= 6 && vek.value <= 18) {
  vystup.value = '4€'
} else if(vek.value >= 18 && vek.value <= 65) {
  vystup.value = '8€ - ostatní'
} else {
  vystup.value = '4€ - senior'
}
</script>

<template>
  <div>
    <h1>Vstupné do Cinemas</h1>
    <div>
      <p class="vek">Vek diváka: {{ vek }}</p>
      <p class="vystup">Cena Lístka: {{ vystup }}</p>
    </div>
  </div>
</template>

<style scoped>
div {
    text-align: center;
    background-color: rgb(236, 217, 217);
    padding: 20px;
    border-radius: 10px;
}

p.vek text {
  color: magenta;
}

p.vek {
  color: maroon;
}
p.vystup {
  color: purple;
}
.vek {
  font-weight: bold;
}
.vystup {
  font-style: italic;
  font-weight: bold;
}
</style>