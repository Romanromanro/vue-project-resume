<script setup>
import {ref} from "vue";

const emit = defineEmits(['add-block'])

const textarea = ref('')
const typeBlock = ref('title')

function submit() {
  emit('add-block', {
    type: typeBlock.value,
    value: textarea.value,
  })
  textarea.value = ''
  console.log(emit)
}
</script>

<template>
  <form @submit.prevent="submit" class="card card-w30">
    <div class="form-control">
      <label for="type">Тип блока</label>
      <select v-model="typeBlock" id="type">
        <option value="title">Заголовок</option>
        <option value="subtitle">Подзаголовок</option>
        <option value="avatar">Аватар</option>
        <option value="text">Текст</option>
      </select>
    </div>

    <div class="form-control">
      <label for="value">Значение</label>
      <textarea v-model="textarea" id="value" rows="3"></textarea>
    </div>

    <button :disabled="!textarea.length" class="btn primary">Добавить</button>
  </form>
</template>

<style scoped>

</style>