<template>
  <div class="color-collections">
    <div class="collections-header">
      <h3>📚 Коллекции палитр</h3>
      <div class="collections-stats">
        <span class="stats-item">Коллекций: {{ collections.length }}</span>
        <span class="stats-item">Всего палитр: {{ totalPalettes }}</span>
      </div>
    </div>

    <div class="save-form">
      <input
        v-model="newCollectionName"
        placeholder="Название коллекции"
        class="collection-input"
        @keyup.enter="saveCurrentPalette"
        :disabled="!currentPalette || currentPalette.length === 0"
      />
      <button
        @click="saveCurrentPalette"
        class="save-collection-btn"
        :disabled="!currentPalette || currentPalette.length === 0 || !newCollectionName.trim()"
        title="Сохранить текущую палитру в коллекцию"
      >
        💾 Сохранить
      </button>
      <button
        @click="clearAllCollections"
        class="clear-collections-btn"
        title="Очистить все коллекции"
        v-if="collections.length > 0"
      >
        🗑️ Очистить все
      </button>
    </div>

    <div class="search-filter" v-if="collections.length > 0">
      <input v-model="searchQuery" placeholder="Поиск по названию..." class="search-input" />
      <select v-model="sortBy" class="sort-select">
        <option value="dateDesc">Сначала новые</option>
        <option value="dateAsc">Сначала старые</option>
        <option value="nameAsc">По имени (А-Я)</option>
        <option value="nameDesc">По имени (Я-А)</option>
        <option value="colorsDesc">Больше цветов</option>
        <option value="colorsAsc">Меньше цветов</option>
      </select>
    </div>

    <div class="collections-container" v-if="filteredCollections.length > 0">
      <div
        v-for="collection in filteredCollections"
        :key="collection.id"
        class="collection-card"
        :class="{ active: activeCollectionId === collection.id }"
      >
        <div class="collection-content" @click="selectCollection(collection)">
          <div class="collection-header">
            <div class="collection-name">
              {{ collection.name }}
              <span v-if="collection.isFavorite" class="favorite-star">★</span>
            </div>
            <button
              @click.stop="toggleFavorite(collection.id)"
              class="favorite-btn"
              :class="{ favorited: collection.isFavorite }"
              :title="collection.isFavorite ? 'Убрать из избранного' : 'Добавить в избранное'"
            >
              {{ collection.isFavorite ? '★' : '☆' }}
            </button>
          </div>

          <div class="collection-meta">
            <span class="collection-date">{{ formatDate(collection.date) }}</span>
            <span class="collection-count">{{ collection.palette.length }} цветов</span>
            <span class="collection-type" :style="{ color: getTypeColor(collection.type) }">
              {{ getTypeName(collection.type) }}
            </span>
          </div>

          <div class="collection-preview">
            <div
              v-for="(color, colorIndex) in collection.palette.slice(0, 6)"
              :key="colorIndex"
              class="mini-color"
              :style="{
                backgroundColor: color.hex,
                flex: collection.palette.length > 6 && colorIndex === 5 ? '2' : '1',
              }"
              :title="color.hex"
              @click.stop="copyColor(color.hex)"
            >
              <span class="mini-hex" v-if="collection.palette.length <= 3">
                {{ color.hex }}
              </span>
            </div>
            <div
              v-if="collection.palette.length > 6"
              class="mini-more"
              @click.stop="selectCollection(collection)"
            >
              +{{ collection.palette.length - 6 }}
            </div>
          </div>

          <div class="collection-tags" v-if="collection.tags && collection.tags.length > 0">
            <span
              v-for="tag in collection.tags.slice(0, 3)"
              :key="tag"
              class="tag"
              @click.stop="filterByTag(tag)"
            >
              {{ tag }}
            </span>
            <span v-if="collection.tags.length > 3" class="tag more">...</span>
          </div>
        </div>

        <div class="collection-actions">
          <button
            @click.stop="loadCollection(collection)"
            class="collection-action-btn load"
            title="Загрузить палитру"
          >
            ↻ Загрузить
          </button>
          <button
            @click.stop="editCollection(collection.id)"
            class="collection-action-btn edit"
            title="Редактировать"
          >
            ✏️
          </button>
          <button
            @click.stop="exportCollection(collection)"
            class="collection-action-btn export"
            title="Экспортировать"
          >
            📤
          </button>
          <button
            @click.stop="deleteCollection(collection.id)"
            class="collection-action-btn delete"
            title="Удалить"
          >
            🗑️
          </button>
        </div>
      </div>
    </div>

    <div v-else-if="collections.length === 0" class="empty-state">
      <div class="empty-icon">📚</div>
      <h4>Нет сохраненных коллекций</h4>
      <p>Создайте палитру и сохраните её, чтобы она появилась здесь</p>
    </div>

    <div v-else class="empty-state">
      <div class="empty-icon">🔍</div>
      <h4>Коллекции не найдены</h4>
      <p>Попробуйте изменить поисковый запрос</p>
    </div>

    <div v-if="showEditModal" class="modal-overlay" @click="closeModal">
      <div class="modal-content" @click.stop>
        <h4>Редактировать коллекцию</h4>
        <input v-model="editCollectionName" placeholder="Название коллекции" class="modal-input" />
        <div class="modal-tags">
          <input
            v-model="newTag"
            placeholder="Добавить тег"
            class="tag-input"
            @keyup.enter="addTag"
          />
          <button @click="addTag" class="add-tag-btn">+</button>
          <div class="tags-list">
            <span v-for="tag in editCollectionTags" :key="tag" class="tag">
              {{ tag }}
              <button @click="removeTag(tag)" class="remove-tag">×</button>
            </span>
          </div>
        </div>
        <div class="modal-actions">
          <button @click="saveEdit" class="modal-btn save">Сохранить</button>
          <button @click="cancelEdit" class="modal-btn cancel">Отмена</button>
        </div>
      </div>
    </div>

    <div v-if="notification.show" class="notification" :class="notification.type">
      {{ notification.message }}
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted, watch } from 'vue'

