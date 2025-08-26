<template>
  <div id="app">
    <CartSummary :itemCount="products.length" />
    <Products :products="products" />
  </div>
</template>

<script>
import Products from './Products.vue';
import CartSummary from './CartSummary.vue';

export default {
  components: {
    Products,
    CartSummary
  },
  data() {
    return {
      products: [
        { name: 'Totoya', price: 1020 },
        { name: 'Missyubibi', price: 950 },
        { name: 'Forda Go', price: 900 },
      { name: 'Pinarello KALANG', price: 300 }
      ]
    }
  }
}
</script>