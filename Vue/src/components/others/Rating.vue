<script setup>
import { ref } from 'vue'
let rating = ref(15);

</script>

<template>
    <div class="card">
        <h1>Hodnotenie filmu:</h1>
        <input type="number" v-model="rating" />
        <p>Počet hviezdičiek: {{ rating }}</p>
        <span v-if="rating === 1" class="odpad">Odpad!</span>
        <span v-else-if="rating === 2" class="slabe">Slabé</span>
        <span v-else-if="rating === 3" class="priemer">Priemerné</span>
        <span v-else-if="rating === 4" class="dobre">Dobré</span>
        <span v-else-if="rating === 5" class="skvele">Skvelé</span>
        <span v-else class="error">Neplatná hodnota</span>
           
    </div>
</template>

<style scoped>
    .card {
        background-color: #2d3748;
        border-radius: 16px;
        padding: 24px;
        max-width: 350px;
        text-align: center;
    }
    h1 {
        color: #e9edf0;
    }
    p {
        color: #a0aec0;
    }
    .error {
        color: #ff0ec7;
    }
    .odpad {
        color: #e53e3e;
    }
    .slabe {
        color: #f6ad55;
    }
    .priemer {
        color: #fff704;
    }
    .dobre {
        color: #0ce265;
    }
    .skvele {
        color: #38a169;
    }
</style>