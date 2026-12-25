<script setup lang="ts">
</script>

<template>
  <div class="flex justify-center items-center h-screen">
    <h1 class="title text-7xl font-bold">KDMV</h1>
  </div>
</template>

<style scoped>
.title {
  animation: fade-up 1s ease-out both;
}

@keyframes fade-up {
  from {
    opacity: 0;
    transform: translateY(30px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>

