<template>
  <div>
    <div class="input-group">
      <input 
        v-model="newTask" 
        placeholder="Въведете нова задача"
        @keyup.enter="addTask"
      />
      <button @click="addTask">Добави</button>
    </div>

    <ul>
      <TodoItem
        v-for="task in tasks"
        :key="task.id"
        :task="task"
        @remove="removeTask(task.id)"
        @toggle="toggleTask(task)"
      />
    </ul>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue'
import TodoItem from './TodoItem.vue'

const tasks = ref([])
const newTask = ref("")

onMounted(() => {
  const saved = localStorage.getItem('tasks')
  if (saved) {
    tasks.value = JSON.parse(saved)
  }
})

watch(tasks, (newTasks) => {
  localStorage.setItem('tasks', JSON.stringify(newTasks))
}, { deep: true })

function addTask() {
  if (newTask.value.trim() !== "") {
    tasks.value.push({
      id: Date.now(),
      text: newTask.value,
      completed: false
    })
    newTask.value = ""
  }
}

function removeTask(id) {
  tasks.value = tasks.value.filter(task => task.id !== id)
}

function toggleTask(task) {
  task.completed = !task.completed
}
</script>
