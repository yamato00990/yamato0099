<script setup lang="ts">
defineProps<{
    url: string;
    title: string;
    text: string;
}>();
</script>

<style scoped>
    div {
        border: 1px solid #ccc;
        padding: 10px;
        margin: 10px;
    }
    img {
        max-width: 100%;
        height: auto;
    }
</style>
    

<template>
    <div>
        <img :src="url" :alt="title" />
        <h1>{{ title }}</h1>
        <p>{{ text }}</p>
    </div>
</template>