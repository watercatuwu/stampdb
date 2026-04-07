<template>
    <a href="/collection/1">
        <div class="rounded-lg p-4 flex flex-col gap-2 bg-white dark:bg-neutral-900 border border-neutral-300 dark:border-neutral-700 hover:bg-neutral-100 dark:hover:bg-neutral-800 cursor-pointer transition-colors duration-150">
            <img src="/ogu.jpg" alt="Collection Image" class="rounded-lg object-cover aspect-square">
            <h1 class="text-xl font-medium">集章本</h1>
            <p class="text-sm">
                簡介簡介簡介
            </p>
            <p class="text-sm text-neutral-500 dark:text-neutral-400 flex items-center gap-1">
                Last updated: {{ new Date().toLocaleDateString() }}
            </p>
        </div>
    </a>
</template>

<script setup lang="ts">
const props = defineProps<{
    id: number;
    title: string;
    description: string;
    imageUrl: string;
}>();
</script>