<template>
  <div>
    <h2>Ajouter un utilisateur</h2>

    <input
      type="text"
      v-model="champ"
      placeholder="Nom utilisateur"
    />

    <button @click="ajouter">Ajouter</button>

    <h3>Liste :</h3>

    <ul>
      <li v-for="(user, index) in liste" :key="index">
        {{ user }}
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const champ = ref('')
const liste = ref([])

function ajouter() {
  if (champ.value !== '') {
    liste.value.push(champ.value)
    champ.value = ''
  }
}
</script>