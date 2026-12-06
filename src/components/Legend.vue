<template>
  <div class="legend">
    <div class="legend-group">
      <div class="legend-item">
        <input
          id="root-major"
          class="legend-shape root"
          type="checkbox"
          :checked="props.values.rootMajor"
          @change="onChange('rootMajor', $event)"
        />
        <label for="root-major">Root Major</label>
      </div>
      <div class="legend-item">
        <input
          id="root-minor"
          class="legend-shape minor"
          type="checkbox"
          :checked="props.values.rootMinor"
          @change="onChange('rootMinor', $event)"
        />
        <label for="root-minor">Root Minor</label>
      </div>
    </div>
    <div class="legend-group">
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
  </div>
</template>

<script setup lang="ts">
import type { LegendValues } from '../types';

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
  flex-wrap: wrap;
  gap: 12px 24px;
  justify-content: center;
  align-items: center;
}

.legend-group {
  display: flex;
  gap: 24px;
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

.legend-shape.minor {
  width: 20px;
  height: 20px;
  margin: -2px;
  border-radius: 0;
  clip-path: polygon(50% 0, 100% 50%, 50% 100%, 0 50%);
}

.legend-shape.grey {
  background: var(--color-note-muted)
}

@media (max-width: 430px) {
  .legend {
    gap: 8px 12px;
  }

  .legend-group {
    gap: 12px;
  }

  .legend-item {
    gap: 5px;
    font-size: 12px;
  }
}
</style>
