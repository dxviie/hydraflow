<script lang="ts">
  import NumberField from "./NumberField.svelte";

  interface Props {
    values: number[];
    /** What the steps are named for, read aloud: `frequency step 2` */
    label: string;
    min: number;
    max: number;
    step: number;
    onchange: (values: number[]) => void;
  }

  let { values, label, min, max, step, onchange }: Props = $props();

  /** As many as fit on two lines of a node */
  const MAX_STEPS = 8;
</script>

<div class="steps">
  {#each values as value, index (index)}
    <NumberField
      label="{label} step {index + 1}"
      {value}
      {min}
      {max}
      {step}
      onchange={(next) => onchange(values.with(index, next))}
    />
  {/each}
  {#if values.length > 1}
    <button
      class="square"
      aria-label="Remove the last step"
      onclick={() => onchange(values.slice(0, -1))}>−</button
    >
  {/if}
  {#if values.length < MAX_STEPS}
    <button
      class="square dashed"
      aria-label="Add a step"
      onclick={() => onchange([...values, values.at(-1) ?? 0])}>+</button
    >
  {/if}
</div>

<style>
  .steps {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 4px;
  }

  .square {
    width: 24px;
    height: 24px;
    border: 1px solid var(--violet-edge);
    background: #000;
  }

  .dashed {
    border: 1px dashed rgba(243, 243, 239, 0.5);
    background: none;
  }
</style>
