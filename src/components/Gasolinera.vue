<script setup>
import { ref } from 'vue'

const dolares = ref('')
const galones = ref(0)

const calcularGalones = () => {
  if (!dolares.value) {
    alert('Por favor, ingrese la cantidad de dólares')
    return
  }

  const precioGalon = 3.251

  galones.value = (parseFloat(dolares.value) / precioGalon).toFixed(2)
}
</script>

<template>
  <div>
    <h1>Calculadora de Gasolina</h1>

    <input
      type="number"
      v-model="dolares"
      placeholder="Ingrese la cantidad de dólares"
    />

    <button @click="calcularGalones">
      Calcular
    </button>

    <p>Galones que recibe: {{ galones }}</p>
  </div>
</template>
