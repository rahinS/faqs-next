<script setup lang="ts">
import faqs from '~/assets/data/faqs.json'
import type { Faq } from '~/types/faq'

const faqList = faqs as Faq[]
</script>

<template>
  <section class="p-8 space-y-6">
    <div class="grid gap-4 md:grid-cols-2 lg:grid-cols-1">
      <UCard
        v-for="faq in faqList"
        :key="faq.question"
        class="rounded-2xl shadow-md hover:shadow-lg transition"
      >
        <template #header>
          <h2 class="text-lg font-semibold">{{ faq.question }}</h2>
        </template>

        <p class="text-gray-600">
          Level: <span class="font-medium">{{ faq.answer }}</span>
        </p>
      </UCard>
    </div>
  </section>
</template>