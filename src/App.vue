<template>
  <header>
    5 Major/Pentatonic Patterns for Bass Guitar
  </header>

  <main>
    <Pattern title="Pattern 5" :pattern="pattern5" :display="legendValues"/>
    <Pattern title="Pattern 1" :pattern="pattern1" :display="legendValues"/>
    <Pattern title="Pattern 4" :pattern="pattern4" :display="legendValues"/>
    <Pattern title="Pattern 2" :pattern="pattern2" :display="legendValues"/>
    <Pattern title="Pattern 3" :pattern="pattern3" :display="legendValues"/>

    <Legend :values="legendValues" @change="onLegendChange" />
  </main>

  <footer>
    <a href="https://github.com/mettbox/patternbox">Maik Mettenheimer</a>
  </footer>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import Pattern from './components/Pattern.vue'
import Legend from './components/Legend.vue';

type LegendValues = {
  root: boolean;
  pentatonic: boolean;
  major: boolean;
};

const legendValues = ref<LegendValues>({
  root: true,
  pentatonic: true,
  major: true,
});

function onLegendChange(values: LegendValues): void {
  legendValues.value = values;
}

const pattern1 = [
  [" ", "", " ", ". ", ""],
  [" ", "", ". ", "[ ]", ""],
  [" ", ". ", "", " ", ""],
  [". ", "[ ]", "", " ", ""],
];

const pattern2 = [
  [" ", ". ", "", " ", ""],
  [". ", "[ ]", "", " ", ""],
  ["", " ", "", " ", ""],
  ["", " ", "", " ", ". "],
];

const pattern3 = [
  [" ", "", " ", "", ""],
  [" ", "", " ", ". ", ""],
  [" ", "", ". ", "[ ]", ""],
  [" ", ". ", "",  " ", ""],
];

const pattern4 = [
  [" ", "", ". ", "[ ]", ""],
  [" ", ". ", "", " ", ""],
  [". ", "[ ]", "", " ", ""],
  ["", " ", "", " ", ""],
];

const pattern5 = [
  [". ", "[ ]", "", " ", ""],
  ["", " ", "", " ", ""],
  ["", " ", "", " ", ". "],
  ["", " ", "", ". ", "[ ]"],
];
</script>
