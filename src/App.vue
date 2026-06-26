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

const prevProducts = () => {
  state.index = state.index <= 1 ? 20 : state.index - 1;
};
</script>

<template>
  <div class="container">
    <button @click="prevProducts" class="prev-btn">
      <ChevronLeft />
    </button>
    <Cards
      v-if="state.data"
      :id="state.index"
      :price="state.data.price"
      :image="state.data.image"
      :category="state.data.category"
      :rate="state.data.rating?.rate"
      :count="state.data.rating.count"
      :description="state.data.description"
      :title="state.data.title"
    />

    <div v-else>
      <p>Loading...</p>
    </div>

    <button @click="nextProducts" class="next-btn">
      <ChevronRight />
    </button>
  </div>
</template>

<style src="./style/main.css"></style>
