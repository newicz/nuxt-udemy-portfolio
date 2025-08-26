<template>
  <div>Hello from new component.</div>
</template>

<script setup>
useSeoMeta({
  title: "Main page",
  description: "This is main page",
  ogTitle: "Main page",
  ogDescription: "This is main page",
});

useHead({
  htmlAttrs: {
    lang: "en",
  },
  link: [
    {
      rel: "icon",
      type: "image/png",
      href: "/favicon.png",
    },
  ],
});
</script>
