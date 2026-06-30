<script setup></script>
<template>
  <div class="card-box">
    <div>
      <p>This product is unavailable to show</p>
      <button @click="emit('click')">
        Next Product
        <ChevronRight />
      </button>
    </div>
  </div>
</template>
<style scoped>
.card-box {
  background-image: url("sad-face.png");
  background-repeat: no-repeat;
  background-position: center center;
  background-color: #ffffff;
  display: flex;
  flex-direction: column;
  padding: 16px 8px;
  justify-content: center;
  align-items: center;
  width: 1034px;
  z-index: 10;
  height: 580px;
  top: 123px;
  border-radius: 1em;
  left: 125px;
  box-shadow: 3px 2px 2px rgba(0, 0, 0, 0.2);
}
.card-box button {
  background-color: unset;
  border-radius: 4px;
  width: 465px;
  height: 42px;
  top: 409px;
  cursor: pointer;
  left: 431px;
  border-radius: 4px;
}

.card-box div {
  text-align: center;
}
</style>
