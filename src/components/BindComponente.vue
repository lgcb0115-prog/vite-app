<script setup>
import { ref } from 'vue'

const titleClass = ref('title')
const message = ref('Hola mundo!')
</script>

<template>
    <div id="center">
        <h1 :class="titleClass">{{ message }}</h1>
    </div>
</template>
<style>
    .title {
        color: red;
    }
</style>