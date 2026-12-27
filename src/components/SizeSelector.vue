<script setup>
defineProps({ tamanhos: { type: Array, required: true } }) // [{ id, nome }]
const selecionado = defineModel()
</script>

<template>
  <div class="tamanhos" role="group" aria-label="Tamanho">
    <button
      v-for="tamanho in tamanhos"
      :key="tamanho.id"
      type="button"
      :aria-pressed="tamanho.id === selecionado"
      @click="selecionado = tamanho.id"
    >
      {{ tamanho.nome }}
    </button>
  </div>
</template>

<style scoped>
.tamanhos { display: flex; flex-wrap: wrap; gap: 8px; }
button {
  min-width: 44px;
  min-height: 44px;
  padding: 0 12px;
  border: 1px solid var(--cor-primaria);
  border-radius: var(--raio);
  background: transparent;
  color: var(--cor-primaria);
  font: inherit;
  cursor: pointer;
}
button[aria-pressed='true'] { background: var(--cor-primaria); color: var(--cor-sobre-primaria); }
</style>
