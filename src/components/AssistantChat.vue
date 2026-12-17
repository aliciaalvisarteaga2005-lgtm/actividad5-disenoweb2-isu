
<script setup>
import { ref, computed, watch } from 'vue'

const props = defineProps({
  tasks: {
    type: Array,
    default: () => [],
  },
})

const STORAGE_KEY = 'historial-asistente-ollama'

const welcomeMessage = {
  role: 'assistant',
  content: '¡Hola! Soy tu asistente de tareas. Puedo ayudarte a organizar tus actividades, establecer prioridades y decidir qué hacer primero. ¿En qué puedo ayudarte?',
}

const createId = () => `${Date.now()}-${Math.random().toString(16).slice(2)}`

const createConversation = () => ({
  id: createId(),
  title: 'Nueva conversación',
  updatedAt: new Date().toISOString(),
  messages: [{ ...welcomeMessage }],
})

const loadConversations = () => {
  try {
    const saved = localStorage.getItem(STORAGE_KEY)
    const parsed = saved ? JSON.parse(saved) : []

    if (Array.isArray(parsed) && parsed.length > 0) {
      return parsed
    }
  } catch (error) {
    console.error('No se pudo cargar el historial:', error)
  }

  return [createConversation()]
}

const conversations = ref(loadConversations())
const activeId = ref(conversations.value[0].id)
const historyOpen = ref(false)

const question = ref('')
const loading = ref(false)
const errorMessage = ref('')

const activeConversation = computed(() =>
  conversations.value.find((conversation) => conversation.id === activeId.value)
)

const messages = computed({
  get: () => activeConversation.value?.messages || [],
  set: (value) => {
    if (activeConversation.value) {
      activeConversation.value.messages = value
    }
  },
})

const saveHistory = () => {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(conversations.value))
  } catch (error) {
    console.error('No se pudo guardar el historial:', error)
    errorMessage.value = 'No se pudo guardar el historial en este navegador.'
  }
}

watch(conversations, saveHistory, { deep: true })

const formatDate = (date) => {
  return new Date(date).toLocaleDateString('es-BO', {
    day: '2-digit',
    month: 'short',
  })
}

const newConversation = () => {
  if (loading.value) return

  const conversation = createConversation()
  conversations.value.unshift(conversation)
  activeId.value = conversation.id
  errorMessage.value = ''
  question.value = ''
}

const openConversation = (id) => {
  if (loading.value) return

  activeId.value = id
  errorMessage.value = ''
  question.value = ''
  historyOpen.value = false
}

const deleteConversation = (id) => {
  if (loading.value) return

  conversations.value = conversations.value.filter(
    (conversation) => conversation.id !== id
  )

  if (activeId.value === id) {
    if (conversations.value.length > 0) {
      activeId.value = conversations.value[0].id
    } else {
      const conversation = createConversation()
      conversations.value = [conversation]
      activeId.value = conversation.id
    }
  }
}

const clearHistory = () => {
  if (loading.value) return

  const conversation = createConversation()
  conversations.value = [conversation]
  activeId.value = conversation.id
  errorMessage.value = ''
  question.value = ''
}

