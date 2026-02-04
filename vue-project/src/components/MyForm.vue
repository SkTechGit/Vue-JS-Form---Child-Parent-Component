<template>
  <div class="form-box">
    <h2>Registration Form</h2>

    <form @submit.prevent="handleSubmit">

      <label>Name:</label>
      <input type="text" v-model="form.name" />

      <label>Email:</label>
      <input type="email" v-model="form.email" />

      <label>Password:</label>
      <input type="password" v-model="form.password" />

      <label>Role:</label>
      <select v-model="form.role">
        <option value="">Select Role</option>
        <option>Student</option>
        <option>Developer</option>
        <option>Intern</option>
      </select>

      <label>Message:</label>
      <textarea v-model="form.message"></textarea>

      <button type="submit">Submit</button>
    </form>

    <div v-if="submitted" class="output">
      <h3>Submitted Data:</h3>
      <pre>{{ form }}</pre>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue'

const emit = defineEmits(['formSubmit'])

const form = reactive({
  name: '',
  email: '',
  password: ''
})

function handleSubmit() {
  emit('formSubmit', { ...form })
}
</script>

<style>
.form-box {
  max-width: 400px;
  margin: 40px auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
}

label {
  display: block;
  margin-top: 10px;
}

input, textarea, select {
  width: 100%;
  padding: 8px;
  margin-top: 5px;
}

button {
  margin-top: 15px;
  padding: 10px;
  width: 100%;
  cursor: pointer;
}

.output {
  margin-top: 20px;
  background: #f5f5f5;
  padding: 10px;
}
</style>
