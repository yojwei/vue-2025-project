<script setup>
const props = defineProps({
  products: {
    type: Array,
    required: true,
  },
});

const emit = defineEmits(['add-to-cart'])

const handleAddToCart = (product) => {
  emit('add-to-cart', product);

  // 顯示通知
  showNotification(`${product.name} 已加入購物車`, 'success');
};
</script>

<template>
  <div class="col-md-8">
    <h2 class="mb-3">商品列表</h2>
    <div class="row">
      <div class="col-md-4 mb-4" v-for="product in props.products" :key="product.id">
        <div class="card h-100">
          <img :src="product.image" class="card-img-top">
          <div class="card-body">
            <h5 class="card-title">{{ product.name }}</h5>
            <p class="card-text">{{ product.description }}</p>
            <p class="fw-bold text-primary">${{ product.price }}</p>
            <button class="btn btn-success w-100" @click="handleAddToCart(product)"> 加入購物車 </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.card-img-top {
  height: 150px;
  object-fit: cover;
}
</style>
