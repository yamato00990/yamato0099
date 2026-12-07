<script setup lang="ts">
import User from './components/User.vue'

import { ref , onMounted } from 'vue';

const users = ref<Array<{ url: string; title: string; }>>([])

onMounted(async () => {
    const resp = await fetch('https://jsonplaceholder.typicode.com/users?_limit=10');
    const data = await resp.json();
    users.value = data;
})


</script>

<template>
  <div v-for="user in users" :key="user.id">
        <User 
        :url="user.url"
        :title="user.title"
        text="user.url"
        />
  </div>
  <User 
    url="https://placehold.jp/150x150.png"
    title="user2"
    text="This is the second user."
  />
  <User 
    url="https://placehold.jp/150x150.png"
    title="user3"
    text="This is the third user."
  />

</template>