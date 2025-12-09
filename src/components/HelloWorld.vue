<script setup lang="ts">
import { ref } from "vue";

defineProps<{ msg: string }>();

const count = ref(0);
</script>

<template>
  <h1>{{ msg }}</h1>

  <div class="card">
    <button type="button" @click="count++">count is {{ count }}</button>
    <p>
      Edit
      <code>components/HelloWorld.vue</code> to test HMR
    </p>
  </div>

  <p>
    Check out
    <a href="https://vuejs.org/guide/quick-start.html#local" target="_blank"
      >create-vue</a
    >, the official Vue + Vite starter
  </p>
  <img
    src="data:image/webp;base64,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"
  />
  <p>
    Learn more about IDE Support for Vue in the
    <a
      href="https://vuejs.org/guide/scaling-up/tooling.html#ide-support"
      target="_blank"
      >Vue Docs Scaling up Guide</a
    >.
  </p>
  <p class="read-the-docs">Click on the Vite and Vue logos to learn more</p>
  <p>lore</p>
</template>

<style scoped>
.read-the-docs {
  color: #888;
}
</style>
