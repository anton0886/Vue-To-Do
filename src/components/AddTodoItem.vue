<template>
  <form @submit.prevent="onSubmit">
    <input type="text" v-model="title" aria-label="New todo title" placeholder="New todo..." />
    <button type="submit">Create</button>
  </form>
</template>

<script setup>
import { ref } from 'vue';

const emit = defineEmits(['add-todo']);
const title = ref('');

const onSubmit = () => {
  if (title.value.trim()) {
    const newTodo = {
      id: Date.now(),
      title: title.value,
      completed: false,
    };
    emit('add-todo', newTodo);
    title.value = '';
  }
};
</script>

<style scoped>
form {
  display: flex;
}
input {
  width: 400px;
}
</style>
