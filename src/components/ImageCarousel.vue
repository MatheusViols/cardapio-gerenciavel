<script setup>
import { ref } from 'vue'

const props = defineProps({
  imagens: { type: Array, required: true }, // URLs
  alt: String,
})

const trilho = ref(null)
const atual = ref(0)

const aoRolar = () => {
  atual.value = Math.round(trilho.value.scrollLeft / trilho.value.clientWidth)
}
const irPara = (i) =>
  trilho.value.scrollTo({ left: i * trilho.value.clientWidth, behavior: 'smooth' })
</script>

<template>
  <div class="carrossel">
    <div ref="trilho" class="trilho" @scroll.passive="aoRolar">
      <img v-for="(url, i) in imagens" :key="url" :src="url" :alt="`${alt}, foto ${i + 1}`" loading="lazy" />
    </div>

    <template v-if="imagens.length > 1">
      <button type="button" class="seta anterior" aria-label="Foto anterior" :disabled="atual === 0" @click="irPara(atual - 1)">‹</button>
      <button type="button" class="seta proxima" aria-label="Próxima foto" :disabled="atual === imagens.length - 1" @click="irPara(atual + 1)">›</button>
      <div class="pontos" aria-hidden="true">
        <span v-for="(url, i) in imagens" :key="url" :class="{ ativo: i === atual }" />
      </div>
    </template>
  </div>
</template>

<style scoped>
.carrossel { position: relative; }
.trilho {
  display: flex;
  aspect-ratio: 1 / 1;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  scrollbar-width: none;
  background: var(--cor-fundo);
}
.trilho img { flex: 0 0 100%; width: 100%; height: 100%; object-fit: contain; scroll-snap-align: start; }
.seta {
  position: absolute;
  top: calc(50% - 22px);
  width: 44px;
  height: 44px;
  border: 0;
  border-radius: 50%;
  background: var(--cor-superficie);
  color: var(--cor-primaria);
  font-size: 1.5rem;
  cursor: pointer;
}
.seta:disabled { visibility: hidden; }
.anterior { left: 8px; }
.proxima { right: 8px; }
.pontos { position: absolute; bottom: 8px; left: 0; right: 0; display: flex; justify-content: center; gap: 6px; }
.pontos span { width: 8px; height: 8px; border-radius: 50%; background: var(--cor-superficie); opacity: .6; }
.pontos .ativo { opacity: 1; background: var(--cor-primaria); }
@media (hover: none) { .seta { display: none; } } /* no toque, basta deslizar */
</style>
