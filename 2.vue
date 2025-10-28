<template>
  <form @submit.prevent="handleSubmit">
    <div>
      <input type="text" id="username" v-model="username" placeholder="Введите ваше имя">
    </div>
    <button type="submit"> Отправить </button>
  </form>
</template>

<script setup>
import { ref } from 'vue'

const username = ref('')

const handleSubmit = () => {
  if (username.value.trim()) {
    alert(`Введенное имя: ${username.value}`)
  } else {
    alert('Пожалуйста, введите имя')
  }
}
</script>
