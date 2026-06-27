<script setup lang="ts">
withDefaults(defineProps<{
  id?: string
  rotate?: number
}>(), {
  id: '',
  rotate: 0,
})
</script>

<template>
  <div class="zettel zk-card" :style="{ '--rot': rotate + 'deg' }">
    <div v-if="id" class="zid">{{ id }}</div>
    <div class="zbody"><slot /></div>
  </div>
</template>

<style scoped>
/* .zettel/.zid/.zbody kommen aus dem globalen Stylesheet; hier nur die Drehung. */
.zk-card {
  transform: rotate(var(--rot));
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.zk-card:hover {
  transform: rotate(0deg) translateY(-3px);
  box-shadow: 0 1px 0 var(--paper-edge), 0 18px 36px -20px rgba(34, 30, 22, 0.6);
}
</style>
