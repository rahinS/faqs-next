<script setup lang="ts">
import FaqList from '~/components/FaqList.vue'
import type { Faq } from '~/types/faq'
import faqs from '~/assets/data/faqs.json'

const faqList = faqs as Faq[]
</script>

<template>
  <main class="p-8 space-y-8">
    <h1 class="text-3xl font-bold">🏠 Home Page</h1>

    <!-- Use FAQ component -->
    <FaqList :faqs="faqs" />
  </main>
</template>