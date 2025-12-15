<template>
<div>
<h1>Vue + Laravel + MySQL</h1>
<p>{{ message }}</p>
</div>
</template>


<script setup>
import { ref, onMounted } from 'vue'


const message = ref('Loading...')


onMounted(async () => {
const res = await fetch('http://localhost:8000/api/hello')
const data = await res.json()
message.value = data.message
})
</script>