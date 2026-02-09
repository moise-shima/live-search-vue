<script setup>
import { ref, computed, onUpdated } from 'vue'

const searchTerm = ref('')
const dropdownRef = ref(null)

const products = ref([
  'Laptop',
  'Phone',
  'Headphones',
  'Keyboard',
  'Mouse',
  'Monitor',
  'Printer'
])

const filteredProducts = computed(() => {
  return products.value.filter(product =>
    product.toLowerCase().includes(searchTerm.value.toLowerCase())
  )
})

onUpdated(() => {
  console.log('Filtered products:', filteredProducts.value)

  if (dropdownRef.value) {
    console.log(
      'Dropdown height:',
      dropdownRef.value.offsetHeight + 'px'
    )
  }
})
</script>

<template>
  <div class="search-container">
    <input
      type="text"
      v-model="searchTerm"
      placeholder="Search products..."
    />

    <ul v-if="searchTerm" ref="dropdownRef">
      <li v-for="(product, index) in filteredProducts" :key="index">
        {{ product }}
      </li>
    </ul>
  </div>
</template>

<style scoped>
.search-container {
  width: 300px;
  margin: 50px auto;
}

input {
  width: 100%;
  padding: 8px;
}

ul {
  border: 1px solid #ccc;
  margin-top: 5px;
  padding: 0;
}

li {
  list-style: none;
  padding: 6px;
}
</style>
