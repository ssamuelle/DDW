<script setup>
import { ref } from 'vue'

const meno = ref('')
const odoslaneMeno = ref('')
const priezvisko = ref('')
const odoslanePriezvisko = ref('')
const heslo = ref('')
const odoslaneHeslo = ref('')
const vek = ref('')
const odoslanyVek = ref('')
const vyska = ref('')
const odoslanavyska = ref('')

const odoslat = () => {
  odoslaneMeno.value = meno.value
  odoslanePriezvisko.value = priezvisko.value
  odoslaneHeslo.value = heslo.value
  odoslanyVek.value = vek.value
  odoslanavyska.value = vyska.value
  meno.value = ''
  priezvisko.value = ''
  heslo.value = ''
  vek.value = ''
  vyska.value = ''
}

</script>

<template>
    <form @submit.prevent="odoslat">
        <input v-model="meno" type="text" placeholder="Zadajte svoje meno" />
        <input v-model="priezvisko" type="text" placeholder="Zadajte svoje priezvisko" />
        <input v-model="heslo" type="password" min="0" max="50" placeholder="Zadajte svoje heslo" />
        <input v-model="vek" type="number" min="0" max="100" placeholder="Zadajte svoj vek" />
        <input v-model="vyska" type="number" min="0" max="300" placeholder="Zadajte svoju výšku" />
        <button type="submit">Odoslať</button>
    </form>

    <div>
    <h2>Zadané údaje:</h2>

    <div v-if="odoslaneMeno" class="karta">
        <p><strong>Ahoj, {{ odoslaneMeno }}!</strong></p>
        <p>Priezvisko: {{ odoslanePriezvisko }}</p>
        <p>Heslo: {{ odoslaneHeslo }}</p>
        <p>Vek: {{ odoslanyVek }}</p>
        <p>Výška: {{ odoslanavyska }}</p>
    </div>

    </div>
</template>


