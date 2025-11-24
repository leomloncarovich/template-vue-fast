<template>
  <div class="w-full max-w-2xl mx-auto h-[85vh] flex flex-col bg-[#0f1825] border border-gray-700 rounded-xl shadow-xl p-4">
    <AppHeader />

    <div
      id="messages"
      class="flex-1 overflow-y-auto space-y-4 py-4 pr-2"
    >
      <slot name="messages"></slot>
    </div>

    <slot name="input"></slot>
  </div>
</template>

<script setup>
import AppHeader from './AppHeader.vue'
</script>