<template>
  <div>
    <p>Cart Summary</p>
    <p v-if="itemCount === 0">Cart is empty</p>
    <p v-else>Items in Cart: {{ itemCount }}</p>
  </div>
</template>

<script>
export default {
  props: ['itemCount']
}
</script>