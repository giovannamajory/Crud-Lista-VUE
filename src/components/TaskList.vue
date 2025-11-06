<template>
  <div>
    <h2>TAREFAS</h2>

    <form @submit.prevent="addTask">
      <input v-model="newTask" placeholder="Digite a nova taefa" />
      <button type="submit">Adicionar</button>
    </form>

    <ul>
      <li v-for="task in tasks" :key="task.id">
        <input type="checkbox" v-model="task.done" @change="updateTask(task)" />
        <span :style="{ textDecoration: task.done ? 'line-through' : 'none' }">
          {{ task.title }}
        </span>
        <button @click="deleteTask(task.id)">🗑️</button>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";

const tasks = ref([]);       // lista de tarefas
const newTask = ref("");     // texto digitado no input

const API_URL = "http://localhost:3000/tasks";

onMounted(() => {
  fetchTasks();
});

function fetchTasks() {
  fetch(API_URL)
    .then((res) => res.json())
    .then((data) => (tasks.value = data));
}

function addTask() {
  if (!newTask.value.trim()) return;

  const task = {
    title: newTask.value,
    done: false,
  };

  fetch(API_URL, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(task),
  })
    .then((res) => res.json())
    .then((data) => {
      tasks.value.push(data);
      newTask.value = "";
    });
}

function updateTask(task) {
  fetch(`${API_URL}/${task.id}`, {
    method: "PUT",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(task),
  });
}


function deleteTask(id) {
  fetch(`${API_URL}/${id}`, { method: "DELETE" })
    .then(() => {
      tasks.value = tasks.value.filter((t) => t.id !== id);
    });
}
</script>

<style scoped>
form {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-bottom: 20px;
  width: 100%;
}
input[type="text"] {
  flex: 1;
  padding: 10px;
  border: 2px solid #073620;
  background: #000;
  color: #fff;
  border-radius: 6px;
  height: 38px;
  box-sizing: border-box;
}
button {
  background: #073620;
  color: #fff;
  border: none;
  padding: 10px 14px;
  border-radius: 6px;
  font-weight: bold;
  cursor: pointer;
  height: 38px;
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: center;
}
button:hover {
  background: #0c5835;
}
ul {
  list-style: none;
  padding: 0;
  margin: 0;
}
li {
  background: #111;
  color: #fff;
  display: flex;
  align-items: center;
  padding: 8px 10px;
  border-radius: 6px;
  margin-bottom: 8px;
  border: 2px solid #073620;
}
li input[type="checkbox"] {
  margin-right: 10px;
}
li span {
  flex: 1;
}
li button {
  margin-left: 8px;
  background: none;
  border: none;
  cursor: pointer;
  color: #fff;
}
li button:hover {
  color: red;
  transform: scale(1.1);
  transition: 0.2s;
}
</style>

