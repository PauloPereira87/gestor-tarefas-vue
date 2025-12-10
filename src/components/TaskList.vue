<template>
  <ul>
    <TaskItem
      v-for="task in props.tasks"
      :key="task.id"
      :task="task"
      @toggle-task="$emit('toggle-task', task.id)"
      @remove-task="$emit('remove-task', task.id)"
    />
  </ul>
</template>

<script setup>
import TaskItem from './TaskItem.vue';
import { defineProps } from 'vue';

const props = defineProps({
  tasks: Array
});
</script>