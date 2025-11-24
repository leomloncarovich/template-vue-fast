<script setup>
import { ref } from 'vue'
import axios from 'axios'

import ChatContainer from './components/ChatContainer.vue'
import ChatMessage from './components/ChatMessage.vue'
import ChatInput from './components/ChatInput.vue'

const messages = ref([ { text: "Olá! Sou seu atendente. Como posso ajudar?", from: "bot" } ])
</script>

<template>
  <ChatContainer>
    <template #messages>
      <div class="flex flex-col space-y-3">
        <ChatMessage
        v-for="(m, i) in messages"
        :key="i"
        :text="m.text"
        :from="m.from"
        />
      </div>
    </template>

    <template #input>
      <ChatInput />
    </template>
  </ChatContainer>
</template>
