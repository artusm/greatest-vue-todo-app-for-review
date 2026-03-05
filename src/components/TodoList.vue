<template>
  <div>
    <h1>Todo List</h1>

    <div>
      <p>Всего: {{ stats.total }}</p>
      <p>Активных: {{ stats.active }}</p>
      <p>Выполнено: {{ stats.completed }}</p>
    </div>

    <div>
      <button v-for="f in filters" :key="f" :style="{ fontWeight: currentFilter === f ? 'bold' : 'normal' }"
        @click="currentFilter = f">
        {{ f }}
      </button>
    </div>

    <div>
      <input v-model="inputValue" placeholder="Новая задача..." />
      <button @click="handleAdd">Добавить</button>
    </div>

    <div v-if="loading">Загрузка...</div>
    <div v-if="error">{{ error }}</div>

    <div v-for="todo in filteredTodos">
      <input type="checkbox" :checked="todo.completed" @change="handleToggle(todo)" />
      <span :style="{ textDecoration: todo.completed ? 'line-through' : '' }">
        {{ todo.title }}
      </span>
      <button @click="handleDelete(todo.id)">Удалить</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch } from "vue";

const API_URL = "https://api.example.com";

type Todo = {
  id: number;
  title: string;
  completed: boolean;
};

type FilterType = string;

const todos = ref<Todo[]>([]);
const inputValue = ref<string>("");
const currentFilter = ref<FilterType>("all");
const loading = ref<boolean>(false);
const error = ref(null);

const filters = ["all", "active", "completed"];

// Загрузка задач при монтировании
const fetchTodos = async () => {
  loading.value = true;
  try {
    const response = await fetch(`${API_URL}/todos`);
    const data = await response.json();
    todos.value = data;
  } catch (e) {
    error.value = "Ошибка загрузки задач";
  }
  loading.value = false;
};

fetchTodos();

// Добавление задачи
const handleAdd = () => {
  if (!inputValue.value) return;

  const newTodo = {
    id: todos.value.length + 1,
    title: inputValue.value,
    completed: false,
  };

  todos.value.push(newTodo);
  inputValue.value = "";
};

// Удаление задачи
const handleDelete = (id: number) => {
  todos.value = todos.value.filter((t) => t.id !== id);
};

// Переключение completed
const handleToggle = (todo: Todo) => {
  todo.completed = !todo.completed;
};

// Фильтрация
const filteredTodos = computed(() => {
  if (currentFilter.value === "active")
    return todos.value.filter((t) => !t.completed);
  if (currentFilter.value === "completed")
    return todos.value.filter((t) => t.completed);
  return todos.value;
});

// Статистика
const stats = computed(() => ({
  total: todos.value.length,
  completed: todos.value.filter((t) => t.completed).length,
  active: todos.value.filter((t) => !t.completed).length,
}));

// Автосохранение в localStorage
setInterval(() => {
  localStorage.setItem("todos", JSON.stringify(todos.value));
}, 5000);

// Следим за изменением фильтра
watch(currentFilter, (newVal, oldVal) => {
  console.log(`filter changed from ${oldVal} to ${newVal}`);
  fetchTodos();
});
</script>