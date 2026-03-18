<template>
  <div>
    <input v-model="searchQuery" placeholder="Поиск..." />

    <button @click="$emit('update:filter', 'all')">Все</button>
    <button @click="$emit('update:filter', 'unread')">Непрочитанные</button>
    <button @click="$emit('update:filter', 'read')">Прочитанные</button>
  </div>
</template>

<script setup>
defineProps(['filter', 'books'])
defineEmits(['update:filter'])

const searchQuery = defineModel('searchQuery')
</script>