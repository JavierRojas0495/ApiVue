<template>
  <div class="login-container">
    <!-- Fondo animado con partículas -->
    <div class="background-animation">
      <div class="particles"></div>
      <div class="particles"></div>
      <div class="particles"></div>
      <div class="particles"></div>
      <div class="particles"></div>
    </div>

    <!-- Contenedor principal del login -->
    <div class="login-wrapper">
      <div class="login-card">
        <!-- Logo y título -->
        <div class="login-header">
          <div class="logo-container">
            <div class="logo-circle">
              <i class="fas fa-user-shield"></i>
            </div>
          </div>
          <h1 class="login-title">Bienvenido</h1>
          <p class="login-subtitle">Inicia sesión en tu cuenta</p>
        </div>

        <!-- Formulario de login -->
        <form class="login-form" @submit.prevent="login">
          <div class="input-group">
            <div class="input-wrapper">
              <i class="fas fa-user input-icon"></i>
              <input 
                type="text" 
                id="inputEmail" 
                class="form-input" 
                placeholder="Usuario" 
                required 
                autofocus 
                v-model="usuario"
              >
              <div class="input-line"></div>
            </div>
          </div>

          <div class="input-group">
            <div class="input-wrapper">
              <i class="fas fa-lock input-icon"></i>
              <input 
                type="password" 
                id="inputPassword" 
                class="form-input" 
                placeholder="Contraseña" 
                required 
                v-model="password"
              >
              <div class="input-line"></div>
            </div>
          </div>

          <!-- Botón de login con efectos -->
          <button class="login-button" type="submit">
            <span class="button-text">Iniciar Sesión</span>
            <div class="button-loader" v-if="loading">
              <div class="spinner"></div>
            </div>
            <i class="fas fa-arrow-right button-icon"></i>
          </button>
        </form>

        <!-- Mensaje de error -->
        <div class="error-message" v-if="error">
          <i class="fas fa-exclamation-triangle"></i>
          <span>{{ error_msg }}</span>
        </div>

        <!-- Enlaces adicionales -->
        <div class="login-footer">
          <a href="#" class="footer-link">¿Olvidaste tu contraseña?</a>
          <a href="#" class="footer-link">Crear cuenta</a>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'HomeView',
  components: {},
  data: function() {
    return {
      usuario: "",
      password: "",
      error: false,
      error_msg: "",
      json: {},
      headers: {},
      loading: false,
    };
  },
  methods: {
    async login() {
      this.loading = true;
      this.error = false;
      
      this.json = {
        username: 'emilys',
        password: 'emilyspass',
        expiresInMins: 30,
      };

      this.headers = {
        'Content-Type': 'application/json',
      };

      try {
        const response = await axios.post('https://dummyjson.com/user/login', this.json, {
          headers: this.headers
        });
        
        localStorage.setItem('token', response.data.accessToken);
        this.$router.push('dashboard');
      } catch (error) {
        this.error = true;
        this.error_msg = error.response?.data?.message || 'Error al iniciar sesión';
        console.error('Error al iniciar sesión:', error.response?.data);
      } finally {
        this.loading = false;
      }
    },
  }
}
</script>

<style scoped>
/* Estilos base */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.login-container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  position: relative;
  overflow: hidden;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

/* Animación de partículas de fondo */
.background-animation {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
}

.particles {
  position: absolute;
  width: 4px;
  height: 4px;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 50%;
  animation: float 6s ease-in-out infinite;
}

.particles:nth-child(1) {
  top: 20%;
  left: 10%;
  animation-delay: 0s;
  animation-duration: 8s;
}

.particles:nth-child(2) {
  top: 60%;
  left: 80%;
  animation-delay: 2s;
  animation-duration: 10s;
}

.particles:nth-child(3) {
  top: 40%;
  left: 60%;
  animation-delay: 4s;
  animation-duration: 7s;
}

.particles:nth-child(4) {
  top: 80%;
  left: 20%;
  animation-delay: 1s;
  animation-duration: 9s;
}

.particles:nth-child(5) {
  top: 10%;
  left: 70%;
  animation-delay: 3s;
  animation-duration: 6s;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px) rotate(0deg);
    opacity: 0.3;
  }
  50% {
    transform: translateY(-20px) rotate(180deg);
    opacity: 0.8;
  }
}

