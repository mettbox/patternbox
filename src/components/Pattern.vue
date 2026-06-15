<template>
  <div class="bass-fretboard" ref="fretboardEl">
    <div v-if="title" class="fretboard-title">{{ title }}</div>
    <div
      class="board-container"
      :style="{
        width: w + 'px',
        height: h + 'px',
        transform: `scale(${scale})`,
        transformOrigin: 'top left',
        alignSelf: 'flex-start',
        marginLeft: boardOffsetLeft + 'px',
        marginBottom: h * (scale - 1) + 'px',
      }"
    >

      <svg
        class="board-svg"
        :width="w"
        :height="h"
        :viewBox="`0 0 ${w} ${h}`"
        xmlns="http://www.w3.org/2000/svg"
      >
        <!-- Strings (horizontal lines) -->
        <line
          v-for="s in string"
          :key="`string-${s}`"
          :x1="PAD_LEFT"
          :y1="strY(s - 1)"
          :x2="PAD_LEFT + frets * CELL_W"
          :y2="strY(s - 1)"
          stroke="#333"
          stroke-width="2"
          stroke-linecap="round"
        />

        <!-- Frets (vertical lines, only between first and last string) -->
        <line
          v-for="f in frets + 1"
          :key="`fret-${f}`"
          :x1="fretX(f - 1)"
          :y1="strY(0)"
          :x2="fretX(f - 1)"
          :y2="strY(string - 1)"
          stroke="#333"
          stroke-width="2"
          stroke-linecap="round"
        />
      </svg>

      <!-- Notes -->
      <div
        v-for="note in notes"
        :key="`note-${note.si}-${note.fi}`"
        class="note"
        :class="note.cssClass"
        :style="{ left: note.cx + 'px', top: note.cy + 'px' }"
      >
        {{ note.dot }}
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, ref, onMounted, onUnmounted } from 'vue'

// ---------------------------------------------------------------------------
// Types
// ---------------------------------------------------------------------------

/**
 * A single fret value:
 *   "1"-"4"       -> scale note, black (round)
 *   ".1"-".4"     -> extra note, gray (round)
 *   "[1]"-"[4]"   -> root note, black (square)
 *   ".[1]"-".[4]" -> root note, gray (square)
 *   ""            -> empty fret
 */
type FretValue = string

type PatternRow = FretValue[]

// ---------------------------------------------------------------------------
// Props
// ---------------------------------------------------------------------------

const props = defineProps<{
  pattern: PatternRow[]
  title?: string
  display: {
    root: boolean
    pentatonic: boolean
    major: boolean
  }
}>()

// ---------------------------------------------------------------------------
// Layout constants
// ---------------------------------------------------------------------------

const CELL_W    = 90
const CELL_H    = 54
const PAD_LEFT  = 36
const PAD_RIGHT = 36
const PAD_TOP   = 32
const PAD_BOT   = 32

// ---------------------------------------------------------------------------
// Derived dimensions
// ---------------------------------------------------------------------------

const string = computed(() => props.pattern.length)
const frets  = computed(() => props.pattern[0]?.length ?? 0)

const w = computed(() => PAD_LEFT + frets.value * CELL_W + PAD_RIGHT)
const h = computed(() => PAD_TOP  + (string.value - 1) * CELL_H + PAD_BOT)

// ---------------------------------------------------------------------------
// Responsive scaling
// ---------------------------------------------------------------------------

const REM = 16

const fretboardEl = ref<HTMLElement | null>(null)
const containerWidth = ref(typeof window !== 'undefined' ? window.innerWidth : 9999)

const scale = computed(() =>
  Math.min(1, Math.max(0, (containerWidth.value - 2 * REM) / w.value))
)

const boardOffsetLeft = computed(() =>
  (containerWidth.value - w.value * scale.value) / 2
)

let ro: ResizeObserver | null = null

onMounted(() => {
  if (!fretboardEl.value) return
  ro = new ResizeObserver(([entry]) => {
    if (entry) containerWidth.value = entry.contentRect.width
  })
  ro.observe(fretboardEl.value)
})

onUnmounted(() => ro?.disconnect())

// ---------------------------------------------------------------------------
// Coordinate helpers
// ---------------------------------------------------------------------------

function fretX(fret: number): number {
  return PAD_LEFT + fret * CELL_W
}

function strY(s: number): number {
  return PAD_TOP + s * CELL_H
}

// ---------------------------------------------------------------------------
// Note parsing
// ---------------------------------------------------------------------------

interface ParsedNote {
  grey: boolean
  root: boolean
  dot:  string
}

function parseNote(val: FretValue): ParsedNote {
  const grey  = val.startsWith('.')
  const clean = grey ? val.slice(1) : val
  const root  = clean.startsWith('[') && clean.endsWith(']')
  const dot   = root ? clean.slice(1, -1) : clean
  return { grey, root, dot }
}

interface NoteViewModel {
  si:       number
  fi:       number
  dot:      string
  cssClass: string
  cx:       number
  cy:       number
}

const notes = computed<NoteViewModel[]>(() => {
  const result: NoteViewModel[] = []
  const showGrey = props.display.pentatonic && props.display.major
  const hideGrey = props.display.pentatonic && !props.display.major

  props.pattern.forEach((row, si) => {
    row.forEach((val, fi) => {
      if (val === '') return

      const parsed = parseNote(val)
      if (parsed.grey && hideGrey) return

      const grey = parsed.grey && showGrey
      const { root, dot } = parsed

      let cssClass: string
      if (root && props.display?.root) cssClass = grey ? 'note-root-grey'   : 'note-root'
      else      cssClass = grey ? 'note-normal-grey' : 'note-normal'

      result.push({ si, fi, dot, cssClass,
        cx: fretX(fi) + CELL_W / 2,
        cy: strY(si),
      })
    })
  })

  return result
})
</script>

<style scoped>
.bass-fretboard {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100vw;
  margin-left: calc(-50vw + 50%);
  margin-bottom: 2rem;
  overflow: hidden;
}

.fretboard-title {
  font-size: 15px;
  font-weight: 500;
  color: var(--color-heading);
  margin-bottom: 0.75rem;
}

.board-container {
  position: relative;
}

.board-svg {
  display: block;
}

.note {
  position: absolute;
  width:  42px;
  height: 42px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
  font-weight: 600;
  color: var(--color-background);
  transform: translate(-50%, -50%);
}

.note-normal      { background: var(--color-note);       border-radius: 50%; }
.note-root        { background: var(--color-note);       border-radius: 5px; }
.note-normal-grey { background: var(--color-note-muted); border-radius: 50%; }
.note-root-grey   { background: var(--color-note-muted); border-radius: 5px; }
</style>
