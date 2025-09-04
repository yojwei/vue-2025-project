<script setup>
import { onMounted, onUnmounted, ref, reactive, provide } from 'vue';
import ProductList from '@/components/carts/ProductList.vue';
import Cart from '@/components/carts/Cart.vue';
import Notification from '@/components/carts/Notification.vue';

const BOOTSTRAP_CDN = 'https://cdnjs.cloudflare.com/ajax/libs/bootstrap/5.0.2/css/bootstrap.min.css';
let bootstrapLink = null;

onMounted(() => {
  bootstrapLink = document.createElement('link');
  bootstrapLink.rel = 'stylesheet';
  bootstrapLink.href = BOOTSTRAP_CDN;
  bootstrapLink.id = 'bootstrap-cdn-link';
  document.head.appendChild(bootstrapLink);
});

onUnmounted(() => {
  if (bootstrapLink && document.head.contains(bootstrapLink)) {
    document.head.removeChild(bootstrapLink);
  } else {
    // 若 link 被其他方式插入，也嘗試用 id 移除
    const link = document.getElementById('bootstrap-cdn-link');
    if (link) document.head.removeChild(link);
  }
});

const products = ref([
  {
    id: 1,
    name: '耳罩式藍牙耳機',
    description: '舒適配戴，支援降噪技術',
    price: 2490,
    image:
      'https://images.unsplash.com/photo-1546435770-a3e426bf472b?q=80&w=2065&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
  },
  {
    id: 4,
    name: '耳罩式彩虹耳機',
    description: '舒適配戴，支援降噪技術',
    price: 1380,
    image:
      'https://images.unsplash.com/photo-1524678606370-a47ad25cb82a?q=80&w=2069&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
  },
  {
    id: 5,
    name: '時尚藍牙耳機',
    description: '舒適配戴，支援降噪技術',
    price: 7990,
    image:
      'https://images.unsplash.com/photo-1628116709703-c1c9ad550d36?q=80&w=2071&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
  },
  {
    id: 2,
    name: '機械式鍵盤',
    description: '紅軸機械鍵盤，打字手感極佳',
    price: 1890,
    image:
      'https://images.unsplash.com/photo-1595044426077-d36d9236d54a?q=80&w=2070&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
  },
  {
    id: 3,
    name: '無線滑鼠',
    description: '靜音按鍵設計，長效電池',
    price: 890,
    image:
      'https://images.unsplash.com/photo-1527814050087-3793815479db?q=80&w=1928&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
  },
])

const carts = ref([])

const notificationState = reactive({
  message: ' ',
  isShow: false,
  type: 'success', // 'success', 'error', 'warning' (可擴展更多類型)
})

const showNotification = (message, type) => {
  notificationState.message = message
  notificationState.isShow = true
  notificationState.type = type

  setTimeout(() => {
    notificationState.isShow = false
  }, 2000)
}

provide('notificationState', notificationState)
provide('showNotification', showNotification)

const addToCart = (product) => {
  const existingCartItem = carts.value.find((item) => item.id === product.id);
  if (existingCartItem) {
    existingCartItem.quantity += 1;
  } else {
    carts.value.push({ ...product, quantity: 1 });
  }
  showNotification(`${product.name} 已加入購物車`, 'success');
};

const removeFromCart = (product) => {
  const index = carts.value.findIndex((item) => item.id === product.id);
  if (index !== -1) {
    carts.value.splice(index, 1);
    showNotification(`${product.name} 已從購物車移除`, 'error');
  } else {
    showNotification(`${product.name} 不在購物車中`, 'warning');
  }
};
</script>

<template>
  <div class="container">
    <div class="row">
      <!-- 商品列表區 -->
      <ProductList :products="products" @add-to-cart="addToCart" />
      <!-- 購物車區 -->
      <Cart :carts="carts" @remove-from-cart="removeFromCart" />
    </div>
  </div>


  <!-- 通知元件 -->
  <Notification />
</template>

<style scoped></style>
