<template>
  <li>
    <span :class="{ done: todo.completed }">
      <input
        type="checkbox"
        :checked="todo.completed"
        @change="$emit('toggle-todo', todo.id)"
        aria-label="Toggle completion"
      />
      <strong>{{ index + 1 }}</strong>
      {{ upperCaseTitle }}
    </span>
    <button class="button" @click="$emit('remove-todo', todo.id)" aria-label="Remove item">
      &times;
    </button>
  </li>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  todo: {
    type: Object,
    required: true,
  },
  index: Number,
});

defineEmits(['remove-todo', 'toggle-todo']);

const upperCaseTitle = computed(() => {
  return props.todo.title.toUpperCase();
});
</script>

<style scoped>
li {
  border: 1px solid #ccc;
  display: flex;
  justify-content: space-between;
  padding: 0.5rem 2rem;
  margin-bottom: 1rem;
}

.button {
  background: red;
  color: #fff;
  border-radius: 50%;
  font-weight: bold;
  border: none;
  cursor: pointer;
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.done {
  text-decoration: line-through;
}

input {
  margin-right: 1rem;
}
</style>
