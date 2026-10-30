<script setup lang="ts">
import { computed, onBeforeUnmount, ref, watch } from 'vue'
import { ErroApi, pedir } from '../api/cliente'
import type { FaixaWifi, RedeListada, Vizinhanca } from '../api/tipos'
import { usePeriodico } from '../composables/usePeriodico'
import { useSessaoExpirada } from '../composables/useSessaoExpirada'
import { haQuantoTempo } from '../formatar'
import CartaoIndicador from './CartaoIndicador.vue'
import GraficoCanais from './GraficoCanais.vue'
import Indisponivel from './Indisponivel.vue'
import Carregando from './Carregando.vue'
import SeloEstado from './SeloEstado.vue'

const { dados, atualizar } = usePeriodico(() => pedir<Vizinhanca>('GET', '/wifi/vizinhanca'), 60_000, useSessaoExpirada())
const aviso = ref<string | null>(null)
const verTodas = ref(false)
const limite = 12

const viz = computed(() => (dados.value?.disponivel ? dados.value.vizinhanca : null))
const faixas = computed<FaixaWifi[]>(() => (viz.value ? [viz.value.faixa_5, viz.value.faixa_24] : []))
// Vistas nas últimas buscas (servidor novo); senão, só as da última busca.
const vistas = computed(() =>
  viz.value?.vistas ?? (viz.value?.redes ?? []).map((r) => ({ ...r, sinal_medio: r.sinal, vezes: 1, buscas: 1 })),
)
const nivel = (s: number) => (s >= 60 ? 'forte' : s >= 40 ? 'média' : 'fraca')

// Mesmo nome e canal pode ser mais de um rádio (o BSSID não sai da API): numera.
const listadas = computed<RedeListada[]>(() => {
  const vistos = new Map<string, number>()
  return vistas.value.map((r) => {
    const base = `${r.ssid}-${r.canal}-${r.freq_mhz}`
    const n = vistos.get(base) ?? 0
    vistos.set(base, n + 1)
    return { ...r, chave: `${base}-${n}` }
  })
})

const nomeFaixa = (r: RedeListada) => (r.freq_mhz < 3000 ? '2,4 GHz' : '5 GHz')
const protecao = (r: RedeListada) => (r.seguranca && r.seguranca !== '--' ? r.seguranca : 'aberta')
const protecaoFraca = (r: RedeListada) => /^(WPA1|WEP|aberta)$/.test(protecao(r))

type Coluna = 'nome' | 'sinal' | 'faixa' | 'canal' | 'largura' | 'protecao' | 'ouvida'
const colunas: { id: Coluna; rotulo: string; texto?: boolean; opcional?: boolean }[] = [
  { id: 'nome', rotulo: 'Rede', texto: true },
  { id: 'sinal', rotulo: 'Sinal' },
  { id: 'faixa', rotulo: 'Faixa', texto: true },
  { id: 'canal', rotulo: 'Canal', texto: true },
  { id: 'largura', rotulo: 'Largura', opcional: true },
  { id: 'protecao', rotulo: 'Proteção', texto: true, opcional: true },
  { id: 'ouvida', rotulo: 'Ouvida', opcional: true },
]
const valores: Record<Coluna, (r: RedeListada) => string | number> = {
  nome: (r) => r.ssid || 'rede oculta',
  sinal: (r) => r.sinal_medio,
  faixa: nomeFaixa,
  canal: (r) => r.canal,
  largura: (r) => r.largura_mhz,
  protecao,
  ouvida: (r) => r.vezes,
}
const ordem = ref<{ coluna: Coluna; subindo: boolean }>({ coluna: 'sinal', subindo: false })

function ordenarPor(c: (typeof colunas)[number]) {
  ordem.value =
    ordem.value.coluna === c.id ? { coluna: c.id, subindo: !ordem.value.subindo } : { coluna: c.id, subindo: !!c.texto }
}

