<script setup lang="ts">
import { useRoute } from 'vue-router';
const route = useRoute()
</script>

<template>
  <div>
    <h1>hi in a single page </h1>
    <h1>product id {{ route.params?.id }} </h1>
  </div>
</template>

<style lang="scss" scoped>

</style>
