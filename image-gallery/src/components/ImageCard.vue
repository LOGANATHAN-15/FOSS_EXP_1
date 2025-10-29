<template>
  <div class="card" @click="$emit('imageClick', image)">
    <img :src="image.src" :alt="image.title" />
    <p>{{ image.title }}</p>
  </div>
</template>

<script>
export default {
  name: "ImageCard",
  props: ["image"],
};
</script>

<style>
.card {
  cursor: pointer;
  background: #fff;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0px 2px 6px rgba(0,0,0,0.2);
  transition: transform 0.2s;
}
.card:hover {
  transform: scale(1.05);
}
.card img {
  width: 100%;
  height: auto;
  display: block;
}
.card p {
  padding: 10px;
  font-weight: bold;
  text-align: center;
}
</style>
