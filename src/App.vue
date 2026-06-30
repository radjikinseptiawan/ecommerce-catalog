<script setup>
import { ChevronLeft, ChevronRight, Star, Users } from "@lucide/vue";
import { defineComponent, reactive, watch } from "vue";
import Cards from "./components/cards/Cards.vue";

const state = reactive({
  index: 1,
  data: {},
});

const fetchApi = async () => {
  try {
    const response = await fetch(
      `https://fakestoreapi.com/products/${state.index}`,
    );
    const data = await response.json();
    state.data = data;
  } catch (error) {
    console.error(error);
  } finally {
  }
};

watch(
  () => state.index,
  async () => await fetchApi(),
  { immediate: true },
);

const nextProducts = () => {
  state.index = state.index >= 20 ? 1 : state.index + 1;
};

const selectionBackground = (category) => {
  if (category == `women's clothing`) {
    return "background-female";
  } else if (category == `men's clothing`) {
    return "background-male";
  } else {
    return "background-unavailable";
  }
};
</script>

<template>
  <div :class="selectionBackground(state.data.category)">
    <!-- Background belakang -->
  </div>
  <div class="container">
    <Cards
      v-if="state.data"
      :title="state.data.title"
      :category="state.data.category"
      :rating="state.data.rating.rate"
      :price="state.data.price"
      :description="state.data.description"
      :images="state.data.image"
      @click="nextProducts"
    />

    <div v-else>
      <p>Loading...</p>
    </div>
  </div>
</template>

<style src="./style/main.css"></style>
