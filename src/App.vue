<template>
  <div class="container">
    <h2>Live Product Search</h2>

    <input
      type="text"
      v-model="search"
      placeholder="Search products..."
      class="search-input"
    />

    <ul ref="dropdown" v-if="filteredProducts.length">
      <li v-for="product in filteredProducts" :key="product">
        {{ product }}
      </li>
    </ul>

    <p v-else>No products found</p>
  </div>
</template>

<script setup>
import { ref, computed, onUpdated } from "vue";

const search = ref("");

const products = ref([
  "Laptop",
  "Phone",
  "Headphones",
  "Keyboard",
  "Mouse",
  "Monitor",
  "Printer"
]);

const dropdown = ref(null);

// Live filtering
const filteredProducts = computed(() => {
  return products.value.filter(product =>
    product.toLowerCase().includes(search.value.toLowerCase())
  );
});

// Runs AFTER DOM updates
onUpdated(() => {
  console.log("Filtered results:", filteredProducts.value);

  if (dropdown.value) {
    console.log("Dropdown height:", dropdown.value.offsetHeight + "px");
  }
});
</script>

<style>
.container {
  width: 300px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
}

.search-input {
  width: 100%;
  padding: 8px;
  margin-bottom: 10px;
}

ul {
  list-style: none;
  padding: 0;
  border: 1px solid #ccc;
}

li {
  padding: 8px;
  border-bottom: 1px solid #eee;
}
</style>

