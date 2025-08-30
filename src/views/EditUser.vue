<template>
  <div class="edit-user-container">
    <!-- Header moderno -->
    <header class="edit-header">
      <div class="header-content">
        <div class="header-left">
          <button class="back-btn" @click="regresar">
            <i class="fas fa-arrow-left"></i>
            <span>Volver al Dashboard</span>
          </button>
        </div>
        
        <div class="header-center">
          <div class="page-title">
            <div class="title-icon">
              <i class="fas fa-user-edit"></i>
            </div>
            <h1>Editar Usuario</h1>
          </div>
        </div>
        
        <div class="header-right">
          <div class="user-info" v-if="adminUser">
            <div class="user-avatar">
              <i class="fas fa-user-shield"></i>
            </div>
            <div class="user-details">
              <span class="user-name">{{ adminUser.firstName || 'Admin' }} {{ adminUser.lastName || 'Usuario' }}</span>
              <span class="user-role">Administrador</span>
            </div>
          </div>
          <div class="user-info" v-else>
            <div class="user-avatar">
              <i class="fas fa-user-shield"></i>
            </div>
            <div class="user-details">
              <span class="user-name">Administrador</span>
              <span class="user-role">Sistema</span>
            </div>
          </div>
        </div>
      </div>
    </header>

    <!-- Contenido principal -->
    <main class="edit-main">
      <div class="edit-content">
        <!-- Formulario de edición -->
        <div class="form-container">
          <form @submit.prevent="guardarCambios" class="edit-form">
            <!-- Información personal -->
            <div class="form-section">
              <div class="section-header">
                <i class="fas fa-user-circle"></i>
                <h3>Información Personal</h3>
              </div>
              
              <div class="form-grid">
                <div class="form-group">
                  <label for="firstName" class="form-label">
                    <i class="fas fa-user"></i>
                    Nombre
                  </label>
                  <input 
                    type="text" 
                    id="firstName" 
                    v-model="form.firstName"
                    class="form-input"
                    required
                  >
                </div>
                
                <div class="form-group">
                  <label for="lastName" class="form-label">
                    <i class="fas fa-user"></i>
                    Apellido
                  </label>
                  <input 
                    type="text" 
                    id="lastName" 
                    v-model="form.lastName"
                    class="form-input"
                    required
                  >
                </div>
                
                <div class="form-group">
                  <label for="username" class="form-label">
                    <i class="fas fa-at"></i>
                    Nombre de Usuario
                  </label>
                  <input 
                    type="text" 
                    id="username" 
                    v-model="form.username"
                    class="form-input"
                    required
                  >
                </div>
                
                <div class="form-group">
                  <label for="age" class="form-label">
                    <i class="fas fa-birthday-cake"></i>
                    Edad
                  </label>
                  <input 
                    type="number" 
                    id="age" 
                    v-model="form.age"
                    class="form-input"
                    min="1"
                    max="120"
                    required
                  >
                </div>
              </div>
            </div>

            <!-- Información de contacto -->
            <div class="form-section">
              <div class="section-header">
                <i class="fas fa-address-book"></i>
                <h3>Información de Contacto</h3>
              </div>
              
              <div class="form-grid">
                <div class="form-group">
                  <label for="email" class="form-label">
                    <i class="fas fa-envelope"></i>
                    Correo Electrónico
                  </label>
                  <input 
                    type="email" 
                    id="email" 
                    v-model="form.email"
                    class="form-input"
                    required
                  >
                </div>
                
                <div class="form-group">
                  <label for="phone" class="form-label">
                    <i class="fas fa-phone"></i>
                    Teléfono
                  </label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="form.phone"
                    class="form-input"
                    required
                  >
                </div>
                
                <div class="form-group">
                  <label for="birthDate" class="form-label">
                    <i class="fas fa-calendar"></i>
                    Fecha de Nacimiento
                  </label>
                  <input 
                    type="date" 
                    id="birthDate" 
                    v-model="form.birthDate"
                    class="form-input"
                    required
                  >
                </div>
                
                <div class="form-group">
                  <label for="gender" class="form-label">
                    <i class="fas fa-venus-mars"></i>
                    Género
                  </label>
                  <select id="gender" v-model="form.gender" class="form-input">
                    <option value="">Seleccionar género</option>
                    <option value="male">Masculino</option>
                    <option value="female">Femenino</option>
                    <option value="other">Otro</option>
                  </select>
                </div>
              </div>
            </div>

            <!-- Información adicional -->
            <div class="form-section">
              <div class="section-header">
                <i class="fas fa-info-circle"></i>
                <h3>Información Adicional</h3>
              </div>
              
              <div class="form-grid">
                <div class="form-group full-width">
                  <label for="address" class="form-label">
                    <i class="fas fa-map-marker-alt"></i>
                    Dirección
                  </label>
                  <textarea 
                    id="address" 
                    v-model="form.address"
                    class="form-textarea"
                    rows="3"
                    placeholder="Ingrese la dirección completa"
                  ></textarea>
                </div>
                
                <div class="form-group">
                  <label for="company" class="form-label">
                    <i class="fas fa-building"></i>
                    Empresa
                  </label>
                  <input 
                    type="text" 
                    id="company" 
                    v-model="form.company"
                    class="form-input"
                  >
                </div>
                
                <div class="form-group">
                  <label for="jobTitle" class="form-label">
                    <i class="fas fa-briefcase"></i>
                    Cargo
                  </label>
                  <input 
                    type="text" 
                    id="jobTitle" 
                    v-model="form.jobTitle"
                    class="form-input"
                  >
                </div>
              </div>
            </div>

            <!-- Botones de acción -->
            <div class="form-actions">
              <button type="button" class="btn-secondary" @click="regresar">
                <i class="fas fa-times"></i>
                Cancelar
              </button>
              
              <button type="submit" class="btn-primary" :disabled="loading">
                <div class="btn-content">
                  <i class="fas fa-save"></i>
                  <span>{{ loading ? 'Guardando...' : 'Guardar Cambios' }}</span>
                </div>
                <div class="btn-loader" v-if="loading">
                  <div class="spinner"></div>
                </div>
              </button>
            </div>
          </form>
        </div>

        <!-- Panel de información del usuario -->
        <div class="user-panel">
          <div class="panel-header">
            <i class="fas fa-user-check"></i>
            <h3>Vista Previa</h3>
          </div>
          
          <div class="user-preview" v-if="usuarioid">
            <div class="preview-avatar">
              <i class="fas fa-user"></i>
            </div>
            
            <div class="preview-info">
              <h4>{{ form.firstName || usuarioid.firstName }} {{ form.lastName || usuarioid.lastName }}</h4>
              <p class="preview-username">@{{ form.username || usuarioid.username }}</p>
              <p class="preview-email">{{ form.email || usuarioid.email }}</p>
              <p class="preview-phone">{{ form.phone || usuarioid.phone }}</p>
            </div>
            
            <div class="preview-stats">
               <div class="stat-item">
                 <span class="stat-label">Edad</span>
                 <span class="stat-value">{{ form.age || usuarioid.age }} años</span>
               </div>
               <div class="stat-item">
                 <span class="stat-label">Género</span>
                 <span class="stat-value">{{ getGenderText(form.gender || usuarioid.gender) }}</span>
               </div>
               <div class="stat-item" v-if="form.birthDate || usuarioid.birthDate">
                 <span class="stat-label">Fecha Nac.</span>
                 <span class="stat-value">{{ formatDisplayDate(form.birthDate || usuarioid.birthDate) }}</span>
               </div>
             </div>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'EditUserView',
  data() {
    return {
      usuarioid: null,
      adminUser: null,
      loading: false,
      form: {
        firstName: '',
        lastName: '',
        phone: '',
        email: '',
        age: null,
        birthDate: '',
        username: '',
        gender: '',
        address: '',
        company: '',
        jobTitle: ''
      }
    };
  },

  methods: {
    regresar() {
      this.$router.push('/dashboard');
    },
    
    async guardarCambios() {
      this.loading = true;
      
      try {
        // Simular guardado (en un caso real, aquí harías la llamada a la API)
        await axios.put(`https://dummyjson.com/users/${this.usuarioid.id}`, {
          lastName: this.form.lastName,
          firstName: this.form.firstName,
          phone: this.form.phone,
          email: this.form.email,
          age: this.form.age,
          birthDate: this.form.birthDate,
          username: this.form.username,
          gender: this.form.gender,
          address: this.form.address,
        }).then(
          response => {
            console.log(response.data);
            alert('Cambios guardados correctamente');
            this.loading = false;
            this.$router.push('/dashboard');
          }
        ).catch(
          error => {
            console.error('Error al guardar:', error);
          }
        );
        await new Promise(resolve => setTimeout(resolve, 1500));
        
        // Mostrar mensaje de éxito
        
      } catch (error) {
        console.error('Error al guardar:', error);
        alert('Error al guardar los cambios');
      } finally {
        this.loading = false;
      }
    },

    /* updating lastName of user with id 2 */
    
    
    getGenderText(gender) {
      const genderMap = {
        'male': 'Masculino',
        'female': 'Femenino',
        'other': 'Otro'
      };
      return genderMap[gender] || 'No especificado';
    },
    
    formatBirthDate(birthDate) {
      if (!birthDate) return '';
      
      // Si ya es una fecha válida en formato YYYY-MM-DD, la devolvemos
      if (birthDate.match(/^\d{4}-\d{2}-\d{2}$/)) {
        return birthDate;
      }
      
      // Si es una fecha en formato diferente, intentamos convertirla
      try {
        const date = new Date(birthDate);
        if (!isNaN(date.getTime())) {
          return date.toISOString().split('T')[0];
        }
      } catch (error) {
        console.log('Error al formatear fecha:', error);
      }
      
      // Si no podemos formatear, devolvemos vacío
      return '';
    },
    
    formatDisplayDate(dateString) {
      if (!dateString) return 'No especificada';
      
      try {
        const date = new Date(dateString);
        if (!isNaN(date.getTime())) {
          return date.toLocaleDateString('es-ES', {
            year: 'numeric',
            month: 'long',
            day: 'numeric'
          });
        }
      } catch (error) {
        console.log('Error al formatear fecha de visualización:', error);
      }
      
      return 'Fecha inválida';
    },
    
      async fetchAdminData() {
      const token = localStorage.getItem('token');

      if (!token) {
        this.$router.push('/');
        return;
      }

      try {
        const response = await axios.get('https://dummyjson.com/user/me', {
          headers: {
            'Authorization': 'Bearer ' + token
          }
        });
        this.adminUser = response.data;
      } catch (error) {
        console.error('Error al obtener datos del administrador:', error.response?.data);
        // No redirigimos aquí, solo mostramos el fallback
      }
    },
    
    async fetchUserData() {
      const token = localStorage.getItem('token');
      const userId = this.$route.params.id;

      if (!token) {
        this.$router.push('/');
        return;
      }

      try {
        const response = await axios.get(`https://dummyjson.com/users/${userId}`);
        this.usuarioid = response.data;
        
        // Llenar el formulario con los datos del usuario
        this.form = {
          firstName: this.usuarioid.firstName || '',
          lastName: this.usuarioid.lastName || '',
          phone: this.usuarioid.phone || '',
          email: this.usuarioid.email || '',
          age: this.usuarioid.age || null,
          birthDate: this.formatBirthDate(this.usuarioid.birthDate),
          username: this.usuarioid.username || '',
          gender: this.usuarioid.gender || '',
          address: this.usuarioid.address?.address || '',
          company: this.usuarioid.company?.name || '',
          jobTitle: this.usuarioid.company?.title || ''
        };
      } catch (error) {
        console.error('Error al obtener usuario:', error.response?.data);
        this.$router.push('/dashboard');
      }
    }
  },

  mounted() {
    this.fetchAdminData();
    this.fetchUserData();
  }
};
</script>

