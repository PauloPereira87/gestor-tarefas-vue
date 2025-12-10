<template>
  <div>
    <h1>Gestor de Tarefas</h1>
    <AddTask @add-task="addTask" />
    <TaskList :tasks="tasks" @toggle-task="toggleTask" @remove-task="removeTask" />
  </div>
</template>

<script setup>
import { ref } from 'vue';
import AddTask from './components/AddTask.vue';
import TaskList from './components/TaskList.vue';

const tasks = ref([]);

function addTask(task) {
  tasks.value.push({ id: Date.now(), text: task, completed: false });
}

function toggleTask(id) {
  tasks.value = tasks.value.map(task =>
    task.id === id ? { ...task, completed: !task.completed } : task
  );
}

function removeTask(id) {
  tasks.value = tasks.value.filter(task => task.id !== id);
}
</script>