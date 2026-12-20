<template>
  <h1>{{ msg }}</h1>
  <button @click="add">点击计数：{{ count }}</button>
</template>

<script setup>
import { ref } from 'vue'
const msg = ref('Hello Vue3')
const count = ref(0);
function add() {
  count.value++
}
</script>
