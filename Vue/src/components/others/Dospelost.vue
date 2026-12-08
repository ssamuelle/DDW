<script setup> 
import {ref} from "vue"
let vek = ref(50);

</script>

<template>
    <div class="card">
        <h1>Overenie dospelosti</h1>
        <span class = "error" v-if="vek < 0"> Neplatný vek</span>
        <span class = "dieta" v-else-if="vek < 18"> Dieťa</span>
        <span class = "dospely" v-else> Dospelý</span>
    </div>
</template>

<style scoped>
    .card {
        background-color: #1541b2;
        border-radius: 12px;
        padding: 20px;
        max-width: 350px;
    }
    .error {
        color:rgb(254, 4, 4)
    }
    .dieta {
        color:rgb(246, 173, 4)
    }
    .dospely {
        color:rgb(17, 255, 0)
    }
</style>

