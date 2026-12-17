
<script setup>
import { ref, onMounted, computed, watch } from 'vue'
import AssistantChat from './components/AssistantChat.vue'

const todos = ref([])
const name = ref('')
const input_content = ref('')
const input_category = ref(null)

const activeFilter = ref('all')
const editingId = ref(null)
const editContent = ref('')

const todos_asc = computed(() =>
  [...todos.value].sort((a, b) => a.createdAt - b.createdAt)
)

const completedCount = computed(() =>
  todos.value.filter((todo) => todo.done).length
)

const pendingCount = computed(() =>
  todos.value.filter((todo) => !todo.done).length
)

const progress = computed(() =>
  todos.value.length
    ? Math.round((completedCount.value / todos.value.length) * 100)
    : 0
)

const filteredTodos = computed(() => {
  if (activeFilter.value === 'pending') {
    return todos_asc.value.filter((todo) => !todo.done)
  }

  if (activeFilter.value === 'completed') {
    return todos_asc.value.filter((todo) => todo.done)
  }

  return todos_asc.value
})

watch(name, (newVal) => {
  localStorage.setItem('name', newVal)
})

watch(
  todos,
  (newVal) => {
    localStorage.setItem('todos', JSON.stringify(newVal))
  },
  { deep: true }
)

const addTodo = () => {
  const content = input_content.value.trim()

  if (!content || !input_category.value) return

  todos.value.push({
    id: `${Date.now()}-${Math.random().toString(16).slice(2)}`,
    content,
    category: input_category.value,
    done: false,
    createdAt: Date.now(),
  })

  input_content.value = ''
  input_category.value = null
}

const startEditing = (todo) => {
  editingId.value = todo.id
  editContent.value = todo.content
}

const saveEdit = (todo) => {
  const content = editContent.value.trim()

  if (!content) return

  todo.content = content
  editingId.value = null
  editContent.value = ''
}

const cancelEdit = () => {
  editingId.value = null
  editContent.value = ''
}

const removeTodo = (todo) => {
  todos.value = todos.value.filter((item) => item.id !== todo.id)

  if (editingId.value === todo.id) {
    cancelEdit()
  }
}

onMounted(() => {
  name.value = localStorage.getItem('name') || ''

  try {
    const savedTodos = JSON.parse(localStorage.getItem('todos')) || []

    todos.value = Array.isArray(savedTodos)
      ? savedTodos.map((todo) => ({
          ...todo,
          id: todo.id || `${todo.createdAt || Date.now()}-${Math.random().toString(16).slice(2)}`,
          createdAt: todo.createdAt || Date.now(),
        }))
      : []
  } catch {
    todos.value = []
  }
})
</script>