// Tuas redes sempre em cima, em qualquer ordem.
const ordenadas = computed(() => {
  const { coluna, subindo } = ordem.value
  const valor = valores[coluna]
  return [...listadas.value].sort((a, b) => {
    const tua = Number(b.propria || b.conectada) - Number(a.propria || a.conectada)
    if (tua) return tua
    const va = valor(a)
    const vb = valor(b)
    const dif = typeof va === 'number' && typeof vb === 'number' ? va - vb : String(va).localeCompare(String(vb), 'pt-BR')
    return subindo ? dif : -dif
  })
})
const vistasMostradas = computed(() => (verTodas.value ? ordenadas.value : ordenadas.value.slice(0, limite)))
const redesDaFaixa = (f: FaixaWifi) => listadas.value.filter((r) => nomeFaixa(r) === f.nome)

// Destaque compartilhado entre os arcos e a tabela: apontar mostra, clicar ou tocar fixa.
const apontada = ref<string | null>(null)
const fixada = ref<string | null>(null)
const destaque = computed(() => apontada.value ?? fixada.value)

function fixar(chave: string) {
  fixada.value = fixada.value === chave ? null : chave
  if (ordenadas.value.findIndex((r) => r.chave === chave) >= limite) verTodas.value = true
}

// A busca leva ~7 s; a barra anda pelo tempo desde o início (o nmcli não informa progresso).
const agoraMs = ref(Date.now())
const pctBusca = computed(() => {
  const d = dados.value?.buscando_desde
  if (!d) return 5
  return Math.min(95, Math.round(((agoraMs.value - new Date(d).getTime()) / 7000) * 100))
})
let relogio: ReturnType<typeof setInterval> | undefined
watch(
  () => dados.value?.buscando,
  (b) => {
    clearInterval(relogio)
    if (b)
      relogio = setInterval(() => {
        agoraMs.value = Date.now()
        atualizar()
      }, 1000)
  },
)
onBeforeUnmount(() => clearInterval(relogio))

async function buscar() {
  aviso.value = null
  try {
    await pedir('POST', '/wifi/vizinhanca/buscar')
    await atualizar()
  } catch (e) {
    aviso.value = e instanceof ErroApi ? e.message : 'Não deu para buscar agora.'
  }
}

// Disputa usa as cores de estado do painel (com o texto ao lado, nunca só a cor).
const tomDisputa = { pouca: 'ok', média: 'alerta', muita: 'erro' } as const
</script>

