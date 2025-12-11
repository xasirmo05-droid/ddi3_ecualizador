<script setup>
const emit = defineEmits(['subir']);

function handleClick() {
    emit('subir');
}
</script>

<template>
    <button @click="handleClick"></button>
</template>

<style scoped>
    button {
    width: 14%;
    height: 4%;
    border-radius: 50%;
    border: 1px solid black;
    background-color: #868686;
    cursor: pointer;
}

</style>