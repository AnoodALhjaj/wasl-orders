<script setup>
import { ref, computed, onMounted } from 'vue'
import OrdersToolbar from './components/OrdersToolbar.vue'
import OrdersList from './components/OrdersList.vue'

const orders = ref([])
const isLoading = ref(false)
const errorMessage = ref('')
const searchQuery = ref('')
const sortBy = ref('created_at') // 'created_at' | 'total'
const sortDirection = ref('desc') // 'asc' | 'desc'

async function fetchOrders() {
  isLoading.value = true
  errorMessage.value = ''

  try {
    const response = await fetch('https://evancode.dev/task-files/wasl-orders.json')
    if (!response.ok) {
      throw new Error('Failed to load orders')
    }
    const data = await response.json()
    orders.value = Array.isArray(data.orders) ? data.orders : []
  } catch {
    errorMessage.value = 'تعذر تحميل قائمة الطلبات. يرجى التحقق من الاتصال وإعادة المحاولة.'
  } finally {
    isLoading.value = false
  }
}

const stats = computed(() => {
  const total = orders.value.length
  const newCount = orders.value.filter((o) => o.status === 'new').length
  const onTheWayCount = orders.value.filter((o) => o.status === 'on_the_way').length
  const deliveredCount = orders.value.filter((o) => o.status === 'delivered').length
  return { total, newCount, onTheWayCount, deliveredCount }
})

const filteredAndSortedOrders = computed(() => {
  const query = searchQuery.value.trim().toLowerCase()

  const filtered = query
    ? orders.value.filter((order) => order.customer.toLowerCase().includes(query))
    : [...orders.value]

  return filtered.sort((a, b) => {
    const valueA =
      sortBy.value === 'created_at'
        ? new Date(a.created_at).getTime()
        : Number(a.total)
    const valueB =
      sortBy.value === 'created_at'
        ? new Date(b.created_at).getTime()
        : Number(b.total)

    return sortDirection.value === 'asc' ? valueA - valueB : valueB - valueA
  })
})

onMounted(fetchOrders)
</script>

<template>
  <main class="page" dir="rtl">
    <header class="page-header">
      <div>
        <h1 class="brand-title">طلبات «وصّل» للتوصيل</h1>
        <p class="brand-subtitle">متابعة طلبات الزبائن والبحث بسهولة</p>
      </div>

      <div v-if="!isLoading && !errorMessage" class="stats-strip">
        <span class="stat-pill">الإجمالي: <strong>{{ stats.total }}</strong></span>
        <span class="stat-pill">جديد: <strong>{{ stats.newCount }}</strong></span>
        <span class="stat-pill">في الطريق: <strong>{{ stats.onTheWayCount }}</strong></span>
        <span class="stat-pill">تم التوصيل: <strong>{{ stats.deliveredCount }}</strong></span>
      </div>
    </header>

    <OrdersToolbar
      v-model:search-query="searchQuery"
      v-model:sort-by="sortBy"
      v-model:sort-direction="sortDirection"
    />

    <div v-if="isLoading" class="state-box">
      جاري تحميل الطلبات...
    </div>

    <div v-else-if="errorMessage" class="state-box state-box--error">
      <p>{{ errorMessage }}</p>
      <button type="button" class="retry-btn" @click="fetchOrders">
        إعادة المحاولة
      </button>
    </div>

    <div v-else-if="filteredAndSortedOrders.length === 0" class="state-box">
      لا توجد طلبات مطابقة لاسم الزبون المدخل.
    </div>

    <OrdersList v-else :orders="filteredAndSortedOrders" />
  </main>
</template>