<template>
  <CartaoIndicador titulo="Wi-Fi da vizinhança e melhor canal">
    <template #selo>
      <button class="botao" type="button" :disabled="!dados || dados.buscando" @click="buscar">
        {{ dados?.buscando ? 'Buscando…' : 'Buscar agora' }}
      </button>
    </template>

    <div v-if="dados?.buscando" class="ouvindo" aria-live="polite">
      <span class="suave">Ouvindo as redes por perto…</span>
      <div class="barra-busca"><span :style="{ width: `${pctBusca}%` }"></span></div>
    </div>
    <Carregando v-if="!dados" />
    <Indisponivel v-else-if="!dados.disponivel" :motivo="dados.motivo" />
    <template v-else-if="viz">
      <p v-if="aviso" class="aviso" role="status">{{ aviso }}</p>
      <p class="suave linha-topo">
        {{ vistas.length }} redes por perto · última busca {{ haQuantoTempo(viz.em) }} ({{ viz.redes.length }} ouvidas nela) ·
        {{ viz.buscas > 1 ? `recomendação pela média das últimas ${viz.buscas} buscas` : 'primeira busca: a recomendação firma com as próximas' }}
      </p>

      <div class="faixas">
        <section v-for="f in faixas" :key="f.nome" class="faixa" :aria-label="`Faixa ${f.nome}`">
          <header>
            <h3>{{ f.nome }}</h3>
            <SeloEstado v-if="f.canal_atual" :tom="f.mudar ? 'alerta' : 'ok'" :texto="f.mudar ? `Vale trocar para o ${f.recomendado}` : 'Canal bom'" />
          </header>
          <p v-if="f.tua_rede" class="tua">
            <strong>{{ f.tua_rede }}</strong> no canal <strong>{{ f.canal_atual }}</strong>
            <span class="suave"> · {{ f.vizinhos }} vizinho{{ f.vizinhos === 1 ? '' : 's' }} nesta faixa</span>
          </p>
          <p class="texto">{{ f.texto }}</p>

          <GraficoCanais
            :faixa="f.nome"
            :redes="redesDaFaixa(f)"
            :canal-atual="f.canal_atual"
            :destaque="destaque"
            @destacar="apontada = $event"
            @fixar="fixar"
          />

          <details class="detalhes-comparacao">
            <summary>Comparando os canais</summary>
            <ol class="comparacao">
              <li v-for="c in f.comparacao" :key="c.rotulo" :class="{ melhor: c.melhor }">
                <span class="cand-topo">
                  <strong>{{ c.rotulo }}</strong>
                  <span class="disputa" :class="tomDisputa[c.disputa]">{{ c.disputa }} disputa</span>
                  <span v-if="c.atual" class="marca">teu atual</span>
                  <span v-if="c.melhor" class="marca melhor-marca">melhor</span>
                </span>
                <ul v-if="c.redes.length" class="vizinhos">
                  <li v-for="r in c.redes" :key="`${r.nome}-${r.canal}`">
                    <span class="medidor" :title="`sinal ${r.sinal}%`"><span :class="r.nivel" :style="{ width: `${r.sinal}%` }"></span></span>
                    <span class="viz-nome">{{ r.nome }}</span>
                    <span class="viz-sinal">{{ r.sinal }}% · {{ r.nivel }}</span>
                  </li>
                </ul>
                <span v-else class="motivo suave">livre de vizinhos</span>
                <span v-if="c.perto.length" class="motivo suave">
                  + {{ c.perto.length }} em {{ c.perto.length === 1 ? 'canal vizinho que se sobrepõe' : 'canais vizinhos que se sobrepõem' }}
                  ({{ c.perto.length > 3 ? 'os mais fortes: ' : '' }}{{ c.perto.slice(0, 3).map((r) => `${r.nome} ${r.sinal}%`).join(', ') }})
                </span>
              </li>
            </ol>
          </details>
        </section>
      </div>

      <h3 class="titulo-lista">Redes por perto <span class="suave">· {{ vistas.length }} nas últimas {{ viz.buscas }} busca{{ viz.buscas === 1 ? '' : 's' }}</span></h3>
      <div class="tabela-rolagem">
        <table class="redes">
          <thead>
            <tr>
              <th
                v-for="c in colunas"
                :key="c.id"
                scope="col"
                :class="[`col-${c.id}`, { opcional: c.opcional }]"
                :aria-sort="ordem.coluna === c.id ? (ordem.subindo ? 'ascending' : 'descending') : 'none'"
              >
                <button type="button" class="ordenar" @click="ordenarPor(c)">
                  {{ c.rotulo }}<span v-if="ordem.coluna === c.id" class="seta" aria-hidden="true">{{ ordem.subindo ? '↑' : '↓' }}</span>
                </button>
              </th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="r in vistasMostradas"
              :key="r.chave"
              tabindex="0"
              :class="{ tua: r.propria || r.conectada, ativa: r.chave === destaque }"
              @mouseenter="apontada = r.chave"
              @mouseleave="apontada = null"
              @focusin="apontada = r.chave"
              @focusout="apontada = null"
              @click="fixar(r.chave)"
              @keydown.enter="fixar(r.chave)"
            >
              <td class="col-nome">
                <span class="rede-nome">
                  {{ r.ssid || 'rede oculta' }}
                  <SeloEstado v-if="r.propria || r.conectada" tom="ok" texto="tua" />
                </span>
              </td>
              <td class="col-sinal">
                <span class="sinal">
                  <span class="medidor"><span :class="nivel(r.sinal_medio)" :style="{ width: `${r.sinal_medio}%` }"></span></span>
                  <span>{{ r.sinal_medio }}% <span class="suave">{{ nivel(r.sinal_medio) }}</span></span>
                </span>
              </td>
              <td class="col-faixa">{{ nomeFaixa(r) }}</td>
              <td class="col-canal">{{ r.canal }}</td>
              <td class="col-largura opcional">{{ r.largura_mhz ? `${r.largura_mhz} MHz` : '—' }}</td>
              <td class="col-protecao opcional" :class="{ 'fraca-txt': protecaoFraca(r) }">{{ protecao(r) }}</td>
              <td class="col-ouvida opcional" title="Em quantas das últimas buscas esta rede foi ouvida">{{ r.vezes }}/{{ r.buscas }}</td>
            </tr>
          </tbody>
        </table>
      </div>
      <button v-if="vistas.length > limite" class="botao ver" type="button" @click="verTodas = !verTodas">
        {{ verTodas ? 'Mostrar menos' : `Ver todas as ${vistas.length}` }}
      </button>
      <p class="suave legenda-lista">
        Sinal = média das vezes em que a rede foi ouvida · “3/6” = ouvida em 3 das últimas 6 buscas (rede fraca ou
        longe às vezes não é ouvida). <span class="fraca-txt">WPA1</span> = proteção antiga,
        <span class="fraca-txt">aberta</span> = sem senha. Clique no título de uma coluna para ordenar.
      </p>
    </template>

    <template #rodape>
      Como compara: rede forte atrapalha muito mais que rede fraca, então um canal com várias redes fracas
      pode ser melhor que um com uma só forte. É uma estimativa: dá para ver o quão forte cada vizinho chega,
      mas não o quanto ele usa a internet.
      Nome, canal, largura e sinal são anunciados por todo roteador; nada além disso é lido. Busca a cada
      30 min (pausa o Wi-Fi deste PC por ~1 s). A comparação do 5 GHz usa blocos de 80 MHz. No 2,4 GHz,
      o lado de uma rede de 40 MHz é suposto. Trocar o canal é no painel do roteador.
    </template>
  </CartaoIndicador>
