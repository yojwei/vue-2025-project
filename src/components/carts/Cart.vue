<script setup>
import { computed } from 'vue';

const props = defineProps({
  carts: {
    type: Array,
    required: false,
    default: () => [],
  },
});

const emit = defineEmits(['remove-from-cart'])

const handleRemoveFromCart = (product) => {
  emit('remove-from-cart', product);
};

const totalPrice = computed(() => {
  return props.carts.reduce((total, item) => total + item.price * item.quantity, 0);
});

</script>

<template>
  <div class="col-md-4">
    <h2 class="mb-3">購物車</h2>
    <div v-if="props.carts.length === 0" class="text-muted">購物車是空的</div>
    <ul class="list-group mb-3" v-for="cart in props.carts" :key="cart.id">
      <li class="list-group-item d-flex justify-content-between align-items-center">
        <div>
          <h6 class="my-0">{{ cart.name }}</h6>
          <small class="text-muted">數量：{{ cart.quantity }}</small>
        </div>
        <div>
          <span class="text-muted">${{ cart.price }}</span>
          <button class="btn btn-sm btn-outline-danger ms-2" @click="handleRemoveFromCart(cart)"> 移除 </button>
        </div>
      </li>
    </ul>
    <h5 v-if="props.carts.length > 0">總金額：{{ totalPrice }}</h5>
  </div>
</template>

<style scoped></style>
