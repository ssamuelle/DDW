<script setup>
import { ref } from 'vue'
    
const odstranVsetky = () => {
    autobazar.value = []
}

const autobazar = ref([
    { id: 1, znacka: "Škoda", model: "Octavia", cena: 15000 },
    { id: 2, znacka: "Volkswagen", model: "Golf", cena: 12000 },
    { id: 3, znacka: "Audi", model: "A4", cena: 20000 }
])

// Funkcia na zľavu 50 % pre konkrétne auto
const zlacniAuto = (auto) => {
    auto.cena = auto.cena / 2
}

// Funkcia na pridanie nového auta (BMW X6)
const pridajBMW = () => {
    const noveId = autobazar.value.length > 0 ? autobazar.value[autobazar.value.length - 1].id + 1 : 1
    
    autobazar.value.push({
        id: noveId,
        znacka: "BMW",
        model: "X6",
        cena: 60000
    })
}

const odstranAuto= (id) => {
    autobazar.value = autobazar.value.filter(auto => auto.id !== id)
}


const navysCenuO20 = () => {
    for (let i = 0; i < autobazar.value.length; i++) {
        autobazar.value[i].cena = Math.round(autobazar.value[i].cena * 1.2)
    }
}

</script>

<template>
    <h1>Autobazár</h1>
    
    <ul>
        <li v-for="auto in autobazar" :key="auto.id">
            <strong>{{ auto.znacka }} {{ auto.model }}</strong> - {{ auto.cena }} €
            <button @click="odstranAuto(auto.id)">Odstrániť auto</button>
            <button @click="zlacniAuto(auto)">Zľava 50%</button>
        </li>
    </ul>

    <button @click="pridajBMW">Pridať BMW X6</button>

    <button @click="odstranVsetky">Odstrániť všetky autá</button>
    <button @click="navysCenuO20">Navýšiť cenu o 20%</button>
</template>

<style scoped>
li {
    margin-bottom: 10px;
}
button {
    margin-left: 10px;
}

h1 {
    color: rgb(255, 0, 0);
}
</style>