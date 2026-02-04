<script setup lang="ts">
import { ref } from 'vue'
import MyForm from './components/MyForm.vue'

const receivedData = ref<any>(null)

function handleFormData(data: any) {
  receivedData.value = data
}
</script>

<template>
  <MyForm @formSubmit="handleFormData" />

  <div v-if="receivedData">
    <h2>Parent received data:</h2>
    <pre>{{ receivedData }}</pre>
  </div>
</template>