</template>

<style scoped>
.ouvindo {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  margin-bottom: 0.75rem;
  font-size: 0.88rem;
}
.barra-busca {
  height: 0.45rem;
  border-radius: 999px;
  background: var(--superficie-2);
  overflow: hidden;
}
.barra-busca span {
  display: block;
  height: 100%;
  background: var(--primaria);
  transition: width 0.9s linear;
}
.aviso {
  margin: 0 0 0.5rem;
  color: var(--primaria);
  font-weight: 500;
}
.linha-topo {
  margin: 0 0 0.75rem;
  font-size: 0.85rem;
}
.faixas {
  display: flex;
  flex-direction: column;
  gap: 1.75rem;
}
.faixa header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.5rem;
  flex-wrap: wrap;
}
h3 {
  font-size: 1rem;
}
.tua {
  margin: 0.4rem 0 0;
  font-size: 0.9rem;
  overflow-wrap: anywhere;
}
.texto {
  margin: 0.3rem 0 0.75rem;
  font-size: 0.9rem;
}
.detalhes-comparacao {
  margin-top: 0.6rem;
}
.detalhes-comparacao summary {
  cursor: pointer;
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--texto-suave);
}
.detalhes-comparacao[open] summary {
  margin-bottom: 0.4rem;
}
.ver {
  margin-top: 0.6rem;
}
.titulo-lista {
  margin-top: 1.25rem;
  font-size: 0.95rem;
}
.titulo-lista .suave {
  font-weight: 400;
  font-size: 0.85rem;
}
.tabela-rolagem {
  margin-top: 0.5rem;
  overflow-x: auto;
}
.redes {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.88rem;
}
.redes th {
  padding: 0;
  border-bottom: 1px solid var(--texto-suave);
  text-align: left;
  white-space: nowrap;
}
.ordenar {
  padding: 0.3rem 0.6rem 0.3rem 0;
  border: 0;
  background: none;
  color: var(--texto-suave);
  font: inherit;
  font-size: 0.8rem;
  font-weight: 600;
  cursor: pointer;
}
.ordenar:hover {
  color: var(--texto);
}
.seta {
  margin-left: 0.2em;
}
.redes td {
  padding: 0.4rem 0.6rem 0.4rem 0;
  border-bottom: 1px solid var(--borda);
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}
.redes td.col-nome {
  white-space: normal;
  overflow-wrap: anywhere;
}
.redes tbody tr {
  cursor: pointer;
}
.redes tbody tr:last-child td {
  border-bottom: 0;
}
.redes tbody tr.ativa {
  background: var(--superficie-2);
}
.redes tbody tr.tua {
  font-weight: 600;
}
.rede-nome {
  display: flex;
  flex-wrap: wrap;
  gap: 0.2rem 0.4rem;
  align-items: center;
}
.sinal {
  display: grid;
  grid-template-columns: 3.5rem 6rem;
  align-items: center;
  gap: 0.5rem;
}
@media (max-width: 640px) {
  .redes .opcional {
    display: none;
  }
  .sinal {
    grid-template-columns: 2rem auto;
    gap: 0.35rem;
  }
  .sinal .suave {
    display: none;
  }
}
.legenda-lista {
  font-size: 0.78rem;
  margin: 0.5rem 0 0;
}
.fraca-txt {
  color: var(--alerta);
}
.sub-titulo {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--texto-suave);
  margin: 0.9rem 0 0.4rem;
}
.comparacao {
  margin: 0 0 0.5rem;
  padding-left: 1.2rem;
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  font-size: 0.88rem;
}
.comparacao li.melhor::marker {
  font-weight: 700;
}
.cand-topo {
  display: flex;
  flex-wrap: wrap;
  gap: 0.25rem 0.5rem;
  align-items: baseline;
}
.motivo {
  display: block;
  font-size: 0.82rem;
}
.vizinhos {
  list-style: none;
  margin: 0.3rem 0 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}
