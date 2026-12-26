<script setup>
import { ref, computed } from 'vue';
import MedicaoItem from './components/MedicaoItem.vue';

// Estado: a lista de medições e os campos do formulário
const medicoes = ref([
  { id: 1, local: 'Mercado Central', dose: 0.12 },
  { id: 2, local: 'Escola', dose: 0.45 },
]);
const novoLocal = ref('');
const novaDose = ref('');
const erro = ref('');
let proximoId = 3;

// Valor calculado: atualiza-se sozinho quando a lista muda
const media = computed(() => {
  if (medicoes.value.length === 0) return 0;
  const soma = medicoes.value.reduce((total, m) => total + m.dose, 0);
  return soma / medicoes.value.length;
});

// Limites do monitor do contador Geiger
function classificar(dose) {
  if (dose <= 0.5) return 'Normal';
  if (dose <= 1.0) return 'Elevado';
  return 'Perigo';
}

function adicionar() {
  if (novoLocal.value.trim() === '') {
    erro.value = 'Indique o local.';
    return;
  }
  const dose = Number(novaDose.value.replace(',', '.'));
  if (novaDose.value.trim() === '' || Number.isNaN(dose) || dose < 0) {
    erro.value = 'A dose tem de ser um número igual ou superior a 0.';
    return;
  }

  medicoes.value.push({ id: proximoId++, local: novoLocal.value.trim(), dose });
  novoLocal.value = '';
  novaDose.value = '';
  erro.value = '';
}

function remover(id) {
  medicoes.value = medicoes.value.filter((m) => m.id !== id);
}
</script>

<template>
  <main>
    <h1>Medições</h1>

    <form @submit.prevent="adicionar">
      <input v-model="novoLocal" placeholder="Local" />
      <input v-model="novaDose" placeholder="Dose (µSv/h)" />
      <button type="submit">Adicionar</button>
      <p v-if="erro" class="erro">{{ erro }}</p>
    </form>

    <p v-if="medicoes.length === 0">Ainda não há medições.</p>

    <ul v-else>
      <MedicaoItem
        v-for="m in medicoes"
        :key="m.id"
        :local="m.local"
        :dose="m.dose"
        :nivel="classificar(m.dose)"
        @remover="remover(m.id)"
      />
    </ul>

    <p>Total: {{ medicoes.length }} · Média: {{ media.toFixed(2) }} µSv/h</p>
  </main>
</template>

<style>
body { font-family: system-ui, sans-serif; margin: 2rem; color: #1f2933; }
form { display: flex; gap: 0.5rem; flex-wrap: wrap; margin-bottom: 1rem; }
input { padding: 0.4rem; border: 1px solid #bcccdc; border-radius: 4px; }
button { padding: 0.4rem 0.7rem; border: none; border-radius: 4px; background: #1565c0; color: #fff; cursor: pointer; }
li button { margin-left: 0.5rem; background: #e4e7eb; color: #1f2933; }
li { margin-bottom: 0.4rem; }
.erro { color: #c62828; width: 100%; margin: 0; }
</style>
