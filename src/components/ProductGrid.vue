<template>
  <div class="grade">
    <slot />
  </div>
</template>

<style scoped>
.grade {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 300px));
  justify-content: center;
  gap: 18px;
  align-items: start;
}
</style>
