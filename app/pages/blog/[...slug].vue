<template>
  <article class="prose dark:prose-invert">
    <ContentRenderer v-if="page" :value="page" />
    <div v-else>Page not found</div>
  </article>
</template>

<script setup>
const route = useRoute();
const slug = Array.isArray(route.params.slug)
  ? route.params.slug.join("/")
  : route.params.slug;

const { data: page } = await useAsyncData(() =>
  queryCollection("content").path(`/blog/${slug}`).first()
);

useSeoMeta({
  title: page.value.title,
  description: page.value.description,
  ogTitle: page.value.title,
  ogDescription: page.value.description,
});
</script>
