<script setup>
import { ref } from 'vue';
let vek = ref(-5);

</script>

<template>
    <div class = "card">
      <h1>Overenie Dospelosti</h1>
      <p>Vek: {{ vek }}</p>
        <span v-if="vek < 0 " class="neplatny">Neplatný Vek</span>
        <span v-else-if="vek <= 18" class="mladistvy">Si mladistvý.</span>
        <span v-else class="dospely">Si dospelý.</span>
    </div>
</template>

<style scoped>
.card {
    border: 1px solid #000105;
    border-radius: 8px;
    padding: 16px;
    margin: 16px 0;
    background-color: #1aad21;
    transition: background-color 0.3s;
}

.neplatny {
    border: #1a8d21;
    border-width: 2px;
    border-style: solid;
    color: red;
    padding: 5px;
    margin: auto;
}

.mladistvy {
    border: #1a8d21;
    border-width: 2px;
    border-style: solid;
    color: rgb(5, 169, 214);
    transition: background-color 0.3s;

}
.dospely {
    border: #1a8d21;
    border-width: 2px;
    border-style: solid;
    color: rgb(222, 4, 251);
}


.card:hover {
    background-color: #1a8d21;
}
</style>