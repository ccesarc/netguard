<script setup lang="ts">
import { computed } from 'vue'
import type { RedeListada } from '../api/tipos'

const props = defineProps<{
  faixa: string
  redes: RedeListada[]
  canalAtual: number
  destaque: string | null
}>()
defineEmits<{ destacar: [chave: string | null]; fixar: [chave: string] }>()

const cinco = computed(() => props.faixa === '5 GHz')

// Eixo na escala dos canais (5 MHz). No 5 GHz, os trechos sem canal são encurtados.
const FOLGA = 4
const trechos = computed(() => (cinco.value ? [[34, 66], [98, 146], [147, 167]] : [[-1, 15]]))
const total = computed(() => trechos.value.reduce((s, [de, ate]) => s + ate - de, 0) + (trechos.value.length - 1) * FOLGA)

function posicao(canal: number) {
  let base = 0
  for (const [de, ate] of trechos.value) {
    if (canal <= ate) return ((base + Math.max(canal, de) - de) / total.value) * 1000
    base += ate - de + FOLGA
  }
  return 1000
}

const canais = computed(() => {
  const lista = cinco.value
    ? [36, 40, 44, 48, 52, 56, 60, 64, 100, 104, 108, 112, 116, 120, 124, 128, 132, 136, 140, 144, 149, 153, 157, 161, 165]
    : [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13]
  // No celular só cabem os principais; um deles sai se ficar colado no teu canal.
  const principais = cinco.value ? [36, 52, 100, 116, 132, 149, 165] : lista
  const cabe = (canal: number) => !cinco.value || Math.abs(canal - props.canalAtual) > 8
  return lista.map((canal) => ({
    canal,
    x: posicao(canal),
    menor: canal !== props.canalAtual && !(principais.includes(canal) && cabe(canal)),
    atual: canal === props.canalAtual,
  }))
})

const dfs = computed(() => (cinco.value ? [[50, 66], [98, 146]] : []))

// Altura = sinal. Os fortes vão primeiro para os fracos ficarem por cima e dar para apontá-los.
const arcos = computed(() =>
  [...props.redes]
    .sort((a, b) => b.sinal_medio - a.sinal_medio)
    .map((r) => {
      const x0 = posicao(r.canal_de)
      const x1 = posicao(r.canal_ate)
      const curva = (x1 - x0) * 0.12
      const altura = Math.max(r.sinal_medio, 4) * 0.96
      // Numa cúbica com os dois controles na mesma altura, o pico fica a 3/4 deles.
      const controle = 100 - altura / 0.75
      return {
        r,
        d: `M${x0} 100C${x0 + curva} ${controle} ${x1 - curva} ${controle} ${x1} 100Z`,
        tua: r.propria || r.conectada,
        rotuloX: (x0 + x1) / 20,
        rotuloY: altura,
      }
    }),
)

const tua = computed(() => arcos.value.find((a) => a.tua))
const lida = computed(() => props.redes.find((r) => r.chave === props.destaque))
const titulo = (r: RedeListada) => `${r.ssid || 'rede oculta'}: ${r.sinal_medio}%, canal ${r.canal}${r.largura_mhz ? `, ${r.largura_mhz} MHz` : ''}`
</script>

