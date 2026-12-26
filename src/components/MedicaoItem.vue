<script setup>
// Recebe dados do componente pai (props)
defineProps({
  local: String,
  dose: Number,
  nivel: String,
});

// Envia um evento para o componente pai (emit)
const emit = defineEmits(['remover']);
</script>

<template>
  <li>
    <strong>{{ local }}</strong>: {{ dose }} µSv/h ({{ nivel }})
    <button type="button" @click="emit('remover')">Remover</button>
  </li>
</template>
