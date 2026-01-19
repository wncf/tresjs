<template>
    <!-- 相机 -->
    <TresPerspectiveCamera :position="[7, 7, 7]" :look-at="[0, 0, 0]" />

    <TresMesh ref="donutRef" :position="[0, 2, 0]">
        <TresTorusGeometry :args="[1, 0.4, 16, 32]" />
        <TresMeshBasicMaterial color="#ff6b35" />
    </TresMesh>
    <Stars />
    <OrbitControls />
    <!-- 辅助轴 -->
    <TresAxesHelper />
    <Grid :args="[200, 200]" cell-color="#82dbc5" :cell-size="1" :cell-thickness="0.5" section-color="#fbb03b"
        :section-size="16" :section-thickness="1.3" :infinite-grid="true" :fade-from="0" :fade-distance="100" />


</template>

<script setup lang='ts'>
import { ref, reactive } from 'vue'
import { useLoop } from '@tresjs/core'
import { OrbitControls, Stars, Grid } from '@tresjs/cientos'
const donutRef = ref()
const { onBeforeRender } = useLoop()
onBeforeRender(({ elapsed }) => {
    if (donutRef.value) {
        // Rotate the donut on both X and Y axes
        donutRef.value.rotation.x = elapsed * 0.5
        donutRef.value.rotation.y = elapsed * 0.3
    }
})
</script>
<style scoped></style>