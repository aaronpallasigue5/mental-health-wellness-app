<script setup lang="ts">
import { ref, computed } from 'vue'
import { getAiMessage } from '../services/aiService'
import { fallbackMessages } from '../services/fallbackMessages'

const mood = ref("")
const aiMessage = ref("")
const loading = ref(false)
const isOffline = ref(false)
const lastPrompt = ref("")
const reaction = ref("")
const history = ref<{ mood: string; message: string }[]>([])

const moodOptions = [
  { emoji: '😰', label: 'Stress' },
  { emoji: '😢', label: 'Sad' },
  { emoji: '😴', label: 'Tired' },
  { emoji: '😟', label: 'Anxious' }
]

const charLimit = 200
const isValid = computed(() => mood.value.trim().length > 0 && mood.value.length <= charLimit)

const askAI = async () => {
  if (!isValid.value) return
  loading.value = true
  aiMessage.value = ""
  reaction.value = ""
  lastPrompt.value = mood.value

  const prompt = "Give a supportive message for someone who feels: " + mood.value

  if (isOffline.value) {
    const fallback = fallbackMessages[Math.floor(Math.random() * fallbackMessages.length)]
    aiMessage.value = fallback
    history.value.unshift({ mood: mood.value, message: fallback })
    loading.value = false
    return
  }

  try {
    const response = await getAiMessage(prompt)
    aiMessage.value = response
    history.value.unshift({ mood: mood.value, message: response })
  } catch (e) {
    aiMessage.value = "Sorry, I couldn't respond right now."
  } finally {
    loading.value = false
  }
}

const retry = async () => {
  if (!lastPrompt.value) return
  mood.value = lastPrompt.value
  await askAI()
}

const react = (emoji: string) => {
  reaction.value = emoji
}

const toggleMode = () => {
  isOffline.value = !isOffline.value
}
</script>

<template>
  <div class="p-6 max-w-xl mx-auto">
    <h1 class="text-2xl font-bold mb-4">AI Mood Support</h1>

    <!-- Mood Buttons -->
    <div class="flex gap-2 flex-wrap mb-4">
      <button
        v-for="m in moodOptions"
        :key="m.label"
        @click="() => { mood = m.label; askAI() }"
        class="bg-gray-100 hover:bg-gray-200 px-3 py-1 rounded-full text-sm"
      >
        {{ m.emoji }} {{ m.label }}
      </button>
    </div>

    <!-- Textarea with character count -->
    <textarea
      v-model="mood"
      class="border p-2 w-full rounded"
      rows="3"
      :maxlength="charLimit"
      placeholder="Describe how you feel..."
    ></textarea>
    <div class="text-right text-sm text-gray-500 mt-1">
      {{ mood.length }} / {{ charLimit }}
    </div>

    <!-- Buttons -->
    <div class="flex gap-2 mt-4 flex-wrap">
      <button
        @click="askAI"
        :disabled="!isValid || loading"
        class="bg-blue-600 text-white px-4 py-2 rounded disabled:opacity-50"
      >
        Get Support Message
      </button>
      <button
        @click="retry"
        :disabled="!lastPrompt || loading"
        class="bg-yellow-500 text-white px-4 py-2 rounded disabled:opacity-50"
      >
        Retry
      </button>
      <button
        @click="toggleMode"
        class="bg-gray-300 text-gray-800 px-4 py-2 rounded"
      >
        {{ isOffline ? 'Offline Mode' : 'Online AI' }}
      </button>
    </div>

    <!-- AI Message -->
    <div class="mt-6 p-4 bg-green-50 rounded shadow min-h-[80px]">
      <p v-if="loading">AI is thinking...</p>
      <p v-else>{{ aiMessage }}</p>
    </div>

    <!-- Emoji Reactions -->
    <div v-if="aiMessage && !loading" class="mt-2 flex gap-2 items-center">
      <span class="text-sm text-gray-500">React:</span>
      <button @click="react('👍')">👍</button>
      <button @click="react('❤️')">❤️</button>
      <button @click="react('😊')">😊</button>
      <button @click="react('😢')">😢</button>
      <span v-if="reaction" class="ml-2 text-lg">{{ reaction }}</span>
    </div>

    <!-- Message History -->
    <div v-if="history.length" class="mt-6">
      <h2 class="text-lg font-semibold mb-2 text-gray-700">🕘 Message History</h2>
      <ul class="space-y-2">
        <li
          v-for="(item, index) in history"
          :key="index"
          class="bg-white border border-gray-200 rounded p-3 shadow-sm"
        >
          <p class="text-sm text-gray-600"><strong>Mood:</strong> {{ item.mood }}</p>
          <p class="text-sm text-gray-800"><strong>Message:</strong> {{ item.message }}</p>
        </li>
      </ul>
    </div>

    <p class="text-xs text-gray-500 mt-4">
      ⚠️ This is not medical advice. For serious concerns, please consult a professional.
    </p>
  </div>
</template>

<style scoped>
textarea {
  resize: none;
}
button {
  transition: all 0.2s ease;
}
button:hover {
  transform: translateY(-1px);
}
</style>