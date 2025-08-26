<template>
  <div>
    <h3>Products</h3>
    <ul>
      <li
        v-for="product in products"
        :key="product.name"
        :class="{ expensive: product.price > 1000, affordable: product.price <= 50 }"
      >
        {{ product.name }}
        <span v-if="showPrices"> - {{ formatCurrency(product.price) }}</span>
      </li>
    </ul>
    <p>Total Price: {{ formatCurrency(totalCost) }}</p>
  </div>
</template>

<script>
import { formatCurrency } from './helpers';

export default {
  props: ['products'],
  data() {
    return {
      showPrices: true
    }
  },
  computed: {
    totalCost() {
      return this.products.reduce((sum, p) => sum + p.price, 0)
    }
  },
  methods: {
    formatCurrency
  }
}
</script>

<style scoped>
.expensive {
  color: red;
  font-weight: bold;
}
.affordable {
  color: green;
}
</style>