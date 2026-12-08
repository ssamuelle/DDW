<script setup>
import {ref} from "vue"
const pozdrav = ref("Hello world");
const auta = ref(["BMW", "Audi", "Mercedes", "Toyota", "Honda"]);

const studenti = ref([
    {meno: "Peter", vek: 20, pohlavie: "muz"},
    {meno: "Jana", vek: 19, pohlavie: "zena"},
    {meno: "Marek", vek: 21, pohlavie: "muz"},
    {meno: "Lucia", vek: 18, pohlavie: "zena"},
    {meno: "Martin", vek: 22, pohlavie: "muz"}
]);


const vymazStudentov = () => {
    studenti.value = [];
}

const pridajMichala = () => {
    studenti.value.push({meno: "Michal", vek: 20, pohlavie: "muz"});
}

const zmenPohlavie= (student) => {
    if(student.pohlavie === "muz") {
        student.pohlavie = "zena";
    } else {
        student.pohlavie = "muz";
    }
}

</script>

<template>
    <h1>Opakovanie 10x</h1>
    <div v-for="i in 10" :key="i">
        <span>{{i}} {{pozdrav}}</span>
    </div>

    <h1>Vypis po pismenku</h1>
    <div v-for="(pismenko, index) in pozdrav" :key="index">
        <span>{{index}} {{pismenko}}</span>
    </div>

    <h1>Vypis aut z pola auta</h1>
    <div v-for="(auto, index) in auta" :key="index">
        <span>{{auto}}</span>
    </div>

    <h1>Vypis studentov z pola studenti</h1>
    <div v-for="(student, index) in studenti" :key="index">
        <span class="meno">{{student.meno}}</span>
        <span class="vek">{{student.vek}} </span>

        <span v-if="student.pohlavie === 'zena'" class="zena">Žena</span>
        <span v-else class="muz">Muž</span>

        <button @click="zmenPohlavie(student)">Zmen pohlavie</button>
    </div>  

    <button @click="vymazStudentov">Vymaz studentov</button>
    <button @click="pridajMichala">Pridaj Michala</button>
    
</template>

<style scoped>
    span.vek {
        color: red;
        padding-right: 5px;
    }
    span.meno {
        color: blue;
        padding-right: 5px;
    }
    span.zena {
        color: rgb(238, 5, 255);
        padding-right: 5px;
    }
    span.muz {
        color: rgb(0, 97, 34);
        padding-right: 5px;
    }
</style>