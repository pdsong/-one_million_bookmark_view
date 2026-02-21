<script setup lang="ts">
import FilterBar from './components/FilterBar.vue'

interface Filters {
  search: string
  category: string
}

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

      <!-- Placeholder for Bookmark Grid -->
      <div class="grid-placeholder glass-effect">
        <p>Your bookmarks will appear here...</p>
      </div>
    </main>
  </div>
</template>

<style scoped>
.app-container {
  padding-top: 6rem; /* Space for fixed navbar */
}

.navbar-wrapper {
  position: fixed;
  top: 1rem;
  left: 0;
  right: 0;
  z-index: 100;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
}

.logo {
  font-weight: 700;
  font-size: 1.25rem;
  white-space: nowrap;
}

.content {
  margin-top: 2rem;
}

.content-header {
  margin-bottom: 2rem;
}

h1 {
  font-size: 2.25rem;
  font-weight: 800;
  margin-bottom: 0.5rem;
}

.subtitle {
  font-size: 1.1rem;
}

.grid-placeholder {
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
    align-items: flex-start;
    gap: 1rem;
  }
}
</style>