export default {
  name: 'ColorCollections',

  props: {
    currentPalette: {
      type: Array,
      default: () => [],
    },
    paletteType: {
      type: String,
      default: 'analogous',
    },
    currentMood: {
      type: String,
      default: null,
    },
  },

  emits: ['collectionLoaded', 'colorCopied', 'tagFiltered'],

  setup(props, { emit }) {
    const collections = ref([])
    const newCollectionName = ref('')
    const searchQuery = ref('')
    const sortBy = ref('dateDesc')
    const activeCollectionId = ref(null)
    const showEditModal = ref(false)
    const editCollectionId = ref(null)
    const editCollectionName = ref('')
    const editCollectionTags = ref([])
    const newTag = ref('')
    const notification = ref({ show: false, message: '', type: 'info' })

    const totalPalettes = computed(() => {
      return collections.value.reduce((total, collection) => total + collection.palette.length, 0)
    })

    const filteredCollections = computed(() => {
      let result = [...collections.value]

      if (searchQuery.value.trim()) {
        const query = searchQuery.value.toLowerCase()
        result = result.filter(
          (collection) =>
            collection.name.toLowerCase().includes(query) ||
            (collection.tags && collection.tags.some((tag) => tag.toLowerCase().includes(query))),
        )
      }

      result.sort((a, b) => {
        switch (sortBy.value) {
          case 'dateDesc':
            return new Date(b.date) - new Date(a.date)
          case 'dateAsc':
            return new Date(a.date) - new Date(b.date)
          case 'nameAsc':
            return a.name.localeCompare(b.name)
          case 'nameDesc':
            return b.name.localeCompare(a.name)
          case 'colorsDesc':
            return b.palette.length - a.palette.length
          case 'colorsAsc':
            return a.palette.length - b.palette.length
          default:
            return new Date(b.date) - new Date(a.date)
        }
      })

      return result.sort((a, b) => (b.isFavorite || false) - (a.isFavorite || false))
    })

    const generateId = () => {
      return Date.now().toString(36) + Math.random().toString(36).substr(2)
    }

    const saveCurrentPalette = () => {
      if (!props.currentPalette || props.currentPalette.length === 0) {
        showNotification('Сначала создайте палитру', 'warning')
        return
      }

      if (!newCollectionName.value.trim()) {
        showNotification('Введите название коллекции', 'warning')
        return
      }

      const nameExists = collections.value.some(
        (collection) => collection.name.toLowerCase() === newCollectionName.value.toLowerCase(),
      )

      if (nameExists) {
        showNotification('Коллекция с таким именем уже существует', 'warning')
        return
      }

      const newCollection = {
        id: generateId(),
        name: newCollectionName.value.trim(),
        date: new Date().toISOString(),
        palette: JSON.parse(JSON.stringify(props.currentPalette)),
        type: props.paletteType,
        mood: props.currentMood,
        tags: [],
        isFavorite: false,
      }

      collections.value.unshift(newCollection)
      saveToLocalStorage()
      newCollectionName.value = ''
      showNotification('Коллекция сохранена!', 'success')
      emit('collectionLoaded', newCollection.palette)
    }

    const loadCollection = (collection) => {
      activeCollectionId.value = collection.id
      emit('collectionLoaded', collection.palette)
      showNotification(`Загружена коллекция "${collection.name}"`, 'info')
    }

    const selectCollection = (collection) => {
      activeCollectionId.value = collection.id
    }

    const editCollection = (id) => {
      const collection = collections.value.find((c) => c.id === id)
      if (collection) {
        editCollectionId.value = id
        editCollectionName.value = collection.name
        editCollectionTags.value = [...(collection.tags || [])]
        showEditModal.value = true
      }
    }

    const saveEdit = () => {
      const index = collections.value.findIndex((c) => c.id === editCollectionId.value)
      if (index !== -1) {
        collections.value[index].name = editCollectionName.value.trim()
        collections.value[index].tags = [...editCollectionTags.value]
        saveToLocalStorage()
        showNotification('Коллекция обновлена', 'success')
      }
      closeModal()
    }

    const cancelEdit = () => {
      closeModal()
    }

    const deleteCollection = (id) => {
      if (confirm('Удалить эту коллекцию?')) {
        collections.value = collections.value.filter((c) => c.id !== id)
        if (activeCollectionId.value === id) {
          activeCollectionId.value = null
        }
        saveToLocalStorage()
        showNotification('Коллекция удалена', 'info')
      }
    }

    const clearAllCollections = () => {
      if (collections.value.length === 0) return

      if (confirm('Удалить ВСЕ коллекции? Это действие нельзя отменить.')) {
        collections.value = []
        activeCollectionId.value = null
        saveToLocalStorage()
        showNotification('Все коллекции удалены', 'info')
      }
    }

    const toggleFavorite = (id) => {
      const collection = collections.value.find((c) => c.id === id)
      if (collection) {
        collection.isFavorite = !collection.isFavorite
        saveToLocalStorage()
      }
    }

    const addTag = () => {
      if (newTag.value.trim() && !editCollectionTags.value.includes(newTag.value.trim())) {
        editCollectionTags.value.push(newTag.value.trim())
        newTag.value = ''
      }
    }

    const removeTag = (tag) => {
      editCollectionTags.value = editCollectionTags.value.filter((t) => t !== tag)
    }

    const filterByTag = (tag) => {
      searchQuery.value = tag
      emit('tagFiltered', tag)
    }

    const exportCollection = (collection) => {
      const data = {
        name: collection.name,
        colors: collection.palette.map((color) => color.hex),
        date: collection.date,
        type: collection.type,
      }

      const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' })
      const url = URL.createObjectURL(blob)
      const a = document.createElement('a')
      a.href = url
      a.download = `${collection.name.replace(/\s+/g, '_')}.json`
      document.body.appendChild(a)
      a.click()
      document.body.removeChild(a)
      URL.revokeObjectURL(url)

      showNotification('Коллекция экспортирована', 'success')
    }

    const copyColor = (hex) => {
      navigator.clipboard.writeText(hex)
      showNotification(`Цвет ${hex} скопирован`, 'info')
      emit('colorCopied', hex)
    }

    const formatDate = (dateString) => {
      const date = new Date(dateString)
      return date.toLocaleDateString('ru-RU', {
        day: '2-digit',
        month: '2-digit',
        year: 'numeric',
      })
    }

    const getTypeName = (type) => {
      const types = {
        analogous: 'Аналогичная',
        monochromatic: 'Монохромная',
        triadic: 'Триада',
        complementary: 'Комплементарная',
      }
      return types[type] || type
    }

    const getTypeColor = (type) => {
      const colors = {
        analogous: '#667eea',
        monochromatic: '#764ba2',
        triadic: '#f093fb',
        complementary: '#4facfe',
      }
      return colors[type] || '#666'
    }

    const showNotification = (message, type = 'info') => {
      notification.value = { show: true, message, type }
      setTimeout(() => {
        notification.value.show = false
      }, 3000)
    }

    const closeModal = () => {
      showEditModal.value = false
      editCollectionId.value = null
      editCollectionName.value = ''
      editCollectionTags.value = []
      newTag.value = ''
    }

    const saveToLocalStorage = () => {
      localStorage.setItem('colorCollections', JSON.stringify(collections.value))
    }

    const loadFromLocalStorage = () => {
      const saved = localStorage.getItem('colorCollections')
      if (saved) {
        try {
          collections.value = JSON.parse(saved)
        } catch (error) {
          console.error('Ошибка загрузки коллекций:', error)
          collections.value = []
        }
      }
    }

    onMounted(() => {
      loadFromLocalStorage()
    })

    watch(
      collections,
      () => {
        saveToLocalStorage()
      },
      { deep: true },
    )

    return {
      collections,
      newCollectionName,
      searchQuery,
      sortBy,
      activeCollectionId,
      showEditModal,
      editCollectionName,
      editCollectionTags,
      newTag,
      notification,
      totalPalettes,
      filteredCollections,

      saveCurrentPalette,
      loadCollection,
      selectCollection,
      editCollection,
      saveEdit,
      cancelEdit,
      deleteCollection,
      clearAllCollections,
      toggleFavorite,
      addTag,
      removeTag,
      filterByTag,
      exportCollection,
      copyColor,
      formatDate,
      getTypeName,
      getTypeColor,
      closeModal,
    }
  },
}
</script>

