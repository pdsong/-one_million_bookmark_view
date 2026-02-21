<script setup lang="ts">
import { ref } from 'vue'
import FilterBar from './components/FilterBar.vue'
import BookmarkCard from './components/BookmarkCard.vue'

interface Filters {
  search: string
  category: string
}

// Mock data for initial layout testing
const bookmarks = ref([
  {
    id: '1',
    title: 'Vue.js - The Progressive JavaScript Framework',
    url: 'https://vuejs.org',
    description: 'An approachable, performant and versatile framework for building web user interfaces.',
    category: 'Tech',
    updatedAt: new Date().toISOString()
  },
  {
    id: '2',
    title: 'Lucide Icons - Beautifully simple open source icons',
    url: 'https://lucide.dev',
    description: 'Clean and consistent icons for your projects. A community-run fork of Feather Icons.',
    category: 'Design',
    updatedAt: new Date().toISOString()
  },
  {
    id: '3',
    title: 'Spring Boot 3.0 - Build Anything with Spring',
    url: 'https://spring.io/projects/spring-boot',
    description: 'Spring Boot makes it easy to create stand-alone, production-grade Spring based Applications.',
    category: 'Backend',
    updatedAt: new Date().toISOString()
  }
])

const handleFilter = (filters: Filters) => {
  console.log('Filters applied:', filters)
}

const handleImport = () => {
  console.log('Open Import Modal')
}
</script>

<template>
  <div class="app-container">
    <!-- Floating Navbar -->
    <header class="navbar-wrapper">
      <nav class="container">
        <div class="logo">
          <span class="accent-text">One Million</span> Bookmarks
        </div>
        <FilterBar @filter="handleFilter" @import="handleImport" />
      </nav>
    </header>

    <!-- Main Content Area -->
    <main class="container content">
      <div class="content-header">
        <h1>All Bookmarks</h1>
        <p class="subtitle text-secondary">Discover and manage your curated links.</p>
      </div>

      <!-- Bookmark Grid -->
      <div v-if="bookmarks.length > 0" class="bookmark-grid">
        <BookmarkCard
          v-for="bookmark in bookmarks"
          :key="bookmark.id"
          :bookmark="bookmark"
        />
      </div>

      <div v-else class="empty-state glass-effect">
        <p>Your bookmarks will appear here...</p>
      </div>
    </main>
  </div>
</template>

<style scoped>
.app-container {
  padding-top: 8rem; /* Space for fixed navbar */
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

.subtitle {
  font-size: 1.125rem;
}

.bookmark-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 1.5rem;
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
