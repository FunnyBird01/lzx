<template>
  <div id="app">
    <nav v-if="!isLoggedIn">
      <button @click="currentView = 'login'" :class="{ active: currentView === 'login' }">登录</button>
      <button @click="currentView = 'register'" :class="{ active: currentView === 'register' }">注册</button>
    </nav>
    <nav v-else>
      <span>欢迎, {{ currentUser?.username }}</span>
      <button @click="handleLogout">退出登录</button>
    </nav>

    <div class="container">
      <LoginForm v-if="currentView === 'login' && !isLoggedIn" @login-success="handleLoginSuccess" />
      <RegisterForm v-if="currentView === 'register' && !isLoggedIn" @register-success="handleRegisterSuccess" />
      <UserInfo v-if="isLoggedIn" :user="currentUser" />
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue';
import LoginForm from './components/LoginForm.vue';
import RegisterForm from './components/RegisterForm.vue';
import UserInfo from './components/UserInfo.vue';
import { authService } from './services/api.js';

export default {
  name: 'App',
  components: {
    LoginForm,
    RegisterForm,
    UserInfo,
  },
  setup() {
    const currentView = ref('login');
    const currentUser = ref(null);

    const isLoggedIn = computed(() => {
      return localStorage.getItem('access_token') !== null && currentUser.value !== null;
    });

    const handleLoginSuccess = async () => {
      try {
        currentUser.value = await authService.getCurrentUser();
      } catch (error) {
        console.error('Failed to fetch user info:', error);
      }
    };

    const handleRegisterSuccess = () => {
      currentView.value = 'login';
    };

    const handleLogout = () => {
      authService.logout();
      currentUser.value = null;
      currentView.value = 'login';
    };

    onMounted(async () => {
      if (localStorage.getItem('access_token')) {
        try {
          currentUser.value = await authService.getCurrentUser();
        } catch (error) {
          localStorage.removeItem('access_token');
        }
      }
    });

    return {
      currentView,
      currentUser,
      isLoggedIn,
      handleLoginSuccess,
      handleRegisterSuccess,
      handleLogout,
    };
  },
};
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

#app {
  text-align: center;
}

nav {
  background: rgba(255, 255, 255, 0.9);
  padding: 15px 30px;
  border-radius: 10px;
  margin-bottom: 20px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

nav button {
  background: none;
  border: none;
  padding: 10px 20px;
  margin: 0 5px;
  cursor: pointer;
  font-size: 16px;
  border-radius: 5px;
  transition: all 0.3s;
}

nav button:hover {
  background: #667eea;
  color: white;
}

nav button.active {
  background: #667eea;
  color: white;
}

nav span {
  margin-right: 20px;
  font-weight: bold;
  color: #333;
}

.container {
  background: rgba(255, 255, 255, 0.95);
  padding: 40px;
  border-radius: 15px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
  min-width: 350px;
}

form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

input {
  padding: 12px 15px;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
  transition: border-color 0.3s;
}

input:focus {
  outline: none;
  border-color: #667eea;
}

button.submit-btn {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  padding: 12px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
  font-weight: bold;
  transition: transform 0.2s;
}

button.submit-btn:hover {
  transform: translateY(-2px);
}

.error {
  color: #e74c3c;
  font-size: 14px;
}

.success {
  color: #27ae60;
  font-size: 14px;
}

h2 {
  color: #333;
  margin-bottom: 20px;
}

.user-info {
  text-align: left;
}

.user-info p {
  margin: 10px 0;
  color: #555;
}

.user-info strong {
  color: #333;
}
</style>
