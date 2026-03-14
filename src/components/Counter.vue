<template>
  <div>
    <h2>Compteur : {{ compteur }}</h2>
    <button @click="incrementer">+1</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const compteur = ref(0)

function incrementer() {
  compteur.value++
}
</script>