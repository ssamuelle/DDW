<script setup>
import { ref } from 'vue';
let hviezdicka = ref(-20);
</script>

<template>
    <div class="card">
        <h1>Hodnotenie</h1>
        <p>Aktuálne hodnotenie: {{ hviezdicka }}</p>
        <span v-if="hviezdicka === 1 " class="odpad">Odpad!</span>
        <span v-else-if="hviezdicka === 2" class="slabe">Slabé</span>
        <span v-else-if="hviezdicka === 3" class="priemerne">Priemerné</span>
        <span v-else-if="hviezdicka === 4" class="dobre">Dobre</span>
        <span v-else-if="hviezdicka === 5" class="skvele">Skvelé</span>
        <span v-else class = "neplatna-hodnota">Neplatná Hodnota</span>
    </div>
</template>

<style scoped>
.card {
    border: 1px solid #960385;
    border-radius: 8px;
    padding: 16px;
    margin: 16px 0;
    background-color: #ca0e82;
    transition: background-color 0.3s;
}
.card:hover {
    background-color: #a10e9f;
}

.odpad {
    color: red;
    padding: 5px;
    margin: auto;
}

.slabe {

    color: rgb(224, 159, 5);
    

}
.priemerne {

    color: rgb(239, 230, 96);
}
.dobre {
 
    color: rgb(5, 235, 32);
}
.skvele {

    color: rgb(108, 255, 17);
}
.neplatna-hodnota {

    color: rgb(75, 2, 31);
}


</style>
