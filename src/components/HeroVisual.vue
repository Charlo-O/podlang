<template>
  <div class="hero-container">
    <img src="/hero.png" alt="Luxurious Home Textiles" class="hero-img" />
    <div class="hero-overlay"></div>
    <div class="hero-content">
      <h1 class="fade-up delay-2">Weave Your<br/>Imagination</h1>
      <p class="fade-up delay-3">Premium Print-on-Demand for bespoke home textiles. Crafted for creators, delivered with care.</p>
    </div>
    <div class="brand-logo fade-up delay-1">
      <span class="logo-mark"></span>
      FABRIC.io
    </div>
  </div>
</template>

<style scoped>
.hero-container {
  width: 100%;
  height: 100%;
  position: relative;
}

.hero-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    rgba(44, 26, 20, 0.1) 0%,
    rgba(44, 26, 20, 0.5) 100%
  );
  mix-blend-mode: multiply;
}

.hero-content {
  position: absolute;
  bottom: var(--space-fluid);
  left: var(--space-fluid);
  right: var(--space-fluid);
  color: #FFFAEB;
  z-index: 2;
}

h1 {
  font-family: var(--font-display);
  font-size: var(--text-5xl);
  line-height: 1;
  color: #FFFAEB;
  margin-bottom: var(--space-4);
  text-wrap: balance;
}

p {
  font-family: var(--font-body);
  font-size: var(--text-lg);
  max-width: 480px;
  color: rgba(255, 250, 235, 0.9);
  line-height: 1.6;
}

.brand-logo {
  position: absolute;
  top: var(--space-fluid);
  left: var(--space-fluid);
  font-family: var(--font-body);
  font-weight: 600;
  font-size: var(--text-base);
  color: #FFFAEB;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  z-index: 2;
  letter-spacing: 0.05em;
}

.logo-mark {
  display: inline-block;
  width: 1.25rem;
  height: 1.25rem;
  background-color: var(--c-primary);
}
</style>