<style scoped>
.color-collections {
  background: white;
  padding: 25px;
  border-radius: 12px;
  margin: 30px 0;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
  position: relative;
}

.collections-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 15px;
  border-bottom: 2px solid #667eea;
}

.collections-header h3 {
  margin: 0;
  color: #333;
}

.collections-stats {
  display: flex;
  gap: 15px;
  font-size: 14px;
  color: #666;
}

.stats-item {
  background: #f5f5f5;
  padding: 5px 10px;
  border-radius: 15px;
}

.save-form {
  display: flex;
  gap: 10px;
  margin-bottom: 25px;
  flex-wrap: wrap;
  align-items: center;
}

.collection-input {
  flex: 1;
  min-width: 200px;
  padding: 10px 15px;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
}

.collection-input:focus {
  border-color: #667eea;
  outline: none;
}

.save-collection-btn {
  padding: 10px 20px;
  background-color: #667eea;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
  transition: background-color 0.3s;
}

.save-collection-btn:hover:not(:disabled) {
  background-color: #764ba2;
}

.save-collection-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.clear-collections-btn {
  padding: 10px 15px;
  background-color: #dc3545;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.clear-collections-btn:hover {
  background-color: #c82333;
}

.search-filter {
  display: flex;
  gap: 15px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.search-input {
  flex: 1;
  min-width: 200px;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
}

.sort-select {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
  background: white;
  min-width: 150px;
}

.collections-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.collection-card {
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  padding: 15px;
  transition: all 0.3s ease;
  background: #fafafa;
}

.collection-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.collection-card.active {
  border-color: #667eea;
  background: #f0f4ff;
}

.collection-content {
  cursor: pointer;
}

.collection-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 10px;
}