<style scoped>
/* Estilos base */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.edit-user-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

/* Header */
.edit-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 1rem 2rem;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 1400px;
  margin: 0 auto;
}

.header-left {
  display: flex;
  align-items: center;
}

.back-btn {
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: white;
  padding: 10px 16px;
  border-radius: 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
  text-decoration: none;
}

.back-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-2px);
}

.header-center {
  display: flex;
  align-items: center;
}

.page-title {
  display: flex;
  align-items: center;
  gap: 15px;
}

.title-icon {
  width: 50px;
  height: 50px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  backdrop-filter: blur(10px);
}

.title-icon i {
  font-size: 24px;
  color: white;
}

.page-title h1 {
  color: white;
  font-size: 24px;
  font-weight: 700;
}

.header-right {
  display: flex;
  align-items: center;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 12px;
  background: rgba(255, 255, 255, 0.1);
  padding: 8px 16px;
  border-radius: 25px;
  backdrop-filter: blur(10px);
}

.user-avatar {
  width: 35px;
  height: 35px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.user-avatar i {
  color: white;
  font-size: 16px;
}

.user-details {
  display: flex;
  flex-direction: column;
}

.user-name {
  color: white;
  font-weight: 600;
  font-size: 14px;
}

.user-id {
  color: rgba(255, 255, 255, 0.8);
  font-size: 12px;
}

/* Main content */
.edit-main {
  padding: 2rem;
  max-width: 1400px;
  margin: 0 auto;
}

.edit-content {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 2rem;
}

/* Form container */
.form-container {
  background: white;
  border-radius: 16px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.edit-form {
  padding: 2rem;
}

/* Form sections */
.form-section {
  margin-bottom: 2rem;
}

.section-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 1.5rem;
  padding-bottom: 1rem;
  border-bottom: 2px solid #f1f5f9;
}

.section-header i {
  color: #667eea;
  font-size: 20px;
}

.section-header h3 {
  color: #2d3748;
  font-size: 18px;
  font-weight: 600;
}

/* Form grid */
.form-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group.full-width {
  grid-column: 1 / -1;
}

.form-label {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
  color: #4a5568;
  font-weight: 500;
  font-size: 14px;
}

.form-label i {
  color: #667eea;
  font-size: 14px;
}

.form-input, .form-textarea, select {
  padding: 12px 16px;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  font-size: 14px;
  transition: all 0.3s ease;
  background: white;
}

.form-input:focus, .form-textarea:focus, select:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.form-textarea {
  resize: vertical;
  min-height: 80px;
}

/* Form actions */
.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  padding-top: 2rem;
  border-top: 2px solid #f1f5f9;
  margin-top: 2rem;
}

