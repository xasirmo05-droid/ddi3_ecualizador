<script setup>
const emit = defineEmits(["bajar"]);

function handleClick() {
    emit("bajar");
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
    color: white;
    font-size: 20px;
    cursor: pointer;
}
</style>