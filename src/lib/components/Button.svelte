<script lang="ts">
  let { variant = 'primary', type = 'button', disabled = false, onclick, children }: {
    variant?: 'primary' | 'secondary' | 'danger' | 'ghost';
    type?: string;
    disabled?: boolean;
    onclick?: (e: MouseEvent) => void;
    children?: import('svelte').Snippet;
  } = $props();
</script>

<button
  {type}
  {disabled}
  onclick={onclick}
  class="btn btn-{variant}"
  aria-disabled={disabled}
>
  {@render children?.()}
</button>

<style>
  .btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    min-height: 48px;
    padding: 0.65rem 1.5rem;
    font-size: var(--text-sm);
    font-weight: 600;
    line-height: 1.25;
    font-family: var(--font-body);
    border: 1px solid transparent;
    border-radius: var(--radius-full);
    cursor: pointer;
    transition: background 0.18s, color 0.18s, border-color 0.18s, box-shadow 0.18s, transform 0.18s;
    white-space: nowrap;
    background: transparent;
    letter-spacing: 0.01em;
  }
  .btn:disabled {
    opacity: 0.48;
    cursor: not-allowed;
  }
  .btn-bracket {
    color: currentColor;
    opacity: 0.6;
    padding: 0 0.1rem;
  }
  .btn-primary {
    color: var(--color-on-primary);
    border-color: transparent;
    background: var(--color-primary);
    box-shadow: var(--shadow-sm);
  }
  .btn-primary:hover:not(:disabled) {
    background: var(--color-primary-hover);
    box-shadow: var(--shadow-md);
    transform: translateY(-1px);
  }
  .btn-secondary {
    color: var(--color-on-primary-container);
    border-color: transparent;
    background: var(--color-primary-container);
  }
  .btn-secondary:hover:not(:disabled) {
    background: var(--color-surface-raised);
  }
  .btn-danger {
    color: var(--color-negative);
    border-color: transparent;
    background: var(--color-expense-bg);
  }
  .btn-danger:hover:not(:disabled) {
    background: var(--color-expense-bg);
  }
  .btn-ghost {
    color: var(--color-text-secondary);
    border-color: transparent;
    padding-inline: 1rem;
  }
  .btn-ghost:hover:not(:disabled) {
    background: var(--color-surface-raised);
  }
</style>
