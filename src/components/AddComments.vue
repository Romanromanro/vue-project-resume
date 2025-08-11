<script setup>
const props = defineProps({
  comments: {
    type: Array
  },
  isLoading: {
    type: Boolean,
  },
  renderComments: {
    type: Function,
  }
})
</script>

<template>
  <p>
    <button @click="renderComments" class="btn primary">Загрузить комментарии</button>
  </p>
  <div class="card">
    <h2>Комментарии</h2>
    <div v-if="comments.length === 0">Нет комментариев для отображения</div>
    <ul v-else class="list">
      <li v-for="comment in comments" :key="comment.id" class="list-item">
        <div>
          <p><strong>{{ comment.email }}</strong></p>
          <small>{{ comment.body }}</small>
        </div>
      </li>
    </ul>
  </div>
  <div v-if="isLoading" class="loader"></div>

</template>
