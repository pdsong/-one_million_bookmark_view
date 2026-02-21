<script setup lang="ts">
import { ref } from 'vue'
import { Search, Filter, Plus } from 'lucide-vue-next'

const emit = defineEmits(['filter', 'import'])
const searchQuery = ref('')
const selectedCategory = ref('')

const handleSearch = () => {
  emit('filter', { search: searchQuery.value, category: selectedCategory.value })
}

const openImport = () => {
  emit('import')
}
</script>

<template>
  <div class="filter-bar glass-effect">
    <div class="search-container">
      <Search class="icon-muted" :size="18" />
      <input
        v-model="searchQuery"
        type="text"
        placeholder="Search bookmarks..."
        @input="handleSearch"
      />
    </div>

    <div class="actions">
      <div class="select-wrapper">
        <Filter class="icon-muted" :size="16" />
        <select v-model="selectedCategory" @change="handleSearch">
          <option value="">All Categories</option>
          <option value="Tech">Tech</option>
          <option value="Social">Social</option>
          <option value="News">News</option>
          <option value="Imported">Imported</option>
        </select>
      </div>

      <button class="import-btn clickable" @click="openImport">
        <Plus :size="18" />
        <span>Import</span>
      </button>
    </div>
  </div>
</template>

<style scoped>
.filter-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.75rem 1.5rem;
  border-radius: 1rem;
  gap: 1.5rem;
}

.search-container {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  flex: 1;
  max-width: 500px;
  background: rgba(255, 255, 255, 0.03);
  padding: 0.5rem 1rem;
  border-radius: 0.75rem;
  border: 1px solid var(--border-color);
}

.search-container input {
  background: transparent;
  border: none;
  color: var(--text-primary);
  width: 100%;
  outline: none;
  font-size: 0.95rem;
}

.icon-muted {
  color: var(--text-muted);
}

.actions {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.select-wrapper {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 0.75rem;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 0.75rem;
  border: 1px solid var(--border-color);
}

select {
  background: transparent;
  border: none;
  color: var(--text-primary);
  outline: none;
  font-size: 0.9rem;
  cursor: pointer;
}

.import-btn {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background: var(--accent-primary);
  color: white;
  border: none;
  padding: 0.6rem 1.25rem;
  border-radius: 0.75rem;
  font-weight: 500;
  font-size: 0.9rem;
}

.import-btn:hover {
  background: var(--accent-hover);
}

@media (max-width: 640px) {
  .filter-bar {
    flex-direction: column;
    align-items: stretch;
    gap: 1rem;
  }
  .search-container {
    max-width: none;
  }
  .actions {
    justify-content: space-between;
  }
}
</style>
