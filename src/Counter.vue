<template>
  <div>
    <h2>Cookies: {{ count }}</h2>
    <button @click="resetCookies">Reset cookies</button>
  </div>
</template>

<script>
export default {
  props: ["count"],
  methods: {
    resetCookies() {
      this.$emit("reset");
    }
  }
};
</script>

<style scoped>
button {
  margin-top: 10px;
  padding: 8px 12px;
  background: #f44336;
  color: white;
  border: none;
  cursor: pointer;
  border-radius: 4px;
}
</style>