/* Contenedor del login */
.login-wrapper {
  position: relative;
  z-index: 10;
  width: 100%;
  max-width: 400px;
  padding: 20px;
}

.login-card {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  border-radius: 20px;
  padding: 40px 30px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  transform: translateY(0);
  transition: all 0.3s ease;
}

.login-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 30px 60px rgba(0, 0, 0, 0.15);
}

/* Header del login */
.login-header {
  text-align: center;
  margin-bottom: 40px;
}

.logo-container {
  margin-bottom: 20px;
}

.logo-circle {
  width: 80px;
  height: 80px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto;
  box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
  animation: pulse 2s infinite;
}

.logo-circle i {
  font-size: 32px;
  color: white;
}

@keyframes pulse {
  0% {
    transform: scale(1);
    box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
  }
  50% {
    transform: scale(1.05);
    box-shadow: 0 15px 40px rgba(102, 126, 234, 0.4);
  }
  100% {
    transform: scale(1);
    box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
  }
}

.login-title {
  font-size: 28px;
  font-weight: 700;
  color: #2d3748;
  margin-bottom: 8px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.login-subtitle {
  font-size: 16px;
  color: #718096;
  font-weight: 400;
}

/* Formulario */
.login-form {
  margin-bottom: 30px;
}

.input-group {
  margin-bottom: 25px;
}

.input-wrapper {
  position: relative;
}

.input-icon {
  position: absolute;
  left: 15px;
  top: 50%;
  transform: translateY(-50%);
  color: #a0aec0;
  font-size: 18px;
  transition: all 0.3s ease;
  z-index: 2;
}

.form-input {
  width: 100%;
  padding: 15px 15px 15px 50px;
  border: 2px solid #e2e8f0;
  border-radius: 12px;
  font-size: 16px;
  background: rgba(255, 255, 255, 0.8);
  transition: all 0.3s ease;
  outline: none;
}

.form-input:focus {
  border-color: #667eea;
  background: white;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.form-input:focus + .input-icon {
  color: #667eea;
}

.input-line {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  transition: width 0.3s ease;
}

.form-input:focus ~ .input-line {
  width: 100%;
}

/* Botón de login */
.login-button {
  width: 100%;
  padding: 15px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border: none;
  border-radius: 12px;
  color: white;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

.login-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px rgba(102, 126, 234, 0.3);
}

.login-button:active {
  transform: translateY(0);
}

.login-button::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: left 0.5s;
}

.login-button:hover::before {
  left: 100%;
}

.button-text {
  position: relative;
  z-index: 1;
}

.button-icon {
  position: relative;
  z-index: 1;
  transition: transform 0.3s ease;
}

.login-button:hover .button-icon {
  transform: translateX(5px);
}

.button-loader {
  position: relative;
  z-index: 1;
}

.spinner {
  width: 20px;
  height: 20px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-top: 2px solid white;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

/* Mensaje de error */
.error-message {
  background: linear-gradient(135deg, #fed7d7 0%, #feb2b2 100%);
  border: 1px solid #fc8181;
  border-radius: 8px;
  padding: 12px 16px;
  margin-bottom: 20px;
  display: flex;
  align-items: center;
  gap: 10px;
  color: #c53030;
  font-size: 14px;
  animation: shake 0.5s ease-in-out;
}

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(-5px); }
  75% { transform: translateX(5px); }
}

/* Footer del login */
.login-footer {
  display: flex;
  justify-content: space-between;
  gap: 20px;
  flex-wrap: wrap;
}

.footer-link {
  color: #667eea;
  text-decoration: none;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.3s ease;
  position: relative;
}

.footer-link::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 0;
  height: 1px;
  background: #667eea;
  transition: width 0.3s ease;
}

.footer-link:hover {
  color: #764ba2;
}

.footer-link:hover::after {
  width: 100%;
}

/* Responsive */
@media (max-width: 480px) {
  .login-wrapper {
    padding: 10px;
  }
  
  .login-card {
    padding: 30px 20px;
  }
  
  .login-title {
    font-size: 24px;
  }
  
  .footer-link {
    font-size: 12px;
  }
}

/* Efectos adicionales */
.login-card {
  animation: fadeInUp 0.8s ease-out;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>