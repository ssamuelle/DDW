<script setup>
import { ref } from 'vue'
let vek = ref(15);
let cena = ref(0);
if(vek.value < 6){
    cena.value = 0;
}
else if(vek.value > 6 && vek.value <= 18){
    cena.value = 4;
}
else if(vek.value > 18 && vek.value < 65){
    cena.value = 8;
}
else {
    cena.value = 5;
} 

</script>

<template>
    <div>
        <h1>Overenie ceny vstupného</h1>
        <p >Vek: <span>{{ vek }}</span> rokov</p>
        <p >Výstup: <span>{{ cena }}</span> $</p>
    </div>
</template>

<style scoped>
    div {
        text-align: center;
        background-color: rgb(109, 105, 105);
        border-radius: 18px;
        padding: 10px;
        border: 2px solid black;
    }
    h1 {
        color: rgb(0, 38, 255);
    }
    p {
        color: blue;
    }
    span {
        font-weight: bold;
        color: rgb(4, 255, 25);
    }
</style>
