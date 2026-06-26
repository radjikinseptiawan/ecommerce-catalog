<script setup>
import { ShoppingBasket, Star, Users } from "@lucide/vue";
import { computed } from "vue";

const props = defineProps({
  title: String,
  description: String,
  image: String,
  category: String,
  id: Number,
  rate: [String, Number],
  count: Number,
  price: Number,
});

const isAvailable = computed(() => {
  return (
    props.category === "men's clothing" || props.category === "women's clothing"
  );
});
</script>

<template>
  <div>
    <p>Product ke : {{ props.id }}</p>

    <div
      class="card-container"
      :class="{
        'card-men': props.category === `men's clothing`,
        'card-women': props.category === `women's clothing`,
        'card-unavailable': !isAvailable,
      }"
    >
      <div v-if="!isAvailable" class="unavailable-content">
        <p>🚫 Produk Tidak Tersedia</p>
        <span>Kategori ini tidak ditampilkan</span>
      </div>

      <template v-else>
        <div class="card-image">
          <img :src="props.image" :alt="props.title" />
        </div>

        <div class="card-content">
          <h1>{{ props.title }}</h1>
          <p class="description">{{ props.description }}</p>
        </div>

        <div class="card-rating">
          <span class="card-rating-content">
            <Star :size="16" />
            <p>{{ props.rate }}</p>
          </span>
          <span class="card-rating-content">
            <Users :size="16" />
            <p>({{ props.count }})</p>
          </span>
        </div>

        <div class="category-badge">{{ props.category }}</div>

        <div class="card-action">
          <span class="price">${{ props.price }}</span>
          <button class="btn-add-cart">
            <ShoppingBasket :size="18" />
            Add to Cart
          </button>
        </div>
      </template>
    </div>
  </div>
</template>

<style src="../../style/cards.css"></style>
