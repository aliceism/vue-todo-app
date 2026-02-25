<template>
  <li :class="{ completed: task.completed }">
    <span @click="toggleTask">
      {{ task.text }}
    </span>
    <button class="delete-btn" @click="removeTask">
      X
    </button>
  </li>
</template>

<script setup>
defineProps({
  task: Object
})

const emit = defineEmits(['remove', 'toggle'])

function removeTask() {
  emit('remove')
}

function toggleTask() {
  emit('toggle')
}
</script>