.vizinhos li {
  display: grid;
  grid-template-columns: 3.5rem minmax(0, 1fr) auto;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.85rem;
}
.medidor {
  height: 0.45rem;
  border-radius: 999px;
  background: var(--superficie-2);
  border: 1px solid var(--borda);
  overflow: hidden;
}
.medidor span {
  display: block;
  height: 100%;
}
.medidor .forte {
  background: var(--erro);
}
.medidor .média {
  background: var(--alerta);
}
.medidor .fraca {
  background: var(--ok);
}
.viz-nome {
  overflow-wrap: anywhere;
}
.viz-sinal {
  color: var(--texto-suave);
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}
.disputa {
  font-size: 0.78rem;
  font-weight: 600;
  padding: 0 0.45rem;
  border-radius: 999px;
}
.disputa.ok {
  color: var(--ok);
  background: var(--ok-fundo);
}
.disputa.alerta {
  color: var(--alerta);
  background: var(--alerta-fundo);
}
.disputa.erro {
  color: var(--erro);
  background: var(--erro-fundo);
}
.marca {
  font-size: 0.75rem;
  color: var(--texto-suave);
  border: 1px solid var(--borda);
  border-radius: 999px;
  padding: 0 0.45rem;
}
.melhor-marca {
  color: var(--texto);
  border-color: var(--texto-suave);
}
.fraca {
  color: var(--alerta);
}
</style>