<template>
  <div class="grafico-canais">
    <div class="area" role="img" :aria-label="`Redes em ${faixa}: cada arco é uma rede, a altura é o sinal e a largura são os canais que ela ocupa. A tabela abaixo traz os mesmos dados.`">
      <div v-for="[de, ate] in dfs" :key="de" class="dfs" :style="{ left: `${posicao(de) / 10}%`, width: `${(posicao(ate) - posicao(de)) / 10}%` }"></div>
      <div class="grade" style="bottom: 57.6%"><span>60%</span></div>
      <div class="grade" style="bottom: 38.4%"><span>40%</span></div>
      <svg viewBox="0 0 1000 100" preserveAspectRatio="none" aria-hidden="true">
        <path
          v-for="a in arcos"
          :key="a.r.chave"
          class="arco"
          :class="{ tua: a.tua, ativo: a.r.chave === destaque, apagado: destaque && a.r.chave !== destaque }"
          :d="a.d"
          @mouseenter="$emit('destacar', a.r.chave)"
          @mouseleave="$emit('destacar', null)"
          @click="$emit('fixar', a.r.chave)"
        >
          <title>{{ titulo(a.r) }}</title>
        </path>
      </svg>
      <span v-if="tua" class="rotulo-tua" :style="{ left: `${tua.rotuloX}%`, bottom: `${tua.rotuloY}%` }">tua rede</span>
    </div>
    <div class="eixo" aria-hidden="true">
      <span
        v-for="c in canais"
        :key="c.canal"
        class="canal"
        :class="{ menor: c.menor, atual: c.atual }"
        :style="{ left: `${c.x / 10}%` }"
      >{{ c.canal }}</span>
    </div>
    <p class="leitura" aria-live="polite">
      <template v-if="lida">
        <strong>{{ lida.ssid || 'rede oculta' }}</strong>
        · {{ lida.sinal_medio }}% · canal {{ lida.canal }}{{ lida.largura_mhz ? ` · ${lida.largura_mhz} MHz` : '' }}
      </template>
      <span v-else class="suave">Passe o mouse ou toque num arco para ver a rede.</span>
    </p>
    <p class="legenda suave">
      <span class="item"><span class="amostra tua" aria-hidden="true"></span> tua rede</span>
      <span class="item"><span class="amostra" aria-hidden="true"></span> vizinhos</span>
      <span v-if="cinco" class="item"><span class="amostra faixa-dfs" aria-hidden="true"></span> DFS (divide com radar)</span>
      <span>Altura = sinal · largura = canais que a rede ocupa · arcos que se cruzam disputam o ar.</span>
    </p>
  </div>
</template>

<style scoped>
.area {
  position: relative;
  height: 11rem;
  margin-top: 0.25rem;
  border-bottom: 1px solid var(--texto-suave);
}
svg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
}
.dfs {
  position: absolute;
  top: 0;
  bottom: 0;
  background: var(--superficie-2);
}
.grade {
  position: absolute;
  left: 0;
  right: 0;
  border-top: 1px dashed var(--borda);
}
.grade span {
  position: absolute;
  right: 0;
  bottom: 1px;
  font-size: 0.68rem;
  color: var(--texto-suave);
}
.arco {
  fill: color-mix(in srgb, var(--serie-1) 8%, transparent);
  stroke: var(--serie-1);
  stroke-width: 1.5px;
  vector-effect: non-scaling-stroke;
  cursor: pointer;
  transition: opacity 0.12s;
}
.arco.tua {
  fill: color-mix(in srgb, var(--serie-2) 18%, transparent);
  stroke: var(--serie-2);
  stroke-width: 2.5px;
}
.arco.ativo {
  fill: color-mix(in srgb, var(--serie-1) 28%, transparent);
  stroke-width: 3px;
}
.arco.tua.ativo {
  fill: color-mix(in srgb, var(--serie-2) 32%, transparent);
}
.arco.apagado {
  opacity: 0.22;
}
.rotulo-tua {
  position: absolute;
  transform: translateX(-50%);
  padding-bottom: 1px;
  font-size: 0.72rem;
  font-weight: 600;
  white-space: nowrap;
  pointer-events: none;
}
.eixo {
  position: relative;
  height: 1.2rem;
  margin-bottom: 0.3rem;
}
.canal {
  position: absolute;
  top: 2px;
  transform: translateX(-50%);
  font-size: 0.68rem;
  color: var(--texto-suave);
  font-variant-numeric: tabular-nums;
}
.canal.atual {
  color: var(--texto);
  font-weight: 700;
}
.leitura {
  margin: 0;
  min-height: 1.4em;
  font-size: 0.85rem;
  overflow-wrap: anywhere;
}
.legenda {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.2rem 0.8rem;
  margin: 0.2rem 0 0;
  font-size: 0.78rem;
}
.item {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
}
.amostra {
  width: 0.9rem;
  height: 0.6rem;
  border: 1.5px solid var(--serie-1);
  border-bottom: 0;
  border-radius: 0.5rem 0.5rem 0 0;
  background: color-mix(in srgb, var(--serie-1) 8%, transparent);
}
.amostra.tua {
  border-color: var(--serie-2);
  background: color-mix(in srgb, var(--serie-2) 18%, transparent);
}
.amostra.faixa-dfs {
  border: 1px solid var(--borda);
  border-radius: 2px;
  background: var(--superficie-2);
}
@media (max-width: 640px) {
  .canal.menor {
    display: none;
  }
}
</style>
