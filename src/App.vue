<script setup>
import MyBar from './views/MyBar.vue';
</script>

<template>
  <div id="app">
    <MyBar />
    <router-view/>
  </div>
  <main>
    
  </main>
</template>

<script>
export default {
  name : "App",
  components : {
    MyBar,
  },
};
</script>

<style scoped>
</style>