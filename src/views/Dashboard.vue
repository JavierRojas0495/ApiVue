<template>
  <div class="dashboard-container">
    <!-- Header moderno -->
    <header class="dashboard-header">
      <div class="header-content">
        <div class="header-left">
          <div class="logo-section">
            <div class="logo-icon">
              <i class="fas fa-chart-line"></i>
            </div>
            <h1 class="logo-text">Dashboard</h1>
          </div>
        </div>
        
        <div class="header-right">
          <div class="user-info" v-if="usuario">
            <div class="user-avatar">
              <i class="fas fa-user"></i>
            </div>
            <div class="user-details">
              <span class="user-name">{{ usuario.firstName }} {{ usuario.lastName }}</span>
              <span class="user-role">Administrador</span>
            </div>
          </div>
          <button class="logout-btn" @click="logout">
            <i class="fas fa-sign-out-alt"></i>
            <span>Cerrar Sesión</span>
          </button>
        </div>
      </div>
    </header>

    <!-- Contenido principal -->
    <main class="dashboard-main">
      <div class="dashboard-content">
        <!-- Estadísticas -->
        <div class="stats-section">
          <div class="stats-grid">
            <div class="stat-card">
              <div class="stat-icon">
                <i class="fas fa-users"></i>
              </div>
              <div class="stat-info">
                <h3 class="stat-number">{{ usuarios ? usuarios.length : 0 }}</h3>
                <p class="stat-label">Usuarios Totales</p>
              </div>
            </div>
            
            <div class="stat-card">
              <div class="stat-icon">
                <i class="fas fa-user-check"></i>
              </div>
              <div class="stat-info">
                <h3 class="stat-number">{{ usuarios ? usuarios.filter(u => u.active).length : 0 }}</h3>
                <p class="stat-label">Usuarios Activos</p>
              </div>
            </div>
            
            <div class="stat-card">
              <div class="stat-icon">
                <i class="fas fa-envelope"></i>
              </div>
              <div class="stat-info">
                <h3 class="stat-number">{{ usuarios ? usuarios.filter(u => u.email).length : 0 }}</h3>
                <p class="stat-label">Con Email</p>
              </div>
            </div>
            
            <div class="stat-card">
              <div class="stat-icon">
                <i class="fas fa-phone"></i>
              </div>
              <div class="stat-info">
                <h3 class="stat-number">{{ usuarios ? usuarios.filter(u => u.phone).length : 0 }}</h3>
                <p class="stat-label">Con Teléfono</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Tabla de usuarios -->
        <div class="table-section">
          <div class="table-header">
            <h2 class="section-title">
              <i class="fas fa-list"></i>
              Lista de Usuarios
            </h2>
            <div class="table-actions">
              <div class="search-box">
                <i class="fas fa-search search-icon"></i>
                <input 
                  type="text" 
                  v-model="searchTerm" 
                  placeholder="Buscar usuarios..."
                  class="search-input"
                >
              </div>
            </div>
          </div>

          <div class="table-container">
            <table class="users-table">
              <thead>
                <tr>
                  <th>ID</th>
                  <th>Nombre</th>
                  <th>Apellido</th>
                  <th>Email</th>
                  <th>Teléfono</th>
                  <th>Acciones</th>
                </tr>
              </thead>
              <tbody>
                <tr 
                  v-for="usuario in filteredUsers" 
                  :key="usuario.id" 
                  class="user-row"
                  @click="editUser(usuario.id)"
                >
                  <td class="user-id">{{ usuario.id }}</td>
                  <td class="user-name-cell">{{ usuario.firstName }}</td>
                  <td class="user-lastname">{{ usuario.lastName }}</td>
                  <td class="user-email">{{ usuario.email }}</td>
                  <td class="user-phone">{{ usuario.phone }}</td>
                  <td class="user-actions">
                    <button class="action-btn edit-btn" @click.stop="editUser(usuario.id)">
                      <i class="fas fa-edit"></i>
                    </button>
                    <button class="action-btn view-btn" @click.stop="viewUser(usuario.id)">
                      <i class="fas fa-eye"></i>
                    </button>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </main>

    <!-- Footer moderno -->
    <footer class="dashboard-footer">
      <div class="footer-content">
        <p>&copy; 2025 Sistema API. Todos los derechos reservados.</p>
        <div class="footer-links">
          <a href="#" class="footer-link">Política de Privacidad</a>
          <a href="#" class="footer-link">Términos de Servicio</a>
          <a href="#" class="footer-link">Soporte</a>
        </div>
      </div>
    </footer>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'DashboardView',
  data() {
    return {
      usuarios: null,
      usuario: null,
      searchTerm: '',
      loading: false
    };
  },
  computed: {
    filteredUsers() {
      if (!this.usuarios) return [];
      
      return this.usuarios.filter(user => {
        const searchLower = this.searchTerm.toLowerCase();
        return (
          user.firstName.toLowerCase().includes(searchLower) ||
          user.lastName.toLowerCase().includes(searchLower) ||
          user.email.toLowerCase().includes(searchLower) ||
          user.phone.includes(searchLower) ||
          user.id.toString().includes(searchLower)
        );
      });
    }
  },
  methods: {
    editUser(id) {
      console.log('Editar usuario con ID:', id);
      const token = localStorage.getItem('token');

      if (!token) {
        this.$router.push('/');
        return;
      }

      this.$router.push({ name: 'EditUser', params: { id: id } });
    },
    
    viewUser(id) {
      console.log('Ver usuario con ID:', id);
      // Aquí puedes implementar la vista de usuario
    },
    
    logout() {
      localStorage.removeItem('token');
      this.$router.push('/');
    },
    
    async fetchUserData() {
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
        this.usuario = response.data;
      } catch (error) {
        console.error('Error al obtener usuario:', error.response?.data);
        this.$router.push('/');
      }
    },
    
    async fetchUsers() {
      this.loading = true;
      try {
        const response = await axios.get('https://dummyjson.com/users');
        this.usuarios = response.data.users;
      } catch (error) {
        console.error('Error al obtener usuarios:', error.response?.data);
        this.$router.push('/');
      } finally {
        this.loading = false;
      }
    }
  },
  mounted() {
    this.fetchUserData();
    this.fetchUsers();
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

.dashboard-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

/* Header */
.dashboard-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 1rem 2rem;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  position: sticky;
  top: 0;
  z-index: 100;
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

.logo-section {
  display: flex;
  align-items: center;
  gap: 15px;
}

.logo-icon {
  width: 50px;
  height: 50px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  backdrop-filter: blur(10px);
}

.logo-icon i {
  font-size: 24px;
  color: white;
}

.logo-text {
  color: white;
  font-size: 24px;
  font-weight: 700;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 20px;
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

.user-role {
  color: rgba(255, 255, 255, 0.8);
  font-size: 12px;
}

.logout-btn {
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: white;
  padding: 8px 16px;
  border-radius: 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
}

.logout-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-2px);
}

