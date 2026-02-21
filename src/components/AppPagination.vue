<script setup lang="ts">
import { ChevronLeft, ChevronRight } from 'lucide-vue-next'

const props = defineProps<{
  currentPage: number
  totalPages: number
}>()

const emit = defineEmits(['change'])

const handlePageClick = (page: number) => {
  if (page >= 1 && page <= props.totalPages) {
    emit('change', page)
  }
}

// Simple pagination logic for displaying page numbers
const visiblePages = (current: number, total: number) => {
  const pages = []
  for (let i = Math.max(1, current - 2); i <= Math.min(total, current + 2); i++) {
    pages.push(i)
  }
  return pages
}
</script>

<template>
  <div v-if="totalPages > 1" class="pagination glass-effect">
    <button
      class="nav-btn clickable"
      :disabled="currentPage === 1"
      @click="handlePageClick(currentPage - 1)"
    >
      <ChevronLeft :size="20" />
    </button>

    <div class="page-numbers">
      <button
        v-for="page in visiblePages(currentPage, totalPages)"
        :key="page"
        class="page-btn clickable"
        :class="{ active: page === currentPage }"
        @click="handlePageClick(page)"
      >
        {{ page }}
      </button>
    </div>

    <button
      class="nav-btn clickable"
      :disabled="currentPage === totalPages"
      @click="handlePageClick(currentPage + 1)"
    >
      <ChevronRight :size="20" />
    </button>
  </div>
</template>

<style scoped>
.pagination {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1.5rem;
  padding: 0.75rem 1.5rem;
  border-radius: 1rem;
  margin-top: 3rem;
  width: fit-content;
  margin-left: auto;
  margin-right: auto;
}

.page-numbers {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.page-btn, .nav-btn {
  background: transparent;
  border: none;
  color: var(--text-secondary);
  width: 2.5rem;
  height: 2.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 0.75rem;
  font-weight: 600;
  transition: var(--transition-standard);
}

.page-btn:hover:not(.active), .nav-btn:hover:not(:disabled) {
  background: var(--border-color);
  color: var(--text-primary);
}

.page-btn.active {
  background: var(--accent-primary);
  color: white;
}

.nav-btn:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

@media (max-width: 640px) {
  .pagination {
    gap: 0.75rem;
    padding: 0.5rem 1rem;
  }
}
</style>
