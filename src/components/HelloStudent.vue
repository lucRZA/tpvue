<template>
  <div>
    <h2>Bonjour {{ prenom }}</h2>

    <input
      type="text"
      v-model="prenom"
      placeholder="Tape ton prénom"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'

const prenom = ref('')
</script>