.collection-name {
  font-weight: 600;
  font-size: 16px;
  color: #333;
  margin-right: 10px;
}

.favorite-star {
  color: #ffc107;
  margin-left: 5px;
}

.favorite-btn {
  background: none;
  border: none;
  font-size: 18px;
  cursor: pointer;
  color: #ccc;
  padding: 0;
  width: 24px;
  height: 24px;
}

.favorite-btn.favorited {
  color: #ffc107;
}

.collection-meta {
  display: flex;
  gap: 10px;
  font-size: 12px;
  color: #666;
  margin-bottom: 15px;
  flex-wrap: wrap;
}

.collection-type {
  font-weight: 500;
}

.collection-preview {
  display: flex;
  height: 40px;
  margin-bottom: 10px;
  border-radius: 6px;
  overflow: hidden;
  border: 1px solid #ddd;
}

.mini-color {
  flex: 1;
  position: relative;
  transition: flex 0.3s ease;
}

.mini-color:hover {
  flex: 2;
  z-index: 2;
}

.mini-hex {
  position: absolute;
  bottom: 2px;
  right: 2px;
  font-size: 8px;
  color: white;
  text-shadow: 0 0 2px black;
  background: rgba(0, 0, 0, 0.3);
  padding: 1px 3px;
  border-radius: 2px;
}

