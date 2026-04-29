<template>
  <div>
    <h2>用户注册</h2>
    <form @submit.prevent="handleRegister">
      <input
        v-model="username"
        type="text"
        placeholder="用户名"
        required
        minlength="3"
      />
      <input
        v-model="email"
        type="email"
        placeholder="邮箱"
        required
      />
      <input
        v-model="password"
        type="password"
        placeholder="密码"
        required
        minlength="6"
      />
      <input
        v-model="confirmPassword"
        type="password"
        placeholder="确认密码"
        required
      />
      <p v-if="error" class="error">{{ error }}</p>
      <p v-if="success" class="success">{{ success }}</p>
      <button type="submit" class="submit-btn" :disabled="loading">
        {{ loading ? '注册中...' : '注册' }}
      </button>
    </form>
  </div>
</template>

<script>
import { ref } from 'vue';
import { authService } from '../services/api.js';

export default {
  name: 'RegisterForm',
  emits: ['register-success'],
  setup(props, { emit }) {
    const username = ref('');
    const email = ref('');
    const password = ref('');
    const confirmPassword = ref('');
    const error = ref('');
    const success = ref('');
    const loading = ref(false);

    const handleRegister = async () => {
      error.value = '';
      success.value = '';

      if (password.value !== confirmPassword.value) {
        error.value = '两次输入的密码不一致';
        return;
      }

      loading.value = true;

      try {
        await authService.register(username.value, email.value, password.value);
        success.value = '注册成功！请登录';
        setTimeout(() => {
          emit('register-success');
        }, 1500);
      } catch (err) {
        error.value = err.response?.data?.detail || '注册失败，请重试';
      } finally {
        loading.value = false;
      }
    };

    return {
      username,
      email,
      password,
      confirmPassword,
      error,
      success,
      loading,
      handleRegister,
    };
  },
};
</script>
