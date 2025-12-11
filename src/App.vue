<script setup>
import Regulador from './components/regulador.vue';
</script>

<template>
  <div id="contenedor">
    <Regulador/>
    <Regulador/>
    <Regulador/>
    <Regulador/>
    <Regulador/>
    <Regulador/>
    <Regulador/>
    <Regulador/>
    <Regulador/>
    <Regulador/>
  </div>
</template>

<style scoped>
html, body, #app {
  height: 100%;
  margin: 0;
}
#contenedor {
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
  gap: 1%;
  height: 90vh;
  width: 100%;
}
</style>
