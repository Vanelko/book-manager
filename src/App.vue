<template>
  <div>
    <h1>Менеджер книг</h1>

    <AddBookForm @add-book="addBook" />

    <BookFilters
      v-model:searchQuery="searchQuery"
      v-model:filter="filter"
      :books="books"
    />

    <div v-for="book in filteredBooks" :key="book.id">
      <BookCard
        :book="book"
        @toggle="toggleBook(book.id)"
        @delete="deleteBook(book.id)"
        @rate="rateBook(book.id, $event)"
      />
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import AddBookForm from './components/AddBookForm.vue'
import BookFilters from './components/BookFilters.vue'
import BookCard from './components/BookCard.vue'

const books = ref(JSON.parse(localStorage.getItem('books') || '[]'))

const filter = ref('all')
const searchQuery = ref('')

watch(books, (val) => {
  localStorage.setItem('books', JSON.stringify(val))
}, { deep: true })

const addBook = (book) => {
  books.value.push({
    id: Date.now(),
    ...book,
    completed: false,
    rating: 0
  })
}

const toggleBook = (id) => {
  const b = books.value.find(x => x.id === id)
  b.completed = !b.completed
}

const deleteBook = (id) => {
  books.value = books.value.filter(x => x.id !== id)
}

const rateBook = (id, rating) => {
  const b = books.value.find(x => x.id === id)
  if (b.completed) b.rating = rating
}

const filteredBooks = computed(() => {
  return books.value
    .filter(b => {
      if (filter.value === 'read') return b.completed
      if (filter.value === 'unread') return !b.completed
      return true
    })
    .filter(b => {
      return b.title.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
             b.author.toLowerCase().includes(searchQuery.value.toLowerCase())
    })
})
</script>