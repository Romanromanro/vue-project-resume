<template>
  <div class="container column">
    <block-form @add-block="addBlock"></block-form>
    <block-preview :blocks="blocks"></block-preview>
  </div>
  <div class="container">
    <add-comments :render-comments="renderComments" :comments="comments" :is-loading="isLoading"></add-comments>
    /
  </div>
</template>

<script setup>
import {ref} from "vue";
import BlockForm from "@/components/BlockForm.vue";
import BlockPreview from "@/components/BlockPreview.vue";
import AddComments from "@/components/AddComments.vue";

const isLoading = ref(false)


const blocks = ref([])

const comments = ref([])

function addBlock(block) {
  blocks.value.push({
    type: block.type,
    value: block.value
  })
}

async function renderComments() {
  isLoading.value = true;
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/comments?_limit=42")
    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);

    const data = await response.json()
    comments.value = data;
    console.log('Успешно загружено комментариев:', data.length);
  } catch (err) {
    console.error("Ошибка при загрузке:", err);
    comments.value = [];
  } finally {
    isLoading.value = false;
  }
  console.log(comments.value);
}


</script>

<style>

</style>