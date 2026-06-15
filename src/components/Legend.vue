<template>
  <div class="legend">
    <div class="legend-item">
      <input
        id="root"
        class="legend-shape root"
        type="checkbox"
        :checked="props.values.root"
        @change="onChange('root', $event)"
      />
      <label for="root">Root</label>
    </div>
    <div class="legend-item">
      <input
        id="pentatonic"
        class="legend-shape"
        type="checkbox"
        :checked="props.values.pentatonic"
        @change="onChange('pentatonic', $event)"
      />
      <label for="pentatonic">Pentatonic</label>
    </div>
    <div class="legend-item">
      <input
        id="major"
        class="legend-shape grey"
        type="checkbox"
        :checked="props.values.major"
        @change="onChange('major', $event)"
      />
      <label for="major">Major</label>
    </div>
  </div>
</template>

<script setup lang="ts">
type LegendValues = {
  root: boolean;
  pentatonic: boolean;
  major: boolean;
};

const props = defineProps<{
  values: LegendValues;
}>();

const emit = defineEmits<{
  (event: 'change', values: LegendValues): void;
}>();

function onChange(key: keyof LegendValues, event: Event): void {
  const target = event.target as HTMLInputElement;
  emit('change', {
    ...props.values,
    [key]: target.checked,
  });
}

</script>

<style lang="css">
.legend {
  display: flex;
  gap: 24px;
  justify-content: center;
  align-items: center;
}

label {
  cursor: pointer;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
}

.legend-shape {
  appearance: none;
  -webkit-appearance: none;
  width: 16px;
  height: 16px;
  border: none;
  border-radius: 50%;
  background-color: var(--color-note);
  color: var(--color-background);
  display: grid;
  place-content: center;
  cursor: pointer;
  border: 1px solid var(--color-note);
}

.legend-shape::before {
  content: "";
  width: 9px;
  height: 9px;
  transform: scale(0);
  transition: transform 120ms ease-in-out;
  background-color: currentColor;
  clip-path: polygon(14% 44%, 0 65%, 50% 100%, 100% 16%, 80% 0, 43% 62%);
}

.legend-shape:checked::before {
  transform: scale(1);
}

.legend-shape.root {
  border-radius: 3px;
}

.legend-shape.root::before {
  border-radius: 2px;
}

.legend-shape.grey {
  background: var(--color-note-muted)
}
</style>
