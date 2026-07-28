<template>
  <div class="game-container">
    <main class="game-content">
      <!-- Sección de la Palabra a Vencer -->
      <div class="word-display-wrapper">
        <span class="label">Palabra a vencer</span>
        <h1 class="word-to-defeat">{{ wordToDefeat }}</h1>
      </div>

      <!-- Formulario de Respuesta -->
      <form @submit.prevent="handleSubmit" class="input-form">
        <div class="input-wrapper">
          <input
            id="player-input"
            v-model="playerResponse"
            type="text"
            maxlength="30"
            placeholder="Escribe tu respuesta..."
            autocomplete="off"
            aria-label="Tu respuesta"
            required
          />
        </div>
        <button type="submit" class="submit-btn">
          Enviar
          <svg class="btn-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
            <line x1="5" y1="12" x2="19" y2="12"></line>
            <polyline points="12 5 19 12 12 19"></polyline>
          </svg>
        </button>
      </form>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const wordToDefeat = ref('Piedra')
const playerResponse = ref('')

const handleSubmit = () => {
  if (playerResponse.value.trim()) {
    console.log('Respuesta enviada:', playerResponse.value)
    playerResponse.value = ''
  }
}
</script>

<style scoped>
@import './GameInterface.css';
</style>
