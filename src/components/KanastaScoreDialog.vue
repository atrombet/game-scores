<script setup>
import { ref, unref } from 'vue'

const dialog = ref(null)
const players = ref(null)
const editRoundIndex = ref(null)

const fields = [
  { key: 'kanastaPoints', label: 'Canasta' },
  { key: 'cardPoints', label: 'Cards' }
]

// Keep only digits and a leading minus sign.
const onInput = (player, key, event) => {
  const value = event.target.value.replace(/(?!^-)\D/g, '')
  event.target.value = value
  player[key] = value
}

// Phone number pads often have no minus key, so the sign gets its own button.
const toggleSign = (player, key, event) => {
  const value = String(player[key] ?? '')
  player[key] = value.startsWith('-') ? value.slice(1) : `-${value}`
  event.currentTarget.previousElementSibling.focus()
}

// Blank or a lone minus sign counts as 0.
const toPoints = (value) => Number(unref(value)) || 0

const open = (initPlayers, roundIndex) => {
  players.value = initPlayers.map((player) => ({
    ...player,
    kanastaPoints: ref(player.score?.kanastaPoints || null),
    cardPoints: ref(player.score?.cardPoints || null)
  }))
  if (roundIndex >= 0) editRoundIndex.value = roundIndex
  dialog.value.showModal()
}

const close = () => {
  editRoundIndex.value = null
  dialog.value.close()
}

const submit = () => {
  emit('updateScores', {
    scores: players.value.map((player) => ({
      ...player,
      score: {
        kanastaPoints: toPoints(player.kanastaPoints),
        cardPoints: toPoints(player.cardPoints)
      }
    })),
    roundIndex:
      editRoundIndex.value !== null && editRoundIndex.value >= 0 ? editRoundIndex.value : undefined
  })
  close()
}

const emit = defineEmits(['updateScores'])
defineExpose({ open, close })
</script>

<template>
  <dialog ref="dialog">
    <header class="flex-between">
      <h2 class="mt-xs">Score</h2>
      <button flat @click="close"><i>close</i></button>
    </header>
    <div class="flex-around gap-sm">
      <div v-for="player in players" :key="player.name" class="flex-column gap-sm">
        <h3 class="mb-0">{{ player.name }}</h3>
        <div v-for="{ key, label } in fields" :key="key" class="pointField">
          <!-- A text input, because a number input can't hold a minus sign on its own. -->
          <input
            type="text"
            inputmode="numeric"
            autocomplete="off"
            :placeholder="label"
            :aria-label="`${player.name} ${label} points`"
            :value="player[key]"
            @input="onInput(player, key, $event)"
          />
          <!-- mousedown.prevent keeps focus in the input, so a phone keyboard stays open. -->
          <button
            type="button"
            outlined
            :aria-label="`Switch ${player.name} ${label} points between positive and negative`"
            @mousedown.prevent
            @click="toggleSign(player, key, $event)"
          >
            ±
          </button>
        </div>
      </div>
    </div>
    <button class="mt-xl" @click="submit">Save</button>
  </dialog>
</template>

<style lang="scss">
.pointField {
  display: flex;
  align-items: center;
  gap: var(--xs);

  & input {
    flex: 1;
    min-width: 0;
    width: 100%;
  }

  & button {
    flex-shrink: 0;
    padding: 0 var(--sm);
    font-size: var(--font-size);
  }
}
</style>
