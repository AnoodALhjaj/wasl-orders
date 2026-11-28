<script setup>
defineProps({
  status: { type: String, required: true },
  label: { type: String, required: true },
})
</script>

<template>
  <span class="badge" :class="`badge--${status}`">
    {{ label }}
  </span>
</template>

<style scoped>
.badge {
  display: inline-block;
  padding: 4px 10px;
  border-radius: 999px;
  font-size: 0.85rem;
  font-weight: 600;
}
.badge--new {
  background: #e0f2fe;
  color: #0369a1;
}
.badge--on_the_way {
  background: #fef3c7;
  color: #b45309;
}
.badge--delivered {
  background: #dcfce7;
  color: #15803d;
}
</style>