.btn-secondary, .btn-primary {
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: all 0.3s ease;
  position: relative;
}

.btn-secondary {
  background: #e2e8f0;
  color: #4a5568;
}

.btn-secondary:hover {
  background: #cbd5e0;
  transform: translateY(-2px);
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(102, 126, 234, 0.3);
}

.btn-primary:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.btn-content {
  display: flex;
  align-items: center;
  gap: 8px;
}

.btn-loader {
  position: absolute;
  right: 16px;
  top: 50%;
  transform: translateY(-50%);
}

.spinner {
  width: 16px;
  height: 16px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-top: 2px solid white;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

/* User panel */
.user-panel {
  background: white;
  border-radius: 16px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  height: fit-content;
  position: sticky;
  top: 2rem;
}

.panel-header {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 1.5rem;
  border-bottom: 2px solid #f1f5f9;
}

.panel-header i {
  color: #667eea;
  font-size: 18px;
}

.panel-header h3 {
  color: #2d3748;
  font-size: 16px;
  font-weight: 600;
}

.user-preview {
  padding: 1.5rem;
}

.preview-avatar {
  width: 80px;
  height: 80px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 1rem;
}

.preview-avatar i {
  font-size: 32px;
  color: white;
}

.preview-info {
  text-align: center;
  margin-bottom: 1.5rem;
}

.preview-info h4 {
  color: #2d3748;
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 4px;
}

.preview-username {
  color: #667eea;
  font-weight: 500;
  margin-bottom: 4px;
}

.preview-email, .preview-phone {
  color: #718096;
  font-size: 14px;
  margin-bottom: 2px;
}

.preview-stats {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.stat-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 0;
  border-bottom: 1px solid #f1f5f9;
}

.stat-label {
  color: #718096;
  font-size: 14px;
}

.stat-value {
  color: #2d3748;
  font-weight: 600;
  font-size: 14px;
}

/* Responsive */
@media (max-width: 1024px) {
  .edit-content {
    grid-template-columns: 1fr;
  }
  
  .user-panel {
    position: static;
  }
}

@media (max-width: 768px) {
  .edit-header {
    padding: 1rem;
  }
  
  .header-content {
    flex-direction: column;
    gap: 1rem;
  }
  
  .header-center {
    order: -1;
  }
  
  .edit-main {
    padding: 1rem;
  }
  
  .edit-form {
    padding: 1.5rem;
  }
  
  .form-grid {
    grid-template-columns: 1fr;
  }
  
  .form-actions {
    flex-direction: column;
  }
  
  .btn-secondary, .btn-primary {
    width: 100%;
    justify-content: center;
  }
}

/* Animaciones */
.edit-user-container {
  animation: fadeIn 0.5s ease-out;
}

.form-section {
  animation: slideInUp 0.6s ease-out;
}

.form-section:nth-child(1) { animation-delay: 0.1s; }
.form-section:nth-child(2) { animation-delay: 0.2s; }
.form-section:nth-child(3) { animation-delay: 0.3s; }

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes slideInUp {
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