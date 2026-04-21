<template>
  <section class="todo">
    <header class="todo__header">
      <h1>To-Do</h1>
      <p class="todo__subtitle">
        {{ remaining }} of {{ todos.length }} remaining
      </p>
    </header>

    <form class="todo__form" @submit.prevent="addTodo">
      <input
        v-model.trim="draft"
        class="todo__input"
        type="text"
        placeholder="What needs to be done?"
        autofocus
      >
      <button class="todo__add" type="submit" :disabled="!draft">
        Add
      </button>
    </form>

    <div class="todo__filters">
      <button
        v-for="f in filters"
        :key="f"
        :class="['todo__filter', { 'todo__filter--active': filter === f }]"
        type="button"
        @click="filter = f"
      >
        {{ f }}
      </button>
    </div>

    <ul v-if="visibleTodos.length" class="todo__list">
      <li
        v-for="todo in visibleTodos"
        :key="todo.id"
        :class="['todo__item', { 'todo__item--done': todo.done }]"
      >
        <label class="todo__label">
          <input
            type="checkbox"
            :checked="todo.done"
            @change="toggleTodo(todo.id)"
          >
          <span class="todo__text">{{ todo.text }}</span>
        </label>
        <button
          class="todo__remove"
          type="button"
          aria-label="Remove todo"
          @click="removeTodo(todo.id)"
        >
          ×
        </button>
      </li>
    </ul>
    <p v-else class="todo__empty">
      Nothing here yet.
    </p>

    <footer v-if="hasDone" class="todo__footer">
      <button class="todo__clear" type="button" @click="clearCompleted">
        Clear completed
      </button>
    </footer>
  </section>
</template>

<script setup lang="ts">
import { computed, ref, watch } from 'vue'

interface Todo {
  id: number
  text: string
  done: boolean
}

type Filter = 'all' | 'active' | 'done'

const STORAGE_KEY = 'starter-vue3-todos'

const filters: Filter[] = ['all', 'active', 'done']
const filter = ref<Filter>('all')
const draft = ref('')
const todos = ref<Todo[]>(loadTodos())

function loadTodos(): Todo[] {
  try {
    const raw = localStorage.getItem(STORAGE_KEY)
    return raw ? JSON.parse(raw) as Todo[] : []
  }
  catch {
    return []
  }
}

watch(
  todos,
  (value) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(value))
  },
  { deep: true },
)

const remaining = computed(() => todos.value.filter(t => !t.done).length)
const hasDone = computed(() => todos.value.some(t => t.done))

const visibleTodos = computed(() => {
  if (filter.value === 'active')
    return todos.value.filter(t => !t.done)
  if (filter.value === 'done')
    return todos.value.filter(t => t.done)
  return todos.value
})

function addTodo() {
  if (!draft.value)
    return
  todos.value.push({
    id: Date.now(),
    text: draft.value,
    done: false,
  })
  draft.value = ''
}

function toggleTodo(id: number) {
  const todo = todos.value.find(t => t.id === id)
  if (todo)
    todo.done = !todo.done
}

function removeTodo(id: number) {
  todos.value = todos.value.filter(t => t.id !== id)
}

function clearCompleted() {
  todos.value = todos.value.filter(t => !t.done)
}
</script>

<style scoped>
.todo {
  max-width: 520px;
  margin: 3rem auto;
  padding: 1.75rem;
  background: #fff;
  border-radius: 14px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  font-family: system-ui, -apple-system, sans-serif;
  color: #1f2937;
}

.todo__header {
  margin-bottom: 1.25rem;
}

.todo__header h1 {
  margin: 0;
  font-size: 1.75rem;
}

.todo__subtitle {
  margin: 0.25rem 0 0;
  font-size: 0.9rem;
  color: #6b7280;
}

.todo__form {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.todo__input {
  flex: 1;
  padding: 0.6rem 0.8rem;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.15s;
}

.todo__input:focus {
  border-color: #4f46e5;
}

.todo__add {
  padding: 0 1rem;
  background: #4f46e5;
  color: #fff;
  border: none;
  border-radius: 8px;
  font-size: 0.95rem;
  cursor: pointer;
  transition: background 0.15s;
}

.todo__add:hover:not(:disabled) {
  background: #4338ca;
}

.todo__add:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.todo__filters {
  display: flex;
  gap: 0.4rem;
  margin-bottom: 0.75rem;
}

.todo__filter {
  flex: 1;
  padding: 0.4rem;
  background: #f3f4f6;
  color: #4b5563;
  border: none;
  border-radius: 6px;
  font-size: 0.85rem;
  text-transform: capitalize;
  cursor: pointer;
  transition: background 0.15s, color 0.15s;
}

.todo__filter--active {
  background: #4f46e5;
  color: #fff;
}

.todo__list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.todo__item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.6rem 0.75rem;
  background: #f9fafb;
  border-radius: 8px;
  transition: background 0.15s;
}

.todo__item:hover {
  background: #f3f4f6;
}

.todo__label {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  flex: 1;
  cursor: pointer;
}

.todo__text {
  font-size: 0.95rem;
}

.todo__item--done .todo__text {
  text-decoration: line-through;
  color: #9ca3af;
}

.todo__remove {
  background: none;
  border: none;
  color: #9ca3af;
  font-size: 1.3rem;
  line-height: 1;
  cursor: pointer;
  padding: 0 0.3rem;
  transition: color 0.15s;
}

.todo__remove:hover {
  color: #ef4444;
}

.todo__empty {
  text-align: center;
  color: #9ca3af;
  margin: 1.5rem 0;
}

.todo__footer {
  margin-top: 1rem;
  text-align: right;
}

.todo__clear {
  background: none;
  border: none;
  color: #6b7280;
  font-size: 0.85rem;
  cursor: pointer;
  text-decoration: underline;
}

.todo__clear:hover {
  color: #1f2937;
}
</style>