<template>
  <main class="app">
    <header class="app-header">
      <div class="brand">
        <span class="brand-mark">T</span>
        <div>
          <p class="brand-name">TASKFLOW</p>
          <span class="brand-description">Organiza tu día</span>
        </div>
      </div>

      <div class="header-status">
        <span class="status-dot"></span>
        IA local disponible
      </div>
    </header>

    <section class="greeting">
      <p class="section-eyebrow">TU ESPACIO DE PRODUCTIVIDAD</p>

      <h1>
        ¡Hola,
        <input
          id="name"
          v-model="name"
          type="text"
          placeholder="¿Cómo te llamas ?"
          aria-label="Tu nombre"
        />!
      </h1>

      <p class="greeting-description">
        Organiza tus actividades y recibe ayuda de tu asistente inteligente.
      </p>
    </section>

    <section class="dashboard" aria-label="Resumen de tareas">
      <article class="summary-card total-card">
        <div>
          <span class="summary-label">Total de tareas</span>
          <strong>{{ todos.length }}</strong>
        </div>
        <span class="summary-icon">▤</span>
      </article>

      <article class="summary-card pending-card">
        <div>
          <span class="summary-label">Pendientes</span>
          <strong>{{ pendingCount }}</strong>
        </div>
        <span class="summary-icon">◷</span>
      </article>

      <article class="summary-card completed-card">
        <div>
          <span class="summary-label">Completadas</span>
          <strong>{{ completedCount }}</strong>
        </div>
        <span class="summary-icon">✓</span>
      </article>
    </section>

    <section class="progress-panel" aria-label="Progreso de tareas">
      <div class="progress-info">
        <div>
          <p class="section-eyebrow">TU PROGRESO</p>
          <h2>Avance de tus actividades</h2>
        </div>
        <strong class="progress-percentage">{{ progress }}%</strong>
      </div>

      <div
        class="progress-track"
        role="progressbar"
        :aria-valuenow="progress"
        aria-valuemin="0"
        aria-valuemax="100"
        aria-label="Porcentaje de tareas completadas"
      >
        <div class="progress-fill" :style="{ width: `${progress}%` }"></div>
      </div>

      <p class="progress-caption">
        {{ completedCount }} de {{ todos.length }} tareas completadas
      </p>
    </section>

    <div class="workspace">
      <div class="tasks-column">
        <section class="create-todo panel">
          <div class="section-heading">
            <div>
              <p class="section-eyebrow">NUEVA ACTIVIDAD</p>
              <h2>Crear una tarea</h2>
            </div>
          </div>

          <form id="new-todo-form" @submit.prevent="addTodo">
            <label for="content">¿Qué tienes que hacer?</label>

            <input
              id="content"
              v-model="input_content"
              type="text"
              placeholder="Ej. Preparar el informe del proyecto"
              maxlength="150"
              required
            />

            <fieldset class="category-field">
              <legend>Selecciona una categoría</legend>

              <div class="options">
                <label class="category-option business-option">
                  <input
                    v-model="input_category"
                    type="radio"
                    name="category"
                    value="business"
                    required
                  />
                  <span class="category-dot"></span>
                  <span>Trabajo</span>
                </label>

                <label class="category-option personal-option">
                  <input
                    v-model="input_category"
                    type="radio"
                    name="category"
                    value="personal"
                  />
                  <span class="category-dot"></span>
                  <span>Personal</span>
                </label>
              </div>
            </fieldset>

            <button class="add-button" type="submit">
              <span>+</span> Agregar tarea
            </button>
          </form>
        </section>

        <section class="todo-list panel">
          <div class="section-heading">
            <div>
              <p class="section-eyebrow">TUS ACTIVIDADES</p>
              <h2>Lista de tareas</h2>
            </div>

            <span class="task-count">{{ todos.length }} tareas</span>
          </div>

          <div class="task-filters" aria-label="Filtrar tareas">
            <button
              type="button"
              :class="{ 'filter-active': activeFilter === 'all' }"
              :aria-pressed="activeFilter === 'all'"
              @click="activeFilter = 'all'"
            >
              Todas <span>{{ todos.length }}</span>
            </button>

            <button
              type="button"
              :class="{ 'filter-active': activeFilter === 'pending' }"
              :aria-pressed="activeFilter === 'pending'"
              @click="activeFilter = 'pending'"
            >
              Pendientes <span>{{ pendingCount }}</span>
            </button>

            <button
              type="button"
              :class="{ 'filter-active': activeFilter === 'completed' }"
              :aria-pressed="activeFilter === 'completed'"
              @click="activeFilter = 'completed'"
            >
              Completadas <span>{{ completedCount }}</span>
            </button>
          </div>

          <div v-if="todos.length === 0" class="empty-state">
            <div class="empty-symbol">＋</div>
            <h3>Aún no tienes tareas</h3>
            <p>Agrega tu primera actividad para comenzar a organizarte.</p>
          </div>

          <div
            v-else-if="filteredTodos.length === 0"
            class="empty-state filtered-empty"
          >
            <div class="empty-symbol">—</div>
            <h3>No hay tareas en esta sección</h3>
            <p>Prueba seleccionando otro filtro.</p>
          </div>

          <div v-else class="list" id="todo-list">
            <article
              v-for="todo in filteredTodos"
              :key="todo.id"
              class="todo-item"
              :class="{ done: todo.done, editing: editingId === todo.id }"
            >
              <label class="task-checkbox">
                <input
                  type="checkbox"
                  v-model="todo.done"
                  :aria-label="todo.done ? 'Marcar como pendiente' : 'Marcar como completada'"
                  :disabled="editingId === todo.id"
                />
                <span class="checkbox-visual"></span>
              </label>

              <div class="todo-content">
                <input
                  v-if="editingId === todo.id"
                  v-model="editContent"
                  type="text"
                  maxlength="150"
                  aria-label="Editar descripción de la tarea"
                  class="edit-input"
                  @keyup.enter="saveEdit(todo)"
                  @keyup.esc="cancelEdit"
                  autofocus
                />

                <span v-else class="todo-title">
                  {{ todo.content }}
                </span>

                <span
                  class="task-category"
                  :class="todo.category === 'business' ? 'business-tag' : 'personal-tag'"
                >
                  {{ todo.category === 'business' ? 'Trabajo' : 'Personal' }}
                </span>
              </div>

              <div class="task-actions">
                <template v-if="editingId === todo.id">
                  <button
                    class="action-button save-button"
                    type="button"
                    @click="saveEdit(todo)"
                    aria-label="Guardar cambios"
                    title="Guardar"
                  >
                    ✓
                  </button>

                  <button
                    class="action-button cancel-button"
                    type="button"
                    @click="cancelEdit"
                    aria-label="Cancelar edición"
                    title="Cancelar"
                  >
                    ×
                  </button>
                </template>

                <template v-else>
                  <button
                    class="action-button edit-button"
                    type="button"
                    @click="startEditing(todo)"
                    :disabled="todo.done"
                    :aria-label="'Editar tarea: ' + todo.content"
                    title="Editar tarea"
                  >
                    ✎
                  </button>

                  <button
                    class="action-button delete-button"
                    type="button"
                    @click="removeTodo(todo)"
                    :aria-label="'Eliminar tarea: ' + todo.content"
                    title="Eliminar tarea"
                  >
                    ×
                  </button>
                </template>
              </div>
            </article>
          </div>
        </section>
      </div>

      <AssistantChat :tasks="todos" />
    </div>

    <footer class="app-footer">
      <p>TaskFlow · Productividad con inteligencia artificial local</p>
      <span>Desarrollado con Vue 3 y Ollama</span>
    </footer>
  </main>
</template>
