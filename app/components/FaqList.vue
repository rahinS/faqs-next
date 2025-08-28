<script setup lang="ts">
import type { Faq } from '~/types/faq'

const props = defineProps<{
  faqs: Faq[]
}>()

</script>

<template>
  <section class="space-y-4">
    <h2 class="text-2xl font-bold">❓ Frequently Asked Questions</h2>

    <div class="space-y-3">
      <UCard
        v-for="(faq, index) in props.faqs"
        :key="index"
        class="rounded-2xl shadow hover:shadow-lg transition"
      >
        <template #header>
          <h3 class="text-lg font-semibold">{{ faq.question }}</h3>
        </template>
        <p class="text-gray-600">{{ faq.answer }}</p>
      </UCard>
    </div>
  </section>
</template>