<template>
  <div class="container">
    <h1>CONTROLE DE TAREFAS</h1>
    <TaskList />
  </div>
</template>

<script setup>
import TaskList from "./components/TaskList.vue";
</script>

<style>
body {
  font-family: "Poppins", sans-serif;
  background-color: #121212;
  color: #e0e0e0;
  margin: 0;
  padding: 0;
}

.container {
  max-width: 600px;
  margin: 60px auto;
  background: #000000ff;
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 0 15px rgba(255, 255, 255, 0.1);
}
  
h1 {
  text-align: center;
  color: #00ff88;
}
</style>

