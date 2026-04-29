<template>
  <div>
    <h2>用户登录</h2>
    <form @submit.prevent="handleLogin">
      <input
        v-model="username"
        type="text"
        placeholder="用户名"
        required
      />
      <input
        v-model="password"
        type="password"
        placeholder="密码"
        required
      />
      <p v-if="error" class="error">{{ error }}</p>
      <button type="submit" class="submit-btn" :disabled="loading">
        {{ loading ? '登录中...' : '登录' }}
      </button>
    </form>
  </div>
</template>

<script>
import { ref } from 'vue';
import { authService } from '../services/api.js';

export default {
  name: 'LoginForm',
  emits: ['login-success'],
  setup(props, { emit }) {
    const username = ref('');
    const password = ref('');
    const error = ref('');
    const loading = ref(false);

    const handleLogin = async () => {
      error.value = '';
      loading.value = true;

      try {
        const response = await authService.login(username.value, password.value);
        localStorage.setItem('access_token', response.access_token);
        emit('login-success');
      } catch (err) {
        error.value = err.response?.data?.detail || '登录失败，请检查用户名和密码';
      } finally {
        loading.value = false;
      }
    };

    return {
      username,
      password,
      error,
      loading,
      handleLogin,
    };
  },
};
</script>
