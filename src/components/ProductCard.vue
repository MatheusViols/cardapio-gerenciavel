<script setup>
import { ref, computed } from 'vue'
import supabase from '../services/supabase.js'
import ImageCarousel from './ImageCarousel.vue'
import SizeSelector from './SizeSelector.vue'

const props = defineProps({
  nome: String,
  modelos: { type: Array, default: () => [] },
  produtos_tamanhos: { type: Array, required: true }, // só os tamanhos deste produto
})

const imagens = computed(() =>
  [...props.modelos]
    .sort((a, b) => a.ordem - b.ordem)
    .map((m) => supabase.storage.from('images').getPublicUrl(m.url).data.publicUrl),
)

const opcoes = computed(() =>
  [...props.produtos_tamanhos].sort((a, b) => a.tamanhos.ordem - b.tamanhos.ordem),
)

const escolhido = ref(opcoes.value[0].tamanhos.id)
const opcao = computed(
  () => opcoes.value.find((o) => o.tamanhos.id === escolhido.value) ?? opcoes.value[0],
)
const preco = computed(() =>
  Number(opcao.value.preco).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' }),
)
</script>

<template>
  <article class="card">
    <h3 class="nome">{{ nome }}</h3>
    <ImageCarousel v-if="imagens.length" :imagens="imagens" :alt="nome" />
    <div class="corpo">
      <SizeSelector v-model="escolhido" :tamanhos="opcoes.map((o) => o.tamanhos)" />
      <div class="escolha" aria-live="polite">
        <p class="detalhe">{{ opcao.descricao }}</p>
        <p class="preco">{{ preco }}</p>
      </div>
    </div>
  </article>
</template>

<style scoped src="../assets/card.css"></style>
<style scoped>
.nome { margin: 0; padding: 12px; font-family: var(--fonte-texto); font-size: 1.3rem; }
.escolha { display: flex; flex: 1; flex-direction: column; min-height: 6rem; }
</style>
