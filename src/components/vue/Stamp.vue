<template>
    <a href="/stamp/1">
        <div class="rounded-lg p-4 pb-0 flex flex-col gap-2 hover:bg-neutral-200 dark:hover:bg-neutral-800 cursor-pointer transition-colors duration-150">
            <img :src="imageUrl" alt="Stamp Image" class="rounded-lg object-cover aspect-square">
            <h1 class="font-medium flex justify-center items-center">{{ title }}</h1>
        </div>
    </a>
</template>

<script setup lang="ts">
const props = defineProps<{
    id: string;
    title: string;
    imageUrl: string;
}>();
</script>