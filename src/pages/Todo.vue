<template>
  <div class="p-6">
    <h1 class="text-3xl font-bold mb-6">Todo List</h1>

    <!-- 입력창 + 추가 버튼 -->
    <div class="flex gap-3 mb-6">
      <input
        v-model="newTodo"
        type="text"
        class="border p-2 rounded w-64"
        placeholder="할 일을 입력하세요"
      />

      <button @click="addTodo" class="bg-blue-500 text-white px-4 py-2 rounded">
        추가
      </button>
    </div>

    <!-- Todo 리스트 -->
    <ul class="space-y-2">
      <li
        v-for="todo in todos"
        :key="todo.id"
        class="flex items-center gap-3 p-2 border rounded"
      >
        <input type="checkbox" v-model="todo.completed" />

        <span :class="todo.completed ? 'line-through text-gray-400' : ''">
          {{ todo.text }}
        </span>

        <button @click="removeTodo(todo.id)" class="text-red-500 ml-auto">
          삭제
        </button>
      </li>
    </ul>
  </div>
</template>

<script setup lang="ts">
import { ref, watch, onMounted } from 'vue'

const newTodo = ref('')

const todos = ref<Array<{ id: number; text: string; completed: boolean }>>([])

const addTodo = () => {
  if (!newTodo.value.trim()) return

  todos.value.push({
    id: Date.now(),
    text: newTodo.value,
    completed: false,
  })

  newTodo.value = ''
}

const removeTodo = (id: number) => {
  todos.value = todos.value.filter((todo) => todo.id !== id)
}

watch(
  todos,
  (newValue) => {
    localStorage.setItem('todos', JSON.stringify(newValue))
  },
  { deep: true }
)

onMounted(() => {
  const saved = localStorage.getItem('todos')
  if (saved) {
    todos.value = JSON.parse(saved)
  }
})
</script>
