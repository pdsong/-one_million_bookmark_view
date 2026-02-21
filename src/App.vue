<script setup lang="ts">
import { ref, onMounted } from 'vue'
import FilterBar from './components/FilterBar.vue'
import BookmarkCard from './components/BookmarkCard.vue'
import AppPagination from './components/AppPagination.vue'
import ImportModal from './components/ImportModal.vue'

interface Bookmark {
  id: string
  title: string
  url: string
  description?: string
  category?: string
  tags?: string[]
  updatedAt: string
}

interface Filters {
  search: string
  category: string
}

const bookmarks = ref<Bookmark[]>([])
const loading = ref(true)
const error = ref<string | null>(null)
const showImportModal = ref(false)

// Pagination State
const currentPage = ref(1)
const totalPages = ref(1)
const pageSize = ref(12)

// Filter State
const currentFilters = ref<Filters>({
  search: '',
  category: ''
})

const fetchBookmarks = async () => {
  loading.value = true
  error.value = null

  const params = new URLSearchParams({
    page: String(currentPage.value),
    size: String(pageSize.value),
    search: currentFilters.value.search,
    category: currentFilters.value.category
  })

  try {
    const response = await fetch(`http://localhost:8080/api/bookmarks?${params}`)
    if (!response.ok) throw new Error('Failed to fetch bookmarks')

    const data = await response.json()
    bookmarks.value = data.content
    totalPages.value = data.totalPages
    currentPage.value = data.page
  } catch (err) {
    error.value = err instanceof Error ? err.message : 'An unknown error occurred'
    console.error(err)
  } finally {
    loading.value = false
  }
}

const handleFilter = (filters: Filters) => {
  currentFilters.value = filters
  currentPage.value = 1
  fetchBookmarks()
}

const handlePageChange = (page: number) => {
  currentPage.value = page
  fetchBookmarks()
}

const handleImportSuccess = () => {
  fetchBookmarks()
}

onMounted(() => {
  fetchBookmarks()
})
</script>

<template>
  <div class="app-container">
    <!-- Floating Navbar -->
    <header class="navbar-wrapper">
      <nav class="container">
        <div class="logo">
          <span class="accent-text">One Million</span> Bookmarks
        </div>
        <FilterBar @filter="handleFilter" @import="showImportModal = true" />
      </nav>
    </header>

    <!-- Main Content Area -->
    <main class="container content">
      <div class="content-header">
        <h1>All Bookmarks</h1>
        <p class="subtitle text-secondary">Discover and manage your curated links.</p>
      </div>

      <!-- Loading State -->
      <div v-if="loading" class="state-container">
        <div class="loader"></div>
        <p>Loading bookmarks...</p>
      </div>

      <!-- Error State -->
      <div v-else-if="error" class="state-container error">
        <p>{{ error }}</p>
        <button class="retry-btn clickable" @click="fetchBookmarks">Retry</button>
      </div>

      <!-- Bookmark Grid -->
      <template v-else>
        <div v-if="bookmarks.length > 0" class="grid-layout">
          <div class="bookmark-grid">
            <BookmarkCard
              v-for="bookmark in bookmarks"
              :key="bookmark.id"
              :bookmark="bookmark"
            />
          </div>

          <AppPagination
            :current-page="currentPage"
            :total-pages="totalPages"
            @change="handlePageChange"
          />
        </div>

        <div v-else class="empty-state glass-effect">
          <p>No bookmarks found matching your criteria.</p>
        </div>
      </template>
    </main>

    <!-- Modals -->
    <ImportModal
      v-if="showImportModal"
      @close="showImportModal = false"
      @success="handleImportSuccess"
    />
  </div>
</template>

<style scoped>
.app-container {
  padding-top: 8rem;
  padding-bottom: 4rem;
}

.navbar-wrapper {
  position: fixed;
  top: 1.5rem;
  left: 0;
  right: 0;
  z-index: 100;
}

.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 2rem;
}

nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
}

.logo {
  font-weight: 800;
  font-size: 1.5rem;
  white-space: nowrap;
  letter-spacing: -0.025em;
}

.content {
  margin-top: 2rem;
}

.content-header {
  margin-bottom: 3rem;
}

h1 {
  font-size: 2.5rem;
  font-weight: 800;
  margin-bottom: 0.5rem;
  letter-spacing: -0.025em;
}

.bookmark-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 1.5rem;
}

.state-container {
  min-height: 400px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1.5rem;
  color: var(--text-muted);
}

.loader {
  width: 40px;
  height: 40px;
  border: 3px solid var(--border-color);
  border-top-color: var(--accent-primary);
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.error {
  color: #ef4444;
}

.retry-btn {
  background: var(--accent-primary);
  color: white;
  border: none;
  padding: 0.5rem 1.5rem;
  border-radius: 0.5rem;
  font-weight: 600;
}

.empty-state {
  min-height: 400px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 1.5rem;
  color: var(--text-muted);
  font-style: italic;
}

@media (max-width: 1024px) {
  nav {
    flex-direction: column;
    align-items: center;
    gap: 1.5rem;
  }
  .app-container {
    padding-top: 12rem;
  }
}

@media (max-width: 640px) {
  .container {
    padding: 0 1rem;
  }
  h1 {
    font-size: 2rem;
  }
  .bookmark-grid {
    grid-template-columns: 1fr;
  }
}
</style>
