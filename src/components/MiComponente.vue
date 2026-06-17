<script setup>
import { ref } from 'vue'

const message = ref('')
const count = ref(0)

function increment() {
  count.value++
}
</script>

<template>
  <div id="center">
    <input type="text" v-model="message" placeholder="Type something..." />
    <h1>{{ message }}</h1>
    <button @click="increment">Increment</button>
    <p>Counter: {{ count }}</p>
  </div>
</template>