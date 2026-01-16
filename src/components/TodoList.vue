<template>
  <div>
    <ul>
      <TodoItem
        v-for="(todo, i) of todos"
        :todo="todo"
        :key="todo.id"
        :index="i"
        @remove-todo="emit('remove-todo', $event)"
        @toggle-todo="emit('toggle-todo', $event)"
      />
    </ul>
  </div>
</template>

<script setup>
import TodoItem from '@/components/TodoItem.vue';

defineProps(['todos']);
const emit = defineEmits(['remove-todo', 'toggle-todo']);
</script>

<style scoped>
ul {
  list-style: none;
  margin: 0;
  padding: 0;
}
</style>
