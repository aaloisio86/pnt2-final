
<template>
  <div class="container">
    <h1>Conversor ARS → USD (Composition API)</h1>

    <section class="inputs">
      <div class="input-group">
        <label for="pesos">Monto en pesos (ARS):</label>
        <input id="pesos" type="number" v-model.number="pesos" min="0" step="0.01" />
      </div>

      <div class="input-group">
        <label for="usd">Cotización del dólar (USD vendedor oficial):</label>
        <input id="usd" type="number" v-model.number="dolar" :disabled="auto" min="0" step="0.01" />
      </div>

      <div class="checkbox-group">
        <input id="auto" type="checkbox" v-model="auto" />
        <label for="auto">Actualizar cotización automática (cada 2s)</label>
      </div>

      <div v-if="auto" class="update-info">
        <p>Última actualización: <strong>{{ lastUpdateStr }}</strong></p>
      </div>
    </section>

    <section class="result">
      <h2>Resultado</h2>
      <p class="value">{{ resultText }}</p>
    </section>

    <p class="answers">respuestas: 1:c 2:b 3:c 4:a 5:b</p>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onBeforeUnmount } from 'vue';
import axios from 'axios';

const pesos = ref(0);
const dolar = ref(0);
const auto = ref(false);
const timerId = ref(null);
const lastUpdate = ref(null);

const resultText = computed(() => {
  const rate = Number(dolar.value);
  const ars = Number(pesos.value);
  if (!rate || rate <= 0) return 'Ingrese una cotización válida (> 0).';
  if (ars < 0) return 'El monto en ARS no puede ser negativo.';
  const usd = ars / rate;
  return `${ars.toLocaleString('es-AR', { minimumFractionDigits: 2, maximumFractionDigits: 2 })} ARS = ${usd.toLocaleString('es-AR', { minimumFractionDigits: 2, maximumFractionDigits: 2 })} USD`;
});

const lastUpdateStr = computed(() => {
  if (!lastUpdate.value) return '—';
  return new Intl.DateTimeFormat('es-AR', {
    dateStyle: 'short',
    timeStyle: 'medium'
  }).format(lastUpdate.value);
});

async function fetchRate() {
  try {
    const url = 'https://api.bluelytics.com.ar/v2/latest';
    const { data } = await axios.get(url, { timeout: 8000 });
    const oficial = data.oficial || data.official || data['oficial'] || data['official'];
    let sell = null;
    if (oficial && typeof oficial === 'object') {
      const candidates = ['value_sell', 'venta', 'seller', 'sell', 'sell_price'];
      for (const k of candidates) {
        if (typeof oficial[k] === 'number') {
          sell = oficial[k];
          break;
        }
      }
    }
    if (typeof sell === 'number' && sell > 0) {
      dolar.value = sell;
      lastUpdate.value = new Date();
    } else {
      console.warn('No se pudo leer "oficial.value_sell" de la API.');
    }
  } catch (err) {
    console.error('Error al consultar la API de cotización:', err && err.message ? err.message : err);
  }
}

function startAuto() {
  fetchRate();
  timerId.value = setInterval(fetchRate, 2000);
}
function stopAuto() {
  if (timerId.value) {
    clearInterval(timerId.value);
    timerId.value = null;
  }
}

watch(auto, (enabled) => {
  if (enabled) startAuto();
  else stopAuto();
});

onMounted(() => {
  // auto comienza deshabilitado
});

onBeforeUnmount(() => {
  stopAuto();
});
</script>

<style scoped>
/* mismos estilos que la versión Options API */
.container { max-width: 680px; margin: 2rem auto; font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", "Liberation Sans", sans-serif; line-height: 1.5; color: #222; }
h1, h2 { margin: 0 0 1rem 0; }
.inputs { display: grid; grid-template-columns: 1fr; gap: 1rem; }
.input-group { display: grid; gap: 0.5rem; }
.input-group input[type="number"] { padding: 0.6rem 0.8rem; border: 1px solid #ccc; border-radius: 6px; font-size: 1rem; }
.checkbox-group { display: flex; align-items: center; gap: 0.5rem; }
.update-info { background: #f7f7f7; border: 1px solid #eee; padding: 0.6rem 0.8rem; border-radius: 6px; }
.result { margin-top: 1.5rem; }
.result .value { font-size: 1.25rem; font-weight: 600; }
.answers { margin-top: 2rem; font-style: italic; color: #666; }
</style>
``
