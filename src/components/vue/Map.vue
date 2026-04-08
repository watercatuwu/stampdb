<template>
    <div id="map"></div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue';
import L from "leaflet";
import "leaflet/dist/leaflet.css";


const props = defineProps<{
    latitude: Number,
    longitude: Number,
    scale: Number
}>();

onMounted(()=>{
    console.log(props.latitude, props.longitude)

    let map = L.map("map").setView(
        [props.latitude, props.longitude],
        props.scale,
    );

    
    let tileLayer: L.TileLayer;

    const savedStyle = localStorage.getItem("mapStyle");
    if (savedStyle) {
        const style = JSON.parse(savedStyle);
        tileLayer = L.tileLayer(style.url, {
            maxZoom: 19,
            attribution: style.copyright,
        }).addTo(map);
    } else {
        tileLayer = L.tileLayer(
            "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",
            {
                maxZoom: 19,
                attribution:
                    '&copy; <a href="http://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
            },
        ).addTo(map);
    }

    L.marker([props.latitude, props.longitude]).addTo(map)
})
</script>