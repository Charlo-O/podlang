<script setup>
import { ref } from 'vue'

const email = ref('')
const password = ref('')
const isSubmitting = ref(false)

const handleLogin = () => {
  isSubmitting.value = true
  setTimeout(() => {
    isSubmitting.value = false
  }, 1500)
}
</script>

<template>
  <div class="login-panel">
    <div class="login-header fade-up delay-2">
      <h2>Welcome Back</h2>
      <p>Enter your details to access your creator dashboard.</p>
    </div>

    <form @submit.prevent="handleLogin" class="login-form fade-up delay-3">
      <div class="input-group">
        <input 
          type="email" 
          id="email" 
          v-model="email" 
          placeholder=" "
          required 
        />
        <label for="email">Email address</label>
      </div>

      <div class="input-group">
        <input 
          type="password" 
          id="password" 
          v-model="password" 
          placeholder=" "
          required 
        />
        <label for="password">Password</label>
      </div>

      <div class="form-actions">
        <label class="remember-me">
          <input type="checkbox" />
          <span class="checkmark"></span>
          Remember for 30 days
        </label>
        <a href="#" class="forgot-link">Forgot password?</a>
      </div>

      <button type="submit" class="submit-btn" :class="{ 'is-loading': isSubmitting }">
        <span class="btn-text">{{ isSubmitting ? 'Signing in...' : 'Sign In' }}</span>
      </button>
    </form>

    <div class="login-footer fade-up delay-4">
      <p>Don't have an account? <a href="#">Apply as creator</a></p>
    </div>
  </div>
</template>

<style scoped>
.login-panel {
  width: 100%;
  max-width: 440px;
  position: relative;
}

.login-header {
  margin-bottom: var(--space-8);
}

.login-header h2 {
  font-size: var(--text-4xl);
  margin-bottom: var(--space-2);
}

.login-header p {
  color: var(--c-text-muted);
  font-size: var(--text-base);
}

.login-form {
  display: flex;
  flex-direction: column;
  gap: var(--space-6);
}

.input-group {
  position: relative;
  display: flex;
  flex-direction: column;
}

.input-group input {
  font-family: var(--font-body);
  font-size: var(--text-base);
  color: var(--c-text-main);
  background-color: transparent;
  border: none;
  border-bottom: 2px solid var(--c-border);
  padding: var(--space-2) 0;
  transition: border-color var(--transition-fast);
}

.input-group input:focus {
  outline: none;
  border-bottom-color: var(--c-primary);
}

.input-group label {
  position: absolute;
  top: var(--space-2);
  left: 0;
  font-size: var(--text-base);
  color: var(--c-text-muted);
  pointer-events: none;
  transition: all var(--transition-fast);
  transform-origin: left top;
}

.input-group input:focus ~ label,
.input-group input:not(:placeholder-shown) ~ label {
  transform: translateY(-1.25rem) scale(0.85);
  color: var(--c-primary);
}

.form-actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: var(--text-sm);
  margin-top: calc(var(--space-2) * -1);
}

.remember-me {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: var(--c-text-muted);
  cursor: pointer;
}

.remember-me input {
  display: none;
}

.checkmark {
  width: 1.25rem;
  height: 1.25rem;
  border: 1px solid var(--c-border);
  border-radius: 4px;
  display: inline-block;
  position: relative;
  transition: all var(--transition-fast);
}

.remember-me input:checked ~ .checkmark {
  background-color: var(--c-primary);
  border-color: var(--c-primary);
}

.remember-me input:checked ~ .checkmark::after {
  content: '';
  position: absolute;
  left: 6px;
  top: 2px;
  width: 4px;
  height: 10px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

.forgot-link {
  font-weight: 500;
}

.submit-btn {
  background-color: var(--c-primary);
  color: white;
  font-size: var(--text-base);
  font-weight: 500;
  padding: 1rem 1.5rem;
  border-radius: 0;
  margin-top: var(--space-4);
  transition: all var(--transition-normal);
  position: relative;
  overflow: hidden;
  text-align: center;
  display: flex;
  justify-content: center;
  align-items: center;
}

.submit-btn::before {
  content: '';
  position: absolute;
  inset: 0;
  background-color: var(--c-primary-hover);
  transform: translateY(100%);
  transition: transform var(--transition-normal);
  z-index: 0;
}

.submit-btn:hover::before {
  transform: translateY(0);
}

.btn-text {
  position: relative;
  z-index: 1;
}

.is-loading {
  pointer-events: none;
  background-color: var(--c-primary-hover);
  opacity: 0.9;
}

.login-footer {
  margin-top: var(--space-8);
  text-align: center;
  font-size: var(--text-sm);
  color: var(--c-text-muted);
}

.login-footer a {
  font-weight: 500;
  color: var(--c-text-main);
  border-bottom: 1px solid var(--c-border);
  padding-bottom: 2px;
  transition: border-color var(--transition-fast), color var(--transition-fast);
}

.login-footer a:hover {
  color: var(--c-primary);
  border-bottom-color: var(--c-primary);
}
</style>
