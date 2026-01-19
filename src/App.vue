<template>
  <TresCanvas window-size>
    <FirstExperience />
  </TresCanvas>
</template>

<script setup lang='ts'>
import { ref, reactive } from 'vue'

import { TresCanvas } from '@tresjs/core'
import FirstExperience from './components/FirstExperience.vue'
</script>
<style scoped></style>