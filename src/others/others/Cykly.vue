<script setup>
import { ref } from 'vue'
const pozdrav = ref('Ahoj, svet!')
const auta = ref (["BMW", "Audi", "Mercedes", "Toyota", "Honda", "Koenigsegg"])

const student1 = ref([
    {meno: "Vanessa ", vek: 19, pohlavie: " zena"},
    {meno: "Damian ", vek: 18, pohlavie: " muz"},
    {meno: "Matus ", vek: 17, pohlavie: " muz"},
    {meno: "Lukas ", vek: 23, pohlavie: " muz"},
    {meno: "Daniela ", vek: 20, pohlavie: " muz"}
]);

const vymazStudenta = () => {
  student1.value = [];
}

const pridajMichala = () => {
  student1.value.push({meno: "Michal ", vek: 21, pohlavie: " muz"});
};

const zmenPohlavie = () => {
  student1.value.forEach(student => {
    if (student.pohlavie === "muz") {
      student.pohlavie = "zena";
    } else {
      student.pohlavie = "muz";
    }
  });
}
</script>

<template>
  <h1>Cykly</h1>

  <div v-for="i in 10" :key="i">
    <span>{{ pozdrav }} {{ i }}</span>
  </div>

  <h1>Vypis po pismenku Hello World</h1>
  <div v-for="(pismenko, index) in pozdrav" :key="index">
        <span>{{ pismenko }}</span>
  </div>

  <h1>Vypis aut</h1>
  <div v-for="(auto, index) in auta" :key="index">
    <span>{{ auto }}</span>
  </div>

  <h1>Vypis studentov</h1>

  <div v-for="(student, index) in student1" :key="index">
    <span class = "meno">{{ student.meno }} </span>
    <span class = "vek">{{student.vek }} </span>
    <span class = "pohlavie">{{ student.pohlavie }}</span>
  </div>

  <button @click="vymazStudenta">Vymazať študentov</button>
  <button @click="pridajMichala">Pridať Michala Sabola</button>

</template>

<style scoped>


h1 {
  color: rgb(102, 0, 51);
}

span {
  color: rgb(160, 18, 89);
}

span.vek {
  color: #E60073;
}
span.meno {
  color: #FF99CC
}

</style>
