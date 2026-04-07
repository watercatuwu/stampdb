<template>
    <div class="flex items-center space-x-2">
        <input v-model="searchQuery" type="text" class="input h-10" placeholder="Search..." />
        <button type="button" class="btn-lg">
            <span class="iconify-inline" data-icon="pixelarticons:add-box-multiple"></span>
            新建集章本
        </button>
        <div role="group" class="button-group">
            <button type="button" class="btn-lg-icon-outline" data-tooltip="網格排列" data-side="bottom" data-align="end">
                <span class="iconify-inline" data-icon="material-symbols:grid-view-outline"></span>
            </button>
            <button type="button" class="btn-lg-icon-outline" data-tooltip="列表排列" data-side="bottom" data-align="end" disabled>
                <span class="iconify-inline" data-icon="material-symbols:menu"></span>
            </button>
            <Filterpopover />
        </div>
    </div>
    <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-4">
        <Collection v-for="i in 8" :key="i" />
    </div>

    <!--
    <table class="table overflow-x-auto w-full">
        <thead>
            <tr class="border-b border-neutral-300 dark:border-neutral-700">
                <th>Date</th>
                <th>Name</th>
                <th>Last Updated</th>
            </tr>
        </thead>
        <tbody>
            <tr v-for="i in 8" :key="i" class="border-b border-neutral-300 dark:border-neutral-700">
                <td>{{ new Date().toLocaleDateString() }}</td>
                <td>集章本 {{ i }}</td>
                <td>{{ new Date().toLocaleDateString() }}</td>
            </tr>
        </tbody>
    </table>
    -->
</template>

<script setup lang="ts">
import Filterpopover from './FilterPopover.vue';
import Collection from './Collection.vue';
import { ref, watch, onMounted } from 'vue';

const searchQuery = ref("");

onMounted(() => {
    const url = new URL(window.location.href);
    searchQuery.value = url.searchParams.get("search") || "";
});

watch(searchQuery, (newValue) => {
    const url = new URL(window.location.href);
    if (newValue) {
        url.searchParams.set('search', newValue);
    } else {
        url.searchParams.delete('search');
    }
    history.replaceState({}, "", url);
});

// 監聽瀏覽器翻頁
window.addEventListener("popstate", () => {
    const url = new URL(window.location.href);
    searchQuery.value = url.searchParams.get("search") || "";
});
</script>