<template>
    <a :href="`/stamp/${id}`">
        <div class="rounded-lg p-4 pb-0 flex flex-col gap-2 hover:bg-neutral-200 dark:hover:bg-neutral-800 cursor-pointer transition-colors duration-150">
            <img :src="imageUrl" alt="Stamp Image" class="rounded-lg object-cover aspect-square">
            <div class="flex flex-col justify-center text-center items-center">
                <p class="">{{ title }}</p>
                <p class="text-sm text-neutral-500 dark:text-neutral-400">{{ id }}</p>
            </div>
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