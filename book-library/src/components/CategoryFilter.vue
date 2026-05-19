<template>
  <div>
    <select @change="$emit('filter-category', $event.target.value)">
      <option
        v-for="category in categories"
        :key="category"
        :value="category"
      >
        {{ category }}
      </option>
    </select>
  </div>
</template>

<script setup>
defineProps({
  categories: Array
})

defineEmits(['filter-category'])
</script>