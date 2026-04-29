<template>
  <div class="app">
    <header class="app-header">
      <h1>🇷🇼 Rwandan Museum Educational Game</h1>
      <p class="subtitle">Learn about Rwanda's Historical Figures through Puzzles</p>
    </header>
    <PuzzleGame />
  </div>
</template>

<script>
import PuzzleGame from './components/PuzzleGame.vue'

export default {
  components: {
    PuzzleGame
  }
}
</script>

<style scoped>
.app {
  width: 100%;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.app-header {
  text-align: center;
  color: white;
  margin-bottom: 40px;
  animation: slideDown 0.6s ease-out;
}

.app-header h1 {
  font-size: 2.5rem;
  margin-bottom: 10px;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.subtitle {
  font-size: 1.1rem;
  opacity: 0.95;
  font-weight: 300;
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 768px) {
  .app-header h1 {
    font-size: 1.8rem;
  }

  .subtitle {
    font-size: 0.95rem;
  }
}
</style>
