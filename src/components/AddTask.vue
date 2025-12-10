<template>
  <form @submit.prevent="handleSubmit">
    <input
      v-model="input"
      type="text"
      placeholder="Nova tarefa"
    />
    <button type="submit">Adicionar</button>
  </form>
</template>

<script setup>
import { ref, defineEmits } from 'vue';

const input = ref('');

function handleSubmit() {
  if (input.value.trim()) {
    emit('add-task', input.value.trim());
    input.value = '';
  }
}

const emit = defineEmits(['add-task']);
</script>