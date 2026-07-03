<script setup>
import { ref, onMounted } from 'vue'

// 定义两个响应式变量：一个是用户列表，一个是加载状态
const users = ref([])
const loading = ref(true)
const errorMsg = ref('')

// 当页面刚一加载时 (onMounted)，就去 Vercel 后端拉取数据
onMounted(() => {
  // 👉 这里的网址换成你刚才部署在 Vercel 上的真实外网链接！
  fetch('https://my-fullstack-app-lovat.vercel.app/users')
    .then((response) => response.json())
    .then((result) => {
      // 记得咱们后端的格式是 { message: '...', data: [...] }
      users.value = result.data
      loading.value = false
    })
    .catch((error) => {
      console.error('拉取失败:', error)
      errorMsg.value = '哎呀，数据拉取失败了，是不是忘了加 CORS？'
      loading.value = false
    })
})
</script>

<template>
  <div class="container">
    <h1>🚀 我的全栈探索者花名册</h1>

    <p v-if="loading" class="loading">📡 正在穿越公网呼叫 Vercel 后端...</p>

    <p v-else-if="errorMsg" class="error">{{ errorMsg }}</p>

    <ul v-else>
      <li v-for="user in users" :key="user.id">
        <strong>{{ user.username }}</strong>
        <span>({{ user.email }})</span>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.container {
  font-family: sans-serif;
  max-width: 500px;
  margin: 40px auto;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}
h1 {
  color: #42b883;
}
.loading {
  color: #666;
  font-style: italic;
}
.error {
  color: #ff4a4a;
  font-weight: bold;
}
li {
  margin-bottom: 10px;
  font-size: 18px;
}
span {
  color: #888;
  font-size: 14px;
}
</style>
