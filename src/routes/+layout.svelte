<script lang="ts">
  import '../lib/theme.css';
  import { page } from '$app/state';
  import { getBasePath } from '$lib/base';
  import { theme } from '$lib/themes/theme.svelte';
  import Logo from '$lib/components/Logo.svelte';
  let base = $derived(getBasePath());
  let { children }: { children?: import('svelte').Snippet } = $props();

  // Detect active route for nav highlight
  let activeRoute = $derived(
    typeof window !== 'undefined' ? window.location.pathname : ''
  );
  let contextDate = $derived.by(() => {
    const date = page.url.searchParams.get('date') ?? '';
    return /^\d{4}-\d{2}-\d{2}$/.test(date) ? date : new Date().toISOString().slice(0, 10);
  });

  // Sync theme class on <html> and persist on change
  $effect(() => {
    const current = $theme;
    document.documentElement.className = 'theme-' + current;
  });
</script>

<header class="header">
  <div class="appbar">
    <Logo />
    <nav class="nav" aria-label="Navigazione principale">
      <a href={`${base}/app`} class="nav-link" class:nav-link-active={activeRoute === base + '/app'}>
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="m3 10 9-7 9 7v10a1 1 0 0 1-1 1h-5v-6H9v6H4a1 1 0 0 1-1-1z" /></svg><span>Panoramica</span>
      </a>
      <a href={`${base}/month?date=${contextDate}`} class="nav-link" class:nav-link-active={activeRoute.includes('/month')}>
        <svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="5" width="18" height="16" rx="3"/><path d="M16 3v4M8 3v4M3 10h18" /></svg><span>Mese</span>
      </a>
      <a href={`${base}/add-notes?date=${contextDate}`} class="nav-link" class:nav-link-active={activeRoute.includes('/add-notes')}>
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 3v18M3 12h18" /></svg><span>Spesa</span>
      </a>
      <a href={`${base}/add-entry?date=${contextDate}`} class="nav-link" class:nav-link-active={activeRoute.includes('/add-entry')}>
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 19V5m-6 6 6-6 6 6" /></svg><span>Entrata</span>
      </a>
      <a href={`${base}/app/account`} class="nav-link" class:nav-link-active={activeRoute.includes('/app/account')}>
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 10h18v10H3zM2 10l10-7 10 7M7 14v3m5-3v3m5-3v3" /></svg><span>Conti</span>
      </a>
    </nav>
    <button class="theme-toggle" onclick={() => theme.toggle()} aria-label={$theme === 'terminal' ? 'Attiva tema chiaro' : 'Attiva tema scuro'} title={$theme === 'terminal' ? 'Tema chiaro' : 'Tema scuro'}>
      {#if $theme === 'terminal'}
        <svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="4"/><path d="M12 2v2m0 16v2M4.93 4.93l1.42 1.42m11.3 11.3 1.42 1.42M2 12h2m16 0h2M4.93 19.07l1.42-1.42m11.3-11.3 1.42-1.42" /></svg>
      {:else}
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M20.5 15.5A8.5 8.5 0 0 1 8.5 3.5 8.5 8.5 0 1 0 20.5 15.5Z" /></svg>
      {/if}
    </button>
  </div>
</header>

<main class="main">
  {@render children?.()}
</main>

<style>
  .header { position: sticky; top: 0; z-index: 100; background: color-mix(in srgb, var(--color-bg) 88%, transparent); backdrop-filter: blur(18px); border-bottom: 1px solid var(--color-border); }
  .appbar { max-width: 82rem; min-height: 76px; margin: 0 auto; padding: 0 var(--space-xl); display: grid; grid-template-columns: auto 1fr auto; align-items: center; gap: clamp(1rem, 3vw, 3rem); }
  .nav { display: flex; justify-content: center; align-items: center; gap: .35rem; }
  .nav-link { min-height: 48px; display: inline-flex; align-items: center; justify-content: center; gap: .55rem; padding: 0 1rem; border-radius: var(--radius-full); color: var(--color-text-secondary); font-size: .875rem; font-weight: 600; text-decoration: none; transition: background .18s ease, color .18s ease, transform .18s ease; }
  .nav-link svg { width: 20px; height: 20px; fill: none; stroke: currentColor; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
  .nav-link:hover { background: var(--color-surface-raised); color: var(--color-text); text-decoration: none; }
  .nav-link-active { background: var(--color-primary-container); color: var(--color-on-primary-container); }
  .nav-link-active:hover { background: var(--color-primary-container); color: var(--color-on-primary-container); }
  .theme-toggle { width: 48px; height: 48px; display: grid; place-items: center; border: 0; border-radius: var(--radius-full); background: var(--color-surface-raised); color: var(--color-text); cursor: pointer; transition: background .18s ease, transform .18s ease; }
  .theme-toggle:hover { background: var(--color-primary-container); transform: rotate(-8deg); }
  .theme-toggle svg { width: 22px; height: 22px; fill: none; stroke: currentColor; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
  .main { max-width: 82rem; min-height: calc(100vh - 76px); margin: 0 auto; padding: clamp(1.5rem, 3.2vw, 3rem) clamp(1rem, 3.5vw, 3.5rem); }
  :global(.entry-card) { max-width: 48rem; margin-inline: auto; padding: clamp(1.25rem, 3vw, 2.25rem) !important; }
  :global(button), :global(a), :global(input), :global(select) { -webkit-tap-highlight-color: transparent; }
  :global(button:focus-visible), :global(a:focus-visible), :global(input:focus-visible), :global(select:focus-visible) { outline: 3px solid color-mix(in srgb, var(--color-primary) 55%, transparent); outline-offset: 2px; }

  @media (max-width: 760px) {
    .appbar { min-height: 64px; display: flex; justify-content: space-between; padding: 0 1rem; }
    .nav { position: fixed; z-index: 120; left: 0; right: 0; bottom: 0; justify-content: space-around; gap: .1rem; padding: .5rem .3rem calc(.5rem + env(safe-area-inset-bottom)); background: var(--color-surface); border-top: 1px solid var(--color-border); box-shadow: 0 -4px 16px rgb(20 18 24 / 8%); }
    .nav-link { min-width: 0; min-height: 54px; flex: 1; flex-direction: column; gap: .15rem; padding: .25rem .1rem; border-radius: 1rem; font-size: .67rem; }
    .nav-link svg { width: 21px; height: 21px; }
    .nav-link-active { background: transparent; }
    .nav-link-active svg { padding: .1rem .7rem; width: 48px; height: 30px; border-radius: 999px; background: var(--color-primary-container); }
    .main { min-height: calc(100vh - 64px); padding: 1.25rem 1rem calc(6rem + env(safe-area-inset-bottom)); }
  }
  @media (prefers-reduced-motion: reduce) { .nav-link, .theme-toggle { transition: none; } }
</style>
