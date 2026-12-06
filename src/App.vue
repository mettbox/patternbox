<template>
  <header>
    <Logo />
    <div class="title">PatternBox</div>
    <Github />
  </header>

  <main @click="activeLabel = null">
    <Pattern
      v-for="entry in patterns"
      :key="entry.label"
      :label="entry.label"
      :pattern="entry.pattern"
      :display="legendValues"
      :class="{ dimmed: activeLabel !== null && activeLabel !== entry.label }"
      @click.stop="togglePattern(entry.label)"
    />
  </main>

  <footer>
    <!-- <a href="https://github.com/mettbox/patternbox">Maik Mettenheimer</a> -->
     <Legend :values="legendValues" @change="onLegendChange" />
  </footer>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import Logo from './components/Logo.vue';
import Github from './components/Github.vue';
import Pattern from './components/Pattern.vue'
import Legend from './components/Legend.vue';
import type { LegendValues } from './types';

const legendValues = ref<LegendValues>({
  rootMajor: true,
  rootMinor: false,
  pentatonic: true,
  major: true,
});

function onLegendChange(values: LegendValues): void {
  legendValues.value = values;
}

const activeLabel = ref<string | null>(null);

function togglePattern(label: string): void {
  activeLabel.value = activeLabel.value === label ? null : label;
}

const pattern1 = [
  [" ", "", " ", ". ", ""],
  ["{ }", "", ". ", "[ ]", ""],
  [" ", ". ", "", " ", ""],
  [". ", "[ ]", "", " ", ""],
];

const pattern2 = [
  [" ", ". ", "", " ", ""],
  [". ", "[ ]", "", " ", ""],
  ["", " ", "", "{ }", ""],
  ["", " ", "", " ", ". "],
];

const pattern3 = [
  [" ", "", "{ }", "", ""],
  [" ", "", " ", ". ", ""],
  ["{ }", "", ". ", "[ ]", ""],
  [" ", ". ", "",  " ", ""],
];

const pattern4 = [
  ["{ }", "", ". ", "[ ]", ""],
  [" ", ". ", "", " ", ""],
  [". ", "[ ]", "", " ", ""],
  ["", " ", "", "{ }", ""],
];

const pattern5 = [
  [". ", "[ ]", "", " ", ""],
  ["", " ", "", "{ }", ""],
  ["", " ", "", " ", ". "],
  ["", "{ }", "", ". ", "[ ]"],
];

const patterns = [
  { label: 'V', pattern: pattern5 },
  { label: 'I', pattern: pattern1 },
  { label: 'IV', pattern: pattern4 },
  { label: 'II', pattern: pattern2 },
  { label: 'III', pattern: pattern3 },
];
</script>
