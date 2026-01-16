<template>
  <div>
    <h2>Todo application</h2>
    <router-link to="/">Home</router-link>
    <hr />
    <AddTodoItem @add-todo="addTodo" />
    <select v-model="filter" aria-label="Filter todos">
      <option value="all">All</option>
      <option value="completed">Completed</option>
      <option value="not-completed">Not Completed</option>
    </select>
    <hr />
    <Loader v-if="loading" />
    <TodoList
      v-else-if="filteredTodos.length"
      :todos="filteredTodos"
      @remove-todo="removeTodo"
      @toggle-todo="toggleTodo"
    />
    <p v-else>No todos!</p>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';
import TodoList from '@/components/TodoList.vue';
import AddTodoItem from '@/components/AddTodoItem.vue';
import Loader from '@/components/Loader.vue';

const todos = ref([]);
const loading = ref(true);
const filter = ref('all');

onMounted(() => {
  fetch('https://jsonplaceholder.typicode.com/todos?_limit=3')
    .then((response) => response.json())
    .then((json) => {
      setTimeout(() => {
        todos.value = json;
        loading.value = false;
      }, 2000);
    });
});

const filteredTodos = computed(() => {
  if (filter.value === 'all') {
    return todos.value;
  }
  if (filter.value === 'completed') {
    return todos.value.filter((item) => item.completed);
  }
  if (filter.value === 'not-completed') {
    return todos.value.filter((item) => !item.completed);
  }
  return todos.value;
});

const removeTodo = (id) => {
  todos.value = todos.value.filter((item) => item.id !== id);
};

const addTodo = (newTodo) => {
  todos.value.push(newTodo);
};

const toggleTodo = (id) => {
  const todo = todos.value.find((t) => t.id === id);
  if (todo) {
    todo.completed = !todo.completed;
  }
};
</script>
