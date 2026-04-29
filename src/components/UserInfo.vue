<template>
  <div class="user-info">
    <h2>用户信息</h2>
    <p><strong>用户名:</strong> {{ user.username }}</p>
    <p><strong>邮箱:</strong> {{ user.email }}</p>
    <p><strong>注册时间:</strong> {{ formatDate(user.created_at) }}</p>
    <p><strong>用户ID:</strong> {{ user.id }}</p>
  </div>
</template>

<script>
export default {
  name: 'UserInfo',
  props: {
    user: {
      type: Object,
      required: true,
    },
  },
  setup(props) {
    const formatDate = (dateString) => {
      const date = new Date(dateString);
      return date.toLocaleString('zh-CN', {
        year: 'numeric',
        month: '2-digit',
        day: '2-digit',
        hour: '2-digit',
        minute: '2-digit',
        second: '2-digit',
      });
    };

    return {
      formatDate,
    };
  },
};
</script>
