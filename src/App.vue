<script setup>
import { ref, onMounted } from 'vue'
import api from './config'

const posts = ref([])

onMounted(() => {
  api.get("/posts").then(res => {
    posts.value = res.data.posts
  })
})
</script>

<template>
  <div class="cards">
    <div class="card" v-for="post in posts" :key="post.id">
      <h2>{{ post.title }}</h2>
      <p>{{ post.body }}</p>
      <div class="meta">
        <p>likes: {{ post.reactions.likes }}</p>
        <p>views: {{ post.views }}</p>
      </div>
    </div>
  </div>
</template>

<style>
.cards {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 25px;
  padding: 30px;
}

.card {
  border: 1px solid white;
  border-radius: 8px;
  padding: 20px;
  box-sizing: border-box;
  min-height: 200px; 
}

.card h2 {
  font-size: 20px;
  margin-bottom: 12px;
}

.card p {
  font-size: 16px;
  line-height: 1.4;
  margin-bottom: 12px;
}

.meta {
  display: flex;
  justify-content: space-between;
  font-weight: bold;
  font-size: 14px;
  border-top: 1px solid #ccc;
  padding-top: 8px;
}
</style>