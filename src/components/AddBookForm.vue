<template>
  <form @submit.prevent="handleSubmit">
    <input v-model="form.title" placeholder="Название" required />
    <input v-model="form.author" placeholder="Автор" required />
    <input v-model="form.genre" placeholder="Жанр" required />

    <button type="submit">Добавить</button>
  </form>
</template>

<script setup>
import { reactive } from 'vue'

const emit = defineEmits(['add-book'])

const form = reactive({
  title: '',
  author: '',
  genre: ''
})

const handleSubmit = () => {
  emit('add-book', { ...form })

  form.title = ''
  form.author = ''
  form.genre = ''
}
</script>