.mini-more {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #e0e0e0;
  color: #666;
  font-size: 12px;
  font-weight: bold;
}

.collection-tags {
  display: flex;
  gap: 5px;
  flex-wrap: wrap;
  margin-top: 10px;
}

.tag {
  background: #e0e7ff;
  color: #4f46e5;
  padding: 3px 8px;
  border-radius: 12px;
  font-size: 11px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.tag:hover {
  background: #c7d2fe;
}

.tag.more {
  background: #f5f5f5;
  color: #999;
}

.collection-actions {
  display: flex;
  gap: 5px;
  margin-top: 15px;
  padding-top: 15px;
  border-top: 1px solid #eee;
}

.collection-action-btn {
  flex: 1;
  padding: 6px 8px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  transition: all 0.2s;
}

.collection-action-btn.load {
  background: #667eea;
  color: white;
}

.collection-action-btn.edit {
  background: #ffc107;
  color: #333;
}

.collection-action-btn.export {
  background: #17a2b8;
  color: white;
}

.collection-action-btn.delete {
  background: #dc3545;
  color: white;
}

.collection-action-btn:hover {
  opacity: 0.9;
  transform: translateY(-1px);
}

.empty-state {
  text-align: center;
  padding: 40px 20px;
  color: #666;
}

.empty-icon {
  font-size: 48px;
  margin-bottom: 15px;
}

.empty-state h4 {
  margin-bottom: 10px;
  color: #333;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  padding: 25px;
  border-radius: 10px;
  min-width: 400px;
  max-width: 500px;
}

.modal-content h4 {
  margin-bottom: 20px;
  color: #333;
}

.modal-input {
  width: 100%;
  padding: 10px;
  border: 2px solid #ddd;
  border-radius: 6px;
  margin-bottom: 15px;
  font-size: 14px;
}

.modal-tags {
  margin-bottom: 20px;
}

.tag-input {
  display: inline-block;
  width: calc(100% - 40px);
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  margin-right: 5px;
}

.add-tag-btn {
  display: inline-block;
  padding: 8px 12px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.tags-list {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  margin-top: 10px;
}

.modal-actions {
  display: flex;
  gap: 10px;
  justify-content: flex-end;
}

.modal-btn {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 500;
}

.modal-btn.save {
  background: #667eea;
  color: white;
}

.modal-btn.cancel {
  background: #6c757d;
  color: white;
}

.notification {
  position: fixed;
  top: 20px;
  right: 20px;
  padding: 12px 20px;
  border-radius: 6px;
  color: white;
  font-weight: 500;
  z-index: 1001;
  animation: slideIn 0.3s ease;
}

.notification.info {
  background: #17a2b8;
}

.notification.success {
  background: #28a745;
}

.notification.warning {
  background: #ffc107;
  color: #333;
}

.notification.error {
  background: #dc3545;
}

@keyframes slideIn {
  from {
    transform: translateX(100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

@media (max-width: 768px) {
  .collections-container {
    grid-template-columns: 1fr;
  }

  .save-form {
    flex-direction: column;
    align-items: stretch;
  }

  .collection-input,
  .search-input {
    min-width: unset;
  }

  .modal-content {
    min-width: unset;
    width: 90%;
    margin: 20px;
  }
}
</style>
