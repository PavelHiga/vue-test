<template>
  <div class="wrapper">
    <form @submit.prevent="downloadHtml" class="left-side">
      <input required type="text" v-model="title" placeholder="Название HTML страницы">
      <input required type="text" v-model="description" placeholder="Описание HTML страницы">
      <textarea required v-model="firstHeading" placeholder="Заголовок страницы" />
      <textarea required v-model="firstParagraph" placeholder="Первый абзац страницы" />
      <button type="submit" class="button">Скачать html</button>
    </form>
    <div class="right-side">
      <p>{{ title }}</p>
      <p>{{ description }}</p>
      <h1>{{ firstHeading }}</h1>
      <p>{{ firstParagraph }}</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { type Ref, ref } from "vue";

const title: Ref<string> = ref('Название HTML страницы')
const description: Ref<string> = ref('Описание HTML страницы')
const firstHeading: Ref<string> = ref('Заголовок страницы')
const firstParagraph: Ref<string> = ref('Первый абзац страницы')

function downloadHtml() {
  const htmlContent = `
  <html lang="ru">
    <head>
      <title>${title.value}</title>
      <meta name="description" content="${description.value}">
    </head>
    <body>
      <h1>${firstHeading.value}</h1>
      <p>${firstParagraph.value}</p>
    </body>
  </html>
  `

  const blob = new Blob([htmlContent], { type: 'text/html' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = 'page.html'
  a.click()
  URL.revokeObjectURL(url)
}
</script>

<style scoped>
.wrapper{
  display: flex;
  justify-content: space-between;
  gap: 3rem;
  align-items: flex-start;
  max-width: 1400px;
  margin: 0 auto;
  padding: 2rem;
}

.left-side{
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  flex: 1;
  max-width: 500px;
  background: rgba(255, 255, 255, 0.95);
  padding: 2rem;
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(10px);
}

.left-side input,
.left-side textarea {
  width: 100%;
  padding: 1rem;
  border: 2px solid #e0e0e0;
  border-radius: 12px;
  font-size: 1rem;
  font-family: inherit;
  background: white;
  color: #2c3e50;
}

.left-side input:focus,
.left-side textarea:focus {
  outline: none;
  border-color: #667eea;
}

.left-side textarea {
  min-height: 120px;
  resize: vertical;
}

.right-side{
  flex: 1;
  max-width: 600px;
  background: rgba(255, 255, 255, 0.95);
  padding: 3rem;
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(10px);
  text-align: left;
}

.right-side p {
  margin: 1rem 0;
  color: #555;
  font-size: 1.1rem;
  line-height: 1.6;
  padding: 0.5rem 0;
  border-bottom: 1px solid #f0f0f0;
}

.right-side p:last-of-type {
  border-bottom: none;
}

.right-side h1 {
  color: #667eea;
  margin: 1.5rem 0;
  font-size: 2.5em;
}

.button{
  display: block;
  margin-top: 1rem;
  width: 100%;
}
</style>
