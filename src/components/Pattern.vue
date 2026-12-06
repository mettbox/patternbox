<template>
  <div class="bass-fretboard" ref="fretboardEl">
    <div
      class="board-frame"
      :style="{ width: w * scale + 'px', height: h * scale + 'px' }"
    >
      <div
        class="board-container"
        :style="{
          width: w + 'px',
          height: h + 'px',
          transform: `scale(${scale})`,
        }"
      >
        <div
          v-if="label"
          class="fretboard-label"
          :style="{ width: LABEL_W + 'px' }"
        >
          {{ label }}
        </div>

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
            :x1="fretX(0)"
            :y1="strY(s - 1)"
            :x2="fretX(frets)"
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
  </div>
</template>

<script setup lang="ts">
import { computed, ref, onMounted, onUnmounted } from 'vue'
import type { LegendValues } from '../types'

// ---------------------------------------------------------------------------
// Types
// ---------------------------------------------------------------------------

/**
 * A single fret value:
 *   "1"-"4"       -> scale note, black (round)
 *   ".1"-".4"     -> extra note, gray (round)
 *   "[1]"-"[4]"   -> major root note, black (square)
 *   ".[1]"-".[4]" -> major root note, gray (square)
 *   "{1}"-"{4}"   -> minor root note, black (diamond)
 *   ".{1}"-".{4}" -> minor root note, gray (diamond)
 *   ""            -> empty fret
 */
type FretValue = string

type PatternRow = FretValue[]

// ---------------------------------------------------------------------------
// Props
// ---------------------------------------------------------------------------

const props = defineProps<{
  pattern: PatternRow[]
  label?: string
  display: LegendValues
}>()

// ---------------------------------------------------------------------------
// Layout constants
// ---------------------------------------------------------------------------

const CELL_W    = 52
const CELL_H    = 30
const LABEL_W   = 32
const PAD_LEFT  = 20
const PAD_RIGHT = 20
const PAD_TOP   = 18
const PAD_BOT   = 18

// ---------------------------------------------------------------------------
// Derived dimensions
// ---------------------------------------------------------------------------

const string = computed(() => props.pattern.length)
const frets  = computed(() => props.pattern[0]?.length ?? 0)

const labelWidth = computed(() => (props.label ? LABEL_W : 0))

const w = computed(() => labelWidth.value + PAD_LEFT + frets.value * CELL_W + PAD_RIGHT)
const h = computed(() => PAD_TOP + (string.value - 1) * CELL_H + PAD_BOT)

// ---------------------------------------------------------------------------
// Responsive scaling (fits the board into the element's width and height)
// ---------------------------------------------------------------------------

const REM = 16

const fretboardEl = ref<HTMLElement | null>(null)
const availableWidth  = ref(Infinity)
const availableHeight = ref(Infinity)

const scale = computed(() =>
  Math.max(0, Math.min(
    1,
    (availableWidth.value - 2 * REM) / w.value,
    availableHeight.value / h.value,
  ))
)

let ro: ResizeObserver | null = null

onMounted(() => {
  if (!fretboardEl.value) return
  ro = new ResizeObserver(([entry]) => {
    if (!entry) return
    availableWidth.value  = entry.contentRect.width
    availableHeight.value = entry.contentRect.height
  })
  ro.observe(fretboardEl.value)
})

onUnmounted(() => ro?.disconnect())

// ---------------------------------------------------------------------------
// Coordinate helpers
// ---------------------------------------------------------------------------

function fretX(fret: number): number {
  return labelWidth.value + PAD_LEFT + fret * CELL_W
}

function strY(s: number): number {
  return PAD_TOP + s * CELL_H
}

// ---------------------------------------------------------------------------
// Note parsing
// ---------------------------------------------------------------------------

type RootType = 'major' | 'minor' | null

interface ParsedNote {
  grey: boolean
  root: RootType
  dot:  string
}

function parseRoot(value: string): RootType {
  if (value.startsWith('[') && value.endsWith(']')) return 'major'
  if (value.startsWith('{') && value.endsWith('}')) return 'minor'
  return null
}

function parseNote(val: FretValue): ParsedNote {
  const grey  = val.startsWith('.')
  const clean = grey ? val.slice(1) : val
  const root  = parseRoot(clean)
  const dot   = root ? clean.slice(1, -1) : clean
  return { grey, root, dot }
}

function noteShape(root: RootType): 'root' | 'minor' | 'normal' {
  if (root === 'major' && props.display.rootMajor) return 'root'
  if (root === 'minor' && props.display.rootMinor) return 'minor'
  return 'normal'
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
      const cssClass = `note-${noteShape(parsed.root)}${grey ? '-grey' : ''}`

      result.push({ si, fi, dot: parsed.dot, cssClass,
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
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  min-height: 0;
  overflow: hidden;
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
  transition: opacity 200ms ease-in-out;
}

.bass-fretboard.dimmed {
  opacity: 0.25;
}

.board-frame {
  position: relative;
}

.board-container {
  position: absolute;
  top: 0;
  left: 0;
  transform-origin: top left;
}

.fretboard-label {
  position: absolute;
  top: 0;
  bottom: 0;
  left: 0;
  display: flex;
  align-items: center;
  justify-content: flex-start;
  font-size: 16px;
  font-weight: 600;
  color: var(--color-heading);
}

.board-svg {
  display: block;
}

.note {
  position: absolute;
  width:  24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 10px;
  font-weight: 600;
  color: var(--color-background);
  transform: translate(-50%, -50%);
}

.note-minor,
.note-minor-grey {
  width:  29px;
  height: 29px;
  clip-path: polygon(50% 0, 100% 50%, 50% 100%, 0 50%);
}

.note-normal      { background: var(--color-note);       border-radius: 50%; }
.note-root        { background: var(--color-note);       border-radius: 4px; }
.note-minor       { background: var(--color-note); }
.note-normal-grey { background: var(--color-note-muted); border-radius: 50%; }
.note-root-grey   { background: var(--color-note-muted); border-radius: 4px; }
.note-minor-grey  { background: var(--color-note-muted); }
</style>
