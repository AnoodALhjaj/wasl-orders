<script setup>
import StatusBadge from './StatusBadge.vue'

defineProps({
  orders: { type: Array, required: true },
})

function formatAmount(total, currency = 'YER') {
  const formatted = Number(total).toLocaleString('ar-YE')
  return currency === 'YER' ? `${formatted} ر.ي` : `${formatted} ${currency}`
}

function formatDate(isoString) {
  return new Date(isoString).toLocaleString('ar-YE', {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
    hour: '2-digit',
    minute: '2-digit',
  })
}
</script>

<template>
  <div class="orders-wrapper">
    <!-- جدول للكمبيوتر -->
    <table class="orders-table">
      <thead>
        <tr>
          <th>رقم الطلب</th>
          <th>اسم الزبون</th>
          <th>المبلغ</th>
          <th>التاريخ</th>
          <th>الحالة</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="order in orders" :key="order.id">
          <td class="order-id">{{ order.id }}</td>
          <td>{{ order.customer }}</td>
          <td>{{ formatAmount(order.total, order.currency) }}</td>
          <td>{{ formatDate(order.created_at) }}</td>
          <td>
            <StatusBadge :status="order.status" :label="order.status_ar" />
          </td>
        </tr>
      </tbody>
    </table>

    <!-- جدول او بطاقات للجوال -->
    <div class="orders-cards">
      <article v-for="order in orders" :key="order.id" class="order-card">
        <div class="card-top">
          <span class="order-id">{{ order.id }}</span>
          <StatusBadge :status="order.status" :label="order.status_ar" />
        </div>
        <h3 class="card-customer">{{ order.customer }}</h3>
        <div class="card-meta">
          <span><strong>المبلغ:</strong> {{ formatAmount(order.total, order.currency) }}</span>
          <span><strong>التاريخ:</strong> {{ formatDate(order.created_at) }}</span>
        </div>
      </article>
    </div>
  </div>
</template>