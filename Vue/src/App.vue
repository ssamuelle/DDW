<script setup>
import AppHeader from './components/AppHeader.vue'
import InfoBox from './components/InfoBox.vue'
import AppFooter from './components/AppFooter.vue'
import CounterCard from './components/CounterCard.vue'
import AppForms from './components/AppForms.vue'


const tyzden = [
  { nazov: 'Pondelok', popis: 'Začiatok týždňa a plánovanie úloh.', trieda: 'modra' },
  { nazov: 'Utorok', popis: 'Práca na projektoch vo Vue.js.', trieda: 'modra' },
  { nazov: 'Streda', popis: 'Polovica týždňa, opakovanie učiva.', trieda: 'zlta' },
  { nazov: 'Štvrtok', popis: 'Príprava na piatkové odovzdanie.', trieda: 'zlta' },
  { nazov: 'Piatok', popis: 'Odovzdanie zadania a víkend!', trieda: 'zelena' }
]
</script>


<template>
<div>

  <AppForms />

  <AppHeader />
  <CounterCard title = "Splnené úlohy" />
  <CounterCard title="Vypité Kávy" />
  <main>
      <InfoBox
        v-for="den in tyzden"
        :key="den.nazov"
        :title="den.nazov"
        :description="den.popis"
        :trieda="den.trieda"
      />
    </main> 

    <AppFooter />
  </div>
</template>