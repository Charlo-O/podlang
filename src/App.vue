<script setup>
import HeroVisual from './components/HeroVisual.vue'
import LoginPanel from './components/LoginPanel.vue'
</script>

<template>
  <main class="landing-layout">
    <div class="visual-section fade-up">
      <HeroVisual />
    </div>
    <div class="form-section fade-up delay-1">
      <LoginPanel />
    </div>
  </main>
</template>

<style scoped>
.landing-layout {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  min-height: 100vh;
  width: 100%;
}

.visual-section {
  position: relative;
  height: 100vh;
  overflow: hidden;
}

.form-section {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: var(--space-fluid);
  background-color: var(--c-bg);
  position: relative;
  z-index: 10;
}

@media (max-width: 900px) {
  .landing-layout {
    grid-template-columns: 1fr;
    grid-template-rows: 40vh auto;
  }
  .visual-section {
    height: 40vh;
  }
  .form-section {
    min-height: 60vh;
    border-radius: 2rem 2rem 0 0;
    margin-top: -2rem;
  }
}
</style>
