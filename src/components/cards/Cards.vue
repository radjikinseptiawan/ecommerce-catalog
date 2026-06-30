<script setup>
import { ChevronRight, ShoppingBasket } from "@lucide/vue";
import UnavailableCards from "./UnavailableCards.vue";

const props = defineProps({
  images: String,
  price: Number,
  title: String,
  category: String,
  rating: String,
  description: String,
});

const emit = defineEmits({
  click: () => {},
});

const headerSelection = (category) => {
  if (category == "men's clothing") {
    return "card-header-men";
  } else if (category == "women's clothing") {
    return "card-header-female";
  } else {
    return `is'ntAvailable`;
  }
};

const footerSelection = (category) => {
  if (category == "men's clothing") {
    return "card-footer-men";
  } else if (category == "women's clothing") {
    return "card-footer-female";
  } else {
    return `is'ntAvailable`;
  }
};

const footerBtnSelection = (category) => {
  if (category == "men's clothing") {
    return "card-action-btn-men";
  } else if (category == "women's clothing") {
    return "card-action-btn-female";
  } else {
    return `is'ntAvailable`;
  }
};
</script>
<template>
  <div
    class="card-box"
    v-if="
      props.category == `men's clothing` || props.category == `women's clothing`
    "
  >
    <div>
      <img class="card-images" :src="props.images" alt="" />
    </div>
    <div>
      <div :class="headerSelection(props.category)">
        <h1>{{ props.title }}</h1>
        <div class="card-subtitle">
          <p>{{ props.category }}</p>
          <div class="product-rating">
            <p>{{ props.rating }}</p>
          </div>
        </div>
      </div>
      <hr class="divide-line" />
      <div class="card-body">
        <p>{{ props.description }}</p>
      </div>
      <hr class="divide-line" />
      <div :class="footerSelection(props.category)">
        <h1>{{ props.price }}$</h1>
        <div :class="footerBtnSelection(props.category)">
          <button>
            <ShoppingBasket />
            Buy Now
          </button>
          <button @click="emit('click')">
            Next Product
            <ChevronRight />
          </button>
        </div>
      </div>
    </div>
  </div>
  <UnavailableCards v-else @click="emit('click')" />
</template>

<style scoped>
.card-images {
  width: 301px;
  height: 383px;
  top: 231px;
  left: 177px;
}

.card-box {
  background-color: #ffffff;
  display: flex;
  padding: 16px 8px;
  align-items: center;
  width: 1034px;
  z-index: 10;
  gap: 5em;
  height: 580px;
  top: 123px;
  border-radius: 1em;
  left: 125px;
  box-shadow: 3px 2px 2px rgba(0, 0, 0, 0.2);
}

.card-action-btn-men {
  display: flex;
  gap: 12px;
}

.card-action-btn-female {
  display: flex;
  gap: 12px;
}

.card-action-btn-men button:first-child {
  background-color: #002772;
  align-items: center;
  color: #ffffff;
  display: flex;
  align-items: center;
  gap: 1.5em;
  border: none;
  cursor: pointer;
  width: 259px;
  height: 42px;
  top: 615px;
  left: 555px;
  justify-items: center;
  justify-content: center;
  text-align: center;
  border-radius: 4px;
}

.divide-line {
  color: rgba(0, 0, 0, 0.2);
}

.card-action-btn-men button:last-child {
  background-color: unset;
  align-items: center;
  color: #002772;
  display: flex;
  cursor: pointer;
  align-items: center;
  gap: 1.5em;
  border: solid #002772 2px;
  width: 259px;
  height: 42px;
  top: 615px;
  left: 555px;
  justify-items: center;
  justify-content: center;
  text-align: center;
  border-radius: 4px;
}

.card-footer-men {
  color: #002772;
}

.card-header-men h1 {
  color: #002772;
  font-size: 28px;
  font-weight: 600;
  font-family: Arial, Helvetica, sans-serif;
}

.card-subtitle {
  display: flex;
  font-weight: 400;
  color: #3f3f3f;
  font-size: 18px;
  padding-right: 32px;
  font-family: Arial, Helvetica, sans-serif;
  justify-content: space-between;
}

.card-body {
  height: 8.4em;
  overflow-y: auto;
  font-family: Arial, Helvetica, sans-serif;
  color: #3f3f3f;
}

.card-action-btn-female button:first-child {
  background-color: #720060;
  align-items: center;
  color: #ffffff;
  display: flex;
  align-items: center;
  gap: 1.5em;
  border: none;
  cursor: pointer;
  width: 259px;
  height: 42px;
  top: 615px;
  left: 555px;
  justify-items: center;
  justify-content: center;
  text-align: center;
  border-radius: 4px;
}

.divide-line {
  color: rgba(0, 0, 0, 0.2);
}

.card-action-btn-female button:last-child {
  background-color: unset;
  align-items: center;
  color: #720060;
  display: flex;
  cursor: pointer;
  align-items: center;
  gap: 1.5em;
  border: solid #720060 2px;
  width: 259px;
  height: 42px;
  top: 615px;
  left: 555px;
  justify-items: center;
  justify-content: center;
  text-align: center;
  border-radius: 4px;
}

.card-footer-female {
  color: #720060;
}

.card-header-female h1 {
  color: #720060;
  font-size: 28px;
  font-weight: 600;
  font-family: Arial, Helvetica, sans-serif;
}
</style>
