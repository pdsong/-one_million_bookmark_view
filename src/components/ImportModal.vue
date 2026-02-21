<script setup lang="ts">
import { ref } from 'vue'
import { X, Upload, FileText, CheckCircle2, AlertCircle } from 'lucide-vue-next'

const emit = defineEmits(['close', 'success'])

const activeTab = ref<'file' | 'text'>('file')
const file = ref<File | null>(null)
const importText = ref('')
const loading = ref(false)
const status = ref<'idle' | 'success' | 'error'>('idle')
const errorMessage = ref('')

const handleFileChange = (event: Event) => {
  const target = event.target as HTMLInputElement
  if (target.files && target.files.length > 0) {
    file.value = target.files[0]
  }
}

const submitImport = async () => {
  loading.value = true
  status.value = 'idle'

  try {
    if (activeTab.value === 'file') {
      if (!file.value) throw new Error('Please select a file')

      const formData = new FormData()
      formData.append('file', file.value)

      const response = await fetch('http://localhost:8080/api/bookmarks/import-file', {
        method: 'POST',
        body: formData
      })

      if (!response.ok) throw new Error('Failed to import file')
    } else {
      if (!importText.value.trim()) throw new Error('Please enter some text')

      const response = await fetch('http://localhost:8080/api/bookmarks/import-text', {
        method: 'POST',
        headers: { 'Content-Type': 'text/plain' },
        body: importText.value
      })

      if (!response.ok) throw new Error('Failed to import text')
    }

    status.value = 'success'
    setTimeout(() => {
      emit('success')
      emit('close')
    }, 1500)
  } catch (err) {
    status.value = 'error'
    errorMessage.value = err instanceof Error ? err.message : 'Import failed'
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="modal-overlay" @click.self="emit('close')">
    <div class="modal-content glass-effect">
      <div class="modal-header">
        <h2>Import Bookmarks</h2>
        <button class="close-btn clickable" @click="emit('close')">
          <X :size="20" />
        </button>
      </div>

      <div class="tabs">
        <button
          class="tab-btn clickable"
          :class="{ active: activeTab === 'file' }"
          @click="activeTab = 'file'"
        >
          <Upload :size="16" />
          File Upload
        </button>
        <button
          class="tab-btn clickable"
          :class="{ active: activeTab === 'text' }"
          @click="activeTab = 'text'"
        >
          <FileText :size="16" />
          Paste Text
        </button>
      </div>

      <div class="modal-body">
        <div v-if="activeTab === 'file'" class="upload-zone">
          <input type="file" id="fileInput" @change="handleFileChange" accept=".html" hidden />
          <label for="fileInput" class="drop-zone clickable">
            <Upload :size="32" class="accent-text" />
            <span v-if="file">{{ file.name }}</span>
            <span v-else>Click to choose an HTML bookmark file</span>
          </label>
        </div>

        <div v-else class="text-zone">
          <textarea
            v-model="importText"
            placeholder="Format: Title | URL | Description (One per line)"
            rows="6"
          ></textarea>
        </div>

        <div v-if="status === 'success'" class="status success">
          <CheckCircle2 :size="20" />
          <span>Import successful!</span>
        </div>

        <div v-if="status === 'error'" class="status error">
          <AlertCircle :size="20" />
          <span>{{ errorMessage }}</span>
        </div>
      </div>

      <div class="modal-footer">
        <button class="cancel-btn clickable" @click="emit('close')">Cancel</button>
        <button
          class="submit-btn clickable"
          :disabled="loading || (activeTab === 'file' && !file) || (activeTab === 'text' && !importText)"
          @click="submitImport"
        >
          <span v-if="loading" class="mini-loader"></span>
          <span v-else>Start Import</span>
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.4);
  backdrop-filter: blur(4px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-content {
  width: 90%;
  max-width: 500px;
  border-radius: 1.5rem;
  overflow: hidden;
  border: 1px solid var(--glass-border);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;
  border-bottom: 1px solid var(--glass-border);
}

.modal-header h2 {
  font-size: 1.25rem;
  font-weight: 700;
}

.close-btn {
  background: transparent;
  border: none;
  color: var(--text-muted);
}

.tabs {
  display: flex;
  padding: 0.5rem 1rem;
  gap: 0.5rem;
  background: rgba(0, 0, 0, 0.1);
}

.tab-btn {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.75rem;
  border: none;
  background: transparent;
  color: var(--text-secondary);
  font-weight: 600;
  border-radius: 0.75rem;
  font-size: 0.9rem;
}

.tab-btn.active {
  background: var(--bg-card);
  color: var(--text-primary);
  box-shadow: var(--shadow-premium);
}

.modal-body {
  padding: 1.5rem;
}

.drop-zone {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  padding: 3rem 1.5rem;
  border: 2px dashed var(--border-color);
  border-radius: 1rem;
  color: var(--text-secondary);
  text-align: center;
}

.drop-zone:hover {
  border-color: var(--accent-primary);
  background: rgba(99, 102, 241, 0.05);
}

textarea {
  width: 100%;
  background: rgba(0, 0, 0, 0.1);
  border: 1px solid var(--border-color);
  border-radius: 1rem;
  padding: 1rem;
  color: var(--text-primary);
  font-family: inherit;
  resize: none;
  outline: none;
}

textarea:focus {
  border-color: var(--accent-primary);
}

.status {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: 1rem;
  padding: 0.75rem;
  border-radius: 0.75rem;
  font-size: 0.9rem;
  font-weight: 500;
}

.status.success {
  background: rgba(34, 197, 94, 0.1);
  color: #22c55e;
}

.status.error {
  background: rgba(239, 68, 68, 0.1);
  color: #ef4444;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  padding: 1.5rem;
  border-top: 1px solid var(--glass-border);
}

.cancel-btn {
  background: transparent;
  border: 1px solid var(--border-color);
  color: var(--text-primary);
  padding: 0.6rem 1.5rem;
  border-radius: 0.75rem;
  font-weight: 600;
}

.submit-btn {
  background: var(--accent-primary);
  color: white;
  border: none;
  padding: 0.6rem 2rem;
  border-radius: 0.75rem;
  font-weight: 600;
  min-width: 140px;
}

.submit-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.mini-loader {
  width: 18px;
  height: 18px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-top-color: white;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
  display: inline-block;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
</style>