/* Main content */
.dashboard-main {
  padding: 2rem;
  max-width: 1400px;
  margin: 0 auto;
}

.dashboard-content {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

/* Stats section */
.stats-section {
  margin-bottom: 2rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
}

.stat-card {
  background: white;
  padding: 1.5rem;
  border-radius: 16px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
  display: flex;
  align-items: center;
  gap: 1rem;
  transition: all 0.3s ease;
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.stat-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.15);
}

.stat-icon {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.stat-icon i {
  font-size: 24px;
  color: white;
}

.stat-info {
  flex: 1;
}

.stat-number {
  font-size: 28px;
  font-weight: 700;
  color: #2d3748;
  margin-bottom: 4px;
}

.stat-label {
  color: #718096;
  font-size: 14px;
  font-weight: 500;
}

/* Table section */
.table-section {
  background: white;
  border-radius: 16px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.table-header {
  padding: 1.5rem;
  border-bottom: 1px solid #e2e8f0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);
}

.section-title {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #2d3748;
  font-size: 20px;
  font-weight: 600;
}

.section-title i {
  color: #667eea;
}

.table-actions {
  display: flex;
  gap: 1rem;
}

.search-box {
  position: relative;
}

.search-icon {
  position: absolute;
  left: 12px;
  top: 50%;
  transform: translateY(-50%);
  color: #a0aec0;
  font-size: 16px;
}

.search-input {
  padding: 10px 10px 10px 40px;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  font-size: 14px;
  width: 250px;
  transition: all 0.3s ease;
}

.search-input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

/* Table */
.table-container {
  overflow-x: auto;
}

.users-table {
  width: 100%;
  border-collapse: collapse;
}

.users-table th {
  background: #f8fafc;
  padding: 1rem;
  text-align: left;
  font-weight: 600;
  color: #2d3748;
  border-bottom: 2px solid #e2e8f0;
  font-size: 14px;
}

.users-table td {
  padding: 1rem;
  border-bottom: 1px solid #e2e8f0;
  font-size: 14px;
}

.user-row {
  transition: all 0.3s ease;
  cursor: pointer;
}

.user-row:hover {
  background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);
  transform: scale(1.01);
}

.user-id {
  font-weight: 600;
  color: #667eea;
}

.user-name-cell, .user-lastname {
  font-weight: 500;
  color: #2d3748;
}

.user-email {
  color: #667eea;
  font-weight: 500;
}

.user-phone {
  color: #718096;
}

.user-actions {
  display: flex;
  gap: 8px;
}

.action-btn {
  width: 35px;
  height: 35px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  font-size: 14px;
}

.edit-btn {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.edit-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(102, 126, 234, 0.3);
}

.view-btn {
  background: linear-gradient(135deg, #48bb78 0%, #38a169 100%);
  color: white;
}

.view-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(72, 187, 120, 0.3);
}

/* Footer */
.dashboard-footer {
  background: linear-gradient(135deg, #2d3748 0%, #1a202c 100%);
  color: white;
  padding: 1.5rem 2rem;
  margin-top: 3rem;
}

.footer-content {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.footer-links {
  display: flex;
  gap: 2rem;
}

.footer-link {
  color: rgba(255, 255, 255, 0.8);
  text-decoration: none;
  transition: all 0.3s ease;
}

.footer-link:hover {
  color: white;
  text-decoration: underline;
}

/* Responsive */
@media (max-width: 768px) {
  .dashboard-header {
    padding: 1rem;
  }
  
  .header-content {
    flex-direction: column;
    gap: 1rem;
  }
  
  .header-right {
    width: 100%;
    justify-content: space-between;
  }
  
  .dashboard-main {
    padding: 1rem;
  }
  
  .stats-grid {
    grid-template-columns: 1fr;
  }
  
  .table-header {
    flex-direction: column;
    gap: 1rem;
    align-items: stretch;
  }
  
  .search-input {
    width: 100%;
  }
  
  .footer-content {
    flex-direction: column;
    text-align: center;
  }
  
  .footer-links {
    justify-content: center;
  }
}

/* Animaciones */
.dashboard-container {
  animation: fadeIn 0.5s ease-out;
}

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

.stat-card {
  animation: slideInUp 0.6s ease-out;
}

.stat-card:nth-child(1) { animation-delay: 0.1s; }
.stat-card:nth-child(2) { animation-delay: 0.2s; }
.stat-card:nth-child(3) { animation-delay: 0.3s; }
.stat-card:nth-child(4) { animation-delay: 0.4s; }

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