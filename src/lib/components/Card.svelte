<script lang="ts">
  let { variant = 'default', padding = 'md', class: className = '', children }: {
    variant?: 'default' | 'income' | 'expense' | 'summary';
    padding?: 'sm' | 'md' | 'lg';
    class?: string;
    children?: import('svelte').Snippet;
  } = $props();
</script>

<div class="card card-{variant} card-pad-{padding} {className}">
  {@render children?.()}
</div>

<style>
  .card {
    background: var(--color-surface);
    border: 1px solid color-mix(in srgb, var(--color-border) 52%, transparent);
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-sm);
  }
  .card-income {
    background: color-mix(in srgb, var(--color-surface) 94%, var(--color-income-bg));
  }
  .card-expense {
    background: color-mix(in srgb, var(--color-surface) 94%, var(--color-expense-bg));
  }
  .card-summary {
    background: var(--color-surface-raised);
    border: 1px solid transparent;
  }
  .card-pad-sm { padding: var(--space-sm); }
  .card-pad-md { padding: var(--space-md); }
  .card-pad-lg { padding: var(--space-lg); }
</style>
