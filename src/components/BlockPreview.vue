

<template>
  <div class="card card-w70">
    <template v-if="blocks.length">
      <template v-for="(block, index) in blocks" :key="index">
        <div v-if="block.type === 'avatar'" class="avatar">
          <img :src="block.value" alt="">
        </div>
        <component
            v-else
            :is="getTag(block.type)"
            v-html="block.value"
        />
      </template>
    </template>

    <h3 v-else>Добавьте первый блок, чтобы увидеть результат</h3>
  </div>
</template>

<script setup>
 const props = defineProps({
   blocks: {
     type: Array,
     default: () => [],
   }
 })

 function  getTag (type) {
   switch (type) {
     case 'title': return 'h1'
     case 'subtitle': return 'h2'
     case 'avatar': return 'img'
     case 'text': return 'p'
     default: return 'div'
   }
 }
</script>

<style scoped>
.avatar {
  display: flex;
  justify-content: center;
}

.avatar img {
  width: 150px;
  height: 150px;
  border-radius: 50%;
}
</style>