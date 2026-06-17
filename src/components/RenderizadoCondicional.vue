<script setup>
import { ref } from 'vue'

const awesome = ref(false)

function toffle() {
  awesome.value = !awesome.value
}
</script>

<template>
   <button @click="toggle">Toggle</button>
   <h1 v-if="awesome">Vue is awesome!</h1>
    <h1 v-else>oh no!</h1>
</template>