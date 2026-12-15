<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'

// dort : yeux fermés · calme / joie : yeux plissés de bonheur · autres : expression de l'émotion
defineProps<{ humeur: 'dort' | 'calme' | 'colere' | 'peur' | 'tristesse' | 'joie' }>()

// Les yeux regardent du côté où on penche BAO (gravité sur l'axe gauche/droite de l'écran).
// ponytail: sens à vérifier sur l'iPhone (iOS et Android n'ont pas le même signe) → inverser ici.
const SENS_REGARD = -1
const visage = ref<HTMLElement>()
function regarder(e: DeviceMotionEvent) {
  const x = e.accelerationIncludingGravity?.x
  if (x == null || !visage.value) return
  const regard = Math.max(-1, Math.min(1, (SENS_REGARD * x) / 6))
  visage.value.style.setProperty('--regard', regard.toFixed(2))
}
onMounted(() => addEventListener('devicemotion', regarder))
onUnmounted(() => removeEventListener('devicemotion', regarder))
</script>

<template>
  <div ref="visage" class="visage-bao" :class="humeur" aria-hidden="true">
    <span class="oeil" /><span class="oeil" />
  </div>
</template>

<style>
.visage-bao {
  --trait: #1a1630; --regard: 0;
  display: flex; gap: 12cqmin;
  translate: calc(var(--regard) * 7cqmin) 0; transition: translate .25s ease-out;
}
.oeil {
  position: relative; width: 9cqmin; height: 14cqmin; border-radius: 50%; background: var(--trait);
  animation: cligne 5s infinite;
}
/* reflet dans l'œil */
.oeil::after {
  content: ''; position: absolute; top: 22%; left: 22%; width: 30%; height: 22%; border-radius: 50%; background: #fff;
}
@keyframes cligne { 0%, 94%, 100% { scale: 1 1; } 97% { scale: 1 .1; } }

/* Endormi : yeux fermés, un simple trait */
.dort { --trait: #ffffff55; }
.dort .oeil { height: 1.5cqmin; border-radius: 1cqmin; animation: none; }
.dort .oeil::after { display: none; }

/* Joie / calme : yeux en arc, plissés de bonheur */
.joie .oeil, .calme .oeil {
  width: 13cqmin; height: 13cqmin; background: none; border: 2.8cqmin solid var(--trait);
  clip-path: inset(0 0 55% 0); /* ne garder que le haut de l'anneau : ∩ */
  translate: 0 4cqmin; animation: none;
}
.joie .oeil::after, .calme .oeil::after { display: none; }

/* Peur : grands yeux qui tremblent */
.peur .oeil { width: 12cqmin; height: 16cqmin; }
.peur { animation: tremble .15s infinite alternate; }
@keyframes tremble { to { translate: calc(var(--regard) * 7cqmin + .6cqmin) 0; } }

/* Colère / tristesse : sourcils */
.colere .oeil::before, .tristesse .oeil::before {
  content: ''; position: absolute; top: -6cqmin; left: -2cqmin; width: 13cqmin; height: 2.2cqmin;
  border-radius: 2cqmin; background: var(--trait); rotate: 20deg;
}
.colere .oeil:last-child::before { rotate: -20deg; } /* bouts intérieurs vers le bas : fâché */
.tristesse .oeil::before { rotate: -15deg; }
.tristesse .oeil:last-child::before { rotate: 15deg; } /* bouts intérieurs vers le haut : triste */
.tristesse .oeil { height: 11cqmin; }
</style>
