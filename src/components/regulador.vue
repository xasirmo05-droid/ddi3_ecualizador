<script setup>
import { ref } from 'vue'
import botonSubir from './botonSubir.vue';
import botonBajar from './botonBajar.vue';
const contador = ref(0);
const posicion = ref(50);
// Limites para la bola
const Min = 0;
const Max = 98;

function subir() {
    if (posicion.value > Min) {
        contador.value++;
        posicion.value -= 3;
    }else{
        posicion.value = Min;
        console.log("no puede subir");
    }
}
function bajar() {
    if (posicion.value < Max) {
        console.log("bajar");
        contador.value--;
        posicion.value += 3;
    }else{
        posicion.value = Max;
        console.log("no puede bajar");
    }
}
</script>

<template>
<div class="contBarra">
    <botonSubir @subir="subir"/>
    <div class="barra">
        <div class="bola" :style="{top: posicion + '%'}"></div>
    </div>
    <botonBajar @bajar="bajar"/>
    <p>{{ contador }}</p>
</div>
</template>

<style scoped>
.contBarra {
  display: flex;
  flex-direction: column; 
  align-items: center;    
  justify-content: center;
  gap: 20px;              
  height: 90vh;
  width: 100%;
}

.barra {
    width: 8%;
    height: 80vh; 
    background-color: black;
    border-radius: 10px;
    position: relative;
}


.bola {
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
    background-color: #868686;
    width: 200%;
    height: 4%;
    border-radius: 50%;
    border: 10px rgba(134, 134, 134, 0.5);
    transition: top 0.2s ease;
}

.bola::before{
   content: "";
   position: absolute;
   top: 50%;
   left: 50%;
   transform: translate(-50%, -50%);
   width: 200%;
   height: 200%;
   border-radius: 50%;
   background-color: rgba(134,134,134,0.5);
   z-index: -1;
}
</style>
