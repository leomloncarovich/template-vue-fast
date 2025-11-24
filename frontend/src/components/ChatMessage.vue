<template>
  <div
    :class="[
      'max-w-[80%] px-4 py-2 rounded-2xl text-sm shadow',
      from === 'user'
        ? 'bg-blue-600 text-white self-end'
        : 'bg-gray-700 text-gray-100 self-start'
    ]"
  >
    {{ text }}
  </div>
</template>

<script setup>
defineProps({
  text: String,
  from: {
    type: String,
    default: 'bot'
  }
})
</script>
