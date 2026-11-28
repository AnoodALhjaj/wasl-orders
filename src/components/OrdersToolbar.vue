<script setup>
const searchQuery = defineModel('searchQuery', { type: String, default: '' })
const sortBy = defineModel('sortBy', { type: String, default: 'created_at' })
const sortDirection = defineModel('sortDirection', { type: String, default: 'desc' })

function toggleSort(field) {
  if (sortBy.value === field) {
    sortDirection.value = sortDirection.value === 'asc' ? 'desc' : 'asc'
  } else {
    sortBy.value = field
    sortDirection.value = 'desc'
  }
}

function clearSearch() {
  searchQuery.value = ''
}

function getDirectionLabel(field) {
  if (sortBy.value !== field) return ''
  if (field === 'created_at') {
    return sortDirection.value === 'desc' ? 'الأحدث ↓' : 'الأقدم ↑'
  }
  return sortDirection.value === 'desc' ? 'الأعلى ↓' : 'الأقل ↑'
}
</script>

<template>
  <div class="toolbar">
    <div class="search-box">
      <label for="customer-search" class="sr-only">بحث باسم الزبون</label>
      <input
        id="customer-search"
        v-model="searchQuery"
        type="search"
        placeholder="ابحث باسم الزبون..."
        autocomplete="off"
      />
      <button
        v-if="searchQuery.trim().length > 0"
        type="button"
        class="clear-btn"
        aria-label="مسح البحث"
        title="مسح البحث"
        @click="clearSearch"
      >
        ×
      </button>
    </div>

    <div class="sort-actions">
      <button
        type="button"
        class="sort-btn"
        :class="{ active: sortBy === 'created_at' }"
        @click="toggleSort('created_at')"
      >
        ترتيب حسب التاريخ
        <span v-if="sortBy === 'created_at'">({{ getDirectionLabel('created_at') }})</span>
      </button>

      <button
        type="button"
        class="sort-btn"
        :class="{ active: sortBy === 'total' }"
        @click="toggleSort('total')"
      >
        ترتيب حسب المبلغ
        <span v-if="sortBy === 'total'">({{ getDirectionLabel('total') }})</span>
      </button>
    </div>
  </div>
</template>