const sendMessage = async () => {
  const text = question.value.trim()

  if (!text || loading.value) return

  messages.value.push({
    role: 'user',
    content: text,
  })

  if (activeConversation.value.title === 'Nueva conversación') {
    activeConversation.value.title =
      text.length > 32 ? `${text.slice(0, 32)}...` : text
  }

  activeConversation.value.updatedAt = new Date().toISOString()

  question.value = ''
  errorMessage.value = ''
  loading.value = true

  const taskSummary = props.tasks.length
    ? props.tasks.map((task, index) => {
        const category = task.category === 'business' ? 'Trabajo' : 'Personal'
        const status = task.done ? 'Completada' : 'Pendiente'
        return `${index + 1}. ${task.content} | Categoría: ${category} | Estado: ${status}`
      }).join('\n')
    : 'Todavía no hay tareas registradas.'

  const systemMessage = `
Eres un asistente inteligente que ayuda a organizar tareas y mejorar la productividad.
Responde siempre en español, con palabras sencillas, de manera amable y clara.
Ayuda a priorizar actividades, dividir tareas grandes y proponer planes realistas.
No inventes tareas ni afirmes que has realizado acciones en la lista.
Estas son las tareas actuales del usuario:
${taskSummary}
`

  try {
    const response = await fetch('/ollama/api/chat', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        model: 'qwen2.5-coder:1.5b',
        messages: [
          { role: 'system', content: systemMessage },
          ...messages.value.slice(-12).map((message) => ({
            role: message.role,
            content: message.content,
          })),
        ],
        stream: false,
        options: {
          num_ctx: 2048,
          num_predict: 160,
        },
      }),
    })

    if (!response.ok) {
      throw new Error(`Ollama respondió con el código ${response.status}.`)
    }

    const data = await response.json()
    const answer = data.message?.content

    if (!answer) {
      throw new Error('El modelo no devolvió una respuesta.')
    }

    messages.value.push({
      role: 'assistant',
      content: answer.trim(),
    })

    activeConversation.value.updatedAt = new Date().toISOString()
  } catch (error) {
    errorMessage.value =
      'No se pudo conectar con Ollama. Comprueba que el servicio esté funcionando e inténtalo nuevamente.'

    console.error('Error al comunicarse con Ollama:', error)
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <section class="assistant-panel">
    <div class="assistant-layout">
      <div class="assistant-main">
        <div class="assistant-heading">
          <div>
            <span class="assistant-label">ASISTENTE LOCAL</span>
            <h2>Asistente inteligente</h2>
            <p>Organiza tus tareas con ayuda de IA.</p>
          </div>

          <div class="assistant-toolbar">
            <button
              class="new-chat-button"
              type="button"
              @click="newConversation"
              :disabled="loading"
            >
              + Nuevo chat
            </button>

            <button
              class="history-toggle"
              type="button"
              @click="historyOpen = !historyOpen"
              :aria-expanded="historyOpen"
              aria-label="Mostrar u ocultar historial"
            >
              <span>{{ historyOpen ? 'Ocultar' : 'Historial' }}</span>
              <span>{{ historyOpen ? '›' : '‹' }}</span>
            </button>
          </div>
        </div>

        <div class="chat-messages" aria-live="polite">
          <div
            v-for="(message, index) in messages"
            :key="index"
            class="chat-message"
            :class="message.role === 'user' ? 'user-message' : 'assistant-message'"
          >
            <span class="message-author">
              {{ message.role === 'user' ? 'Tú' : 'Asistente' }}
            </span>
            <p>{{ message.content }}</p>
          </div>

          <div v-if="loading" class="typing-indicator">
            El asistente está escribiendo...
          </div>
        </div>

        <p v-if="errorMessage" class="chat-error" role="alert">
          {{ errorMessage }}
        </p>

        <form class="chat-form" @submit.prevent="sendMessage">
          <label for="assistant-question">Escribe tu consulta</label>

          <div class="chat-input-row">
            <input
              id="assistant-question"
              v-model="question"
              type="text"
              placeholder="Ej. ¿Qué tarea debería hacer primero?"
              :disabled="loading"
              autocomplete="off"
            />

            <button type="submit" :disabled="loading || !question.trim()">
              {{ loading ? 'Enviando...' : 'Enviar' }}
            </button>
          </div>

          <small>Tu consulta se procesa localmente mediante Ollama.</small>
        </form>
      </div>

      <aside v-if="historyOpen" class="history-sidebar">
        <div class="history-heading">
          <h3>Historial</h3>
          <button
            type="button"
            class="close-history-button"
            @click="historyOpen = false"
            aria-label="Cerrar historial"
          >
            ×
          </button>
        </div>

        <button
          type="button"
          class="history-new-button"
          @click="newConversation"
          :disabled="loading"
        >
          + Nueva conversación
        </button>

        <div v-if="conversations.length" class="history-list">
          <div
            v-for="conversation in conversations"
            :key="conversation.id"
            class="history-item"
            :class="{ 'history-item-active': conversation.id === activeId }"
          >
            <button
              type="button"
              class="history-open-button"
              @click="openConversation(conversation.id)"
            >
              <span class="history-conversation-title">
                {{ conversation.title }}
              </span>
              <small>{{ formatDate(conversation.updatedAt) }}</small>
            </button>

            <button
              type="button"
              class="history-delete-button"
              @click="deleteConversation(conversation.id)"
              :disabled="loading"
              aria-label="Eliminar conversación"
              title="Eliminar conversación"
            >
              ×
            </button>
          </div>
        </div>

        <p v-else class="history-empty">Todavía no hay conversaciones.</p>

        <button
          type="button"
          class="history-clear-button"
          @click="clearHistory"
          :disabled="loading"
        >
          Borrar todo el historial
        </button>
      </aside>
    </div>
  </section>
</template>
