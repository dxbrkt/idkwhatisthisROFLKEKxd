
<template><div ref="el" class="star">✦</div></template>
<script setup>
import {ref,onMounted} from 'vue'
const el=ref()
onMounted(()=>window.addEventListener('mousemove',e=>{
el.value.style.transform=`translate(${e.clientX}px,${e.clientY}px) translate(-50%,-50%)`
}))
</script>
