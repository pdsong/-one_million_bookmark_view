<script setup lang="ts">
import { ExternalLink, Tag, Clock, MoreVertical } from 'lucide-vue-next'

interface Bookmark {
  id: string
  title: string
  url: string
  description?: string
  category?: string
  tags?: string[]
  updatedAt: string
}

defineProps<{
  bookmark: Bookmark
}>()

const formatDate = (dateStr: string) => {
  const date = new Date(dateStr)
  return new Intl.DateTimeFormat('en-US', { month: 'short', day: 'numeric' }).format(date)
}
</script>

<template>
  <div class="bookmark-card glass-effect clickable">
    <div class="card-header">
      <div v-if="bookmark.category" class="category-tag">
        <Tag :size="12" />
        {{ bookmark.category }}
      </div>
      <button class="menu-btn">
        <MoreVertical :size="16" />
      </button>
    </div>

    <div class="card-body">
      <h3 class="title">{{ bookmark.title }}</h3>
      <p class="description text-secondary">{{ bookmark.description || 'No description provided.' }}</p>
    </div>

    <div class="card-footer">
      <div class="meta text-muted">
        <Clock :size="14" />
        <span>{{ formatDate(bookmark.updatedAt) }}</span>
      </div>

      <a :href="bookmark.url" target="_blank" class="visit-link" @click.stop>
        <span>Visit</span>
        <ExternalLink :size="14" />
      </a>
    </div>
  </div>
</template>

<style scoped>
.bookmark-card {
  display: flex;
  flex-direction: column;
  padding: 1.25rem;
  border-radius: 1.25rem;
  height: 100%;
  border: 1px solid var(--glass-border);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.category-tag {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  background: rgba(99, 102, 241, 0.1);
  color: var(--accent-primary);
  padding: 0.25rem 0.6rem;
  border-radius: 2rem;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.menu-btn {
  background: transparent;
  border: none;
  color: var(--text-muted);
  cursor: pointer;
  padding: 0.25rem;
  border-radius: 0.5rem;
  transition: var(--transition-standard);
}

.menu-btn:hover {
  background: var(--border-color);
  color: var(--text-primary);
}

.card-body {
  flex: 1;
}

.title {
  font-size: 1.15rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  color: var(--text-primary);
}

.description {
  font-size: 0.9rem;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
  margin-bottom: 1rem;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 1rem;
  border-top: 1px solid var(--glass-border);
}

.meta {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.8rem;
}

.visit-link {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  color: var(--accent-primary);
  text-decoration: none;
  font-weight: 600;
  font-size: 0.9rem;
  transition: var(--transition-standard);
}

.visit-link:hover {
  color: var(--accent-hover);
  text-decoration: underline;
}
</style>
