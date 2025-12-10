<template>
  <li>
    <input
      type="checkbox"
      :checked="props.task.completed"
      @change="$emit('toggle-task')"
    />
    <span :style="{ textDecoration: props.task.completed ? 'line-through' : 'none' }">
      {{ props.task.text }}
    </span>
    <button @click="$emit('remove-task')">Remover</button>
  </li>
</template>

<script setup>
import { defineProps } from 'vue';

const props = defineProps({
  task: Object
});
</script>