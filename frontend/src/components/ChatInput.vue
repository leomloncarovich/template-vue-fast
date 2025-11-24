<template>
  <div class="mt-3 flex items-center gap-2">
    <input
      v-model="localMessage"
      @keyup.enter="emitSend"
      type="text"
      placeholder="Digite sua mensagem..."
      class="flex-1 bg-gray-800 text-gray-100 px-4 py-3 rounded-xl outline-none"
    />

    <button
      @click="emitSend"
      :disabled="loading"
      class="bg-blue-600 hover:bg-blue-500 px-5 py-3 rounded-xl text-white transition disabled:opacity-50"
    >
      <LoadingSpinner v-if="loading" />
      <span v-else>Enviar</span>
    </button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import LoadingSpinner from './LoadingSpinner.vue'

const props = defineProps({
  loading: Boolean
})

const emits = defineEmits(['send'])

const localMessage = ref('')

const emitSend = () => {
  if (!localMessage.value) return
  emits('send', localMessage.value)
  localMessage.value = ''
}
</script>
