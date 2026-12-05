<script lang="ts">
  import { onMount } from 'svelte';
  import { goto } from '$app/navigation';
  import { page } from '$app/state';
  import { getBasePath } from '$lib/base';
  import { api, type Transaction, type MonthSummary, type YearSummary, type Account, type AccountBalanceLog } from '$lib/api/client';
  import { formatCents } from '$lib/format';
  import Button from '$lib/components/Button.svelte';
  import Card from '$lib/components/Card.svelte';
  import SummaryTable from '$lib/components/SummaryTable.svelte';
  import Toast from '$lib/components/Toast.svelte';

  // --- State ---
  const now = new Date();
  const initialDate = page.url.searchParams.get('date') ?? '';
  const initialDateMatch = /^(\d{4})-(\d{2})-\d{2}$/.exec(initialDate);
  const initialYear = initialDateMatch ? Number(initialDateMatch[1]) : now.getFullYear();
  const initialMonth = initialDateMatch ? Number(initialDateMatch[2]) : now.getMonth() + 1;
  let currentYear = $state(initialMonth >= 1 && initialMonth <= 12 ? initialYear : now.getFullYear());
  let currentMonth = $state(initialMonth >= 1 && initialMonth <= 12 ? initialMonth : now.getMonth() + 1);
  let transactions = $state<Transaction[]>([]);
  let monthSummary = $state<MonthSummary | null>(null);
  let yearSummary = $state<YearSummary | null>(null);
  let loading = $state(true);
  let error = $state('');
  let selectedCategory = $state<string | null>(null);
  let showYearTable = $state(false);
  let accounts = $state<Account[]>([]);
  let allTransactions = $state<Transaction[]>([]);
  let balanceLogsByAccount = $state<Map<string, AccountBalanceLog[]>>(new Map());
  let expandedId = $state<string | null>(null);
  let toastVisible = $state(false);
  let toastMessage = $state('');
  let toastType: 'success' | 'error' = $state('success');

  // --- Derived ---
  let categories = $derived(uniqCategories(transactions));

  let filteredTransactions = $derived(
    selectedCategory
      ? transactions.filter(tx => tx.category === selectedCategory)
      : transactions
  );

  interface ReconciliationItem {
    account: Account;
    opening: AccountBalanceLog;
    closing: AccountBalanceLog;
    income: number;
    expenses: number;
    expectedBalance: number;
    variance: number;
    transactionCount: number;
  }

  let monthlyReconciliation = $derived.by(() => {
    const monthStart = `${currentYear}-${String(currentMonth).padStart(2, '0')}-01`;
    const monthEnd = `${currentYear}-${String(currentMonth).padStart(2, '0')}-${String(new Date(currentYear, currentMonth, 0).getDate()).padStart(2, '0')}`;

    return accounts.flatMap((account): ReconciliationItem[] => {
      const logs = [...(balanceLogsByAccount.get(account.id) ?? [])]
        .sort((a, b) => a.date.localeCompare(b.date) || a.createdAt.localeCompare(b.createdAt));
      const opening = logs.filter((log) => log.date < monthStart).at(-1);
      const closing = logs.filter((log) => log.date >= monthStart && log.date <= monthEnd).at(-1);
      if (!opening || !closing) return [];

      // Include only account-linked transactions in the exact interval covered by the two snapshots.
      const intervalTransactions = allTransactions.filter((tx) =>
        tx.accountId === account.id && tx.date > opening.date && tx.date <= closing.date
      );
      const income = intervalTransactions.filter((tx) => tx.type === 'income').reduce((sum, tx) => sum + tx.amount, 0);
      const expenses = intervalTransactions.filter((tx) => tx.type === 'expense').reduce((sum, tx) => sum + tx.amount, 0);
      const expectedBalance = opening.balance + income - expenses;

      return [{
        account, opening, closing, income, expenses, expectedBalance,
        variance: closing.balance - expectedBalance,
        transactionCount: intervalTransactions.length,
      }];
    });
  });

  // --- Functions ---
  function accountName(accountId: string | undefined): string {
    if (!accountId) return '';
    const acc = accounts.find(a => a.id === accountId);
    return acc ? acc.name : '';
  }

  function uniqCategories(txs: Transaction[]): string[] {
    const cats = new Set(txs.map(tx => tx.category));
    return Array.from(cats).sort();
  }

  function formatDate(dateStr: string): string {
    const d = new Date(dateStr + 'T00:00:00');
    return d.toLocaleDateString('it-IT', { day: '2-digit', month: 'short' });
  }

  function formatSnapshotDate(dateStr: string): string {
    return new Date(dateStr + 'T00:00:00').toLocaleDateString('it-IT', { day: '2-digit', month: 'short', year: 'numeric' });
  }

  function prevMonth() {
    if (currentMonth === 1) {
      currentMonth = 12;
      currentYear--;
    } else {
      currentMonth--;
    }
    syncMonthUrl();
    loadData();
  }

  function nextMonth() {
    if (currentMonth === 12) {
      currentMonth = 1;
      currentYear++;
    } else {
      currentMonth++;
    }
    syncMonthUrl();
    loadData();
  }

  function selectedMonthDate(): string {
    if (currentYear === now.getFullYear() && currentMonth === now.getMonth() + 1) {
      return now.toISOString().slice(0, 10);
    }
    return `${currentYear}-${String(currentMonth).padStart(2, '0')}-01`;
  }

  function syncMonthUrl() {
    void goto(`${getBasePath()}/month?date=${selectedMonthDate()}`, { replaceState: true, noScroll: true });
  }

  function toggleCategory(cat: string) {
    selectedCategory = selectedCategory === cat ? null : cat;
  }

  async function loadData() {
    loading = true;
    error = '';
    try {
      const [txs, mSummary, ySummary, accs, allTxs] = await Promise.all([
        api.list({ year: currentYear, month: currentMonth }),
        api.monthSummary(currentYear, currentMonth),
        api.yearSummary(currentYear),
        api.listAccounts(),
        api.list(),
      ]);
      const balanceEntries = await Promise.all(accs.map(async (account) => ({
        accountId: account.id,
        logs: await api.listBalances(account.id).catch(() => []),
      })));
      transactions = txs;
      monthSummary = mSummary;
      yearSummary = ySummary;
      accounts = accs;
      allTransactions = allTxs;
      balanceLogsByAccount = new Map(balanceEntries.map((entry) => [entry.accountId, entry.logs]));
    } catch (err) {
      error = err instanceof Error ? err.message : 'Errore nel caricamento';
    } finally {
      loading = false;
    }
  }

  async function deleteTransaction(id: string) {
    if (!confirm('Eliminare questa voce?')) return;
    try {
      await api.delete(id);
      toastMessage = 'Voce eliminata';
      toastType = 'success';
      toastVisible = true;
      await loadData();
    } catch (err) {
      toastMessage = err instanceof Error ? err.message : 'Errore durante l\'eliminazione';
      toastType = 'error';
      toastVisible = true;
    }
  }

  function handleToastDismiss() {
    toastVisible = false;
  }

  function editUrl(tx: Transaction): string {
    const base = getBasePath();
    const route = tx.type === 'income' ? '/add-entry' : '/add-notes';
    return `${base}${route}?id=${tx.id}&date=${tx.date}`;
  }

  function toggleExpand(id: string) {
    expandedId = expandedId === id ? null : id;
  }

  const monthNames = [
    'Gennaio', 'Febbraio', 'Marzo', 'Aprile', 'Maggio', 'Giugno',
    'Luglio', 'Agosto', 'Settembre', 'Ottobre', 'Novembre', 'Dicembre',
  ];

  onMount(loadData);
</script>

<svelte:head>
  <title>Mese — Bilancio</title>
</svelte:head>

<!-- 1. Month selector -->
<div class="month-selector">
  <Button variant="ghost" onclick={prevMonth}>◀</Button>
  <h2 class="month-title">
    {monthNames[currentMonth - 1]} {currentYear}
  </h2>
  <Button variant="ghost" onclick={nextMonth}>▶</Button>
</div>

<!-- Loading state -->
{#if loading}
  <div class="loading">
    <p class="loading-text">Caricamento...</p>
  </div>
  <!-- Error state -->
{:else if error}
  <Card variant="expense">
    <p class="text-expense">{error}</p>
    <Button onclick={loadData}>Riprova</Button>
  </Card>
{:else}
  <!-- 2. Category filter chips -->
  {#if categories.length > 0}
    <div class="filter-chips">
      <button
        class="chip {selectedCategory === null ? 'chip-active' : ''}"
        onclick={() => selectedCategory = null}
      >
        Tutte
      </button>
      {#each categories as cat}
        <button
          class="chip {selectedCategory === cat ? 'chip-active' : ''}"
          onclick={() => toggleCategory(cat)}
        >
          {cat}
        </button>
      {/each}
    </div>
  {/if}

  <!-- 3. Transactions list -->
  {#if filteredTransactions.length > 0}
    <div class="tx-list">
      {#each filteredTransactions as tx (tx.id)}
        <Card
          variant={tx.type === 'income' ? 'income' : 'expense'}
          padding="sm"
          class={expandedId === tx.id ? 'tx-expanded' : ''}
        >
          <div class="tx-row">
            <div
              class="tx-info"
              class:tx-info-clickable={!!tx.description}
              onclick={tx.description ? () => toggleExpand(tx.id) : undefined}
              role={tx.description ? 'button' : undefined}
            >
              <span class="tx-category">{tx.category}</span>
              <span class="tx-date text-muted">{formatDate(tx.date)}</span>
              {#if tx.accountId}
                <span class="tx-account text-muted">→ {accountName(tx.accountId)}</span>
              {/if}
            </div>
            <div class="tx-amount-group">
              <span
                class="tx-amount {tx.type === 'income' ? 'text-income' : 'text-expense'}"
              >
                {tx.type === 'income' ? '+' : '–'}{formatCents(tx.amount)}
              </span>
              <button
                class="tx-btn"
                onclick={() => goto(editUrl(tx))}
                aria-label="Modifica"
              >
                <svg viewBox="0 0 24 24" aria-hidden="true"><path d="m15 5 4 4M4 20l4-.8L19 8a2.1 2.1 0 0 0-3-3L5 16z" /></svg>
              </button>
              <button
                class="tx-btn tx-btn-del"
                onclick={() => deleteTransaction(tx.id)}
                aria-label="Elimina"
              >
                <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 7h16M10 11v6m4-6v6M6 7l1 14h10l1-14M9 7V4h6v3" /></svg>
              </button>
            </div>
          </div>
          {#if expandedId === tx.id && tx.description}
            <div class="tx-description">
              {tx.description}
            </div>
          {/if}
        </Card>
      {/each}
    </div>
  {:else}
    <Card padding="lg">
      <p class="empty-state text-muted">
        Nessuna voce per questo mese.
        <a href={`${getBasePath()}/add-notes?date=${selectedMonthDate()}`}>Aggiungi una spesa</a>
        o
        <a href={`${getBasePath()}/add-entry?date=${selectedMonthDate()}`}>un'entrata</a>.
      </p>
    </Card>
  {/if}

  <!-- 4. Month summary -->
  {#if monthSummary}
    <Card variant="summary" padding="md" class="summary-card">
      <div class="summary-grid">
        <div class="summary-item">
          <span class="summary-label">Entrate</span>
          <span class="summary-value text-income">{formatCents(monthSummary.totalIncome)}</span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Uscite</span>
          <span class="summary-value text-expense">{formatCents(monthSummary.totalExpenses)}</span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Differenza</span>
          <span
            class="summary-value {monthSummary.difference >= 0 ? 'text-positive' : 'text-negative'}"
          >
            {formatCents(monthSummary.difference)}
          </span>
        </div>
      </div>
    </Card>
  {/if}

  {#if accounts.length > 0}
    <section class="reconciliation-panel" aria-labelledby="reconciliation-title">
      <div class="reconciliation-heading">
        <div>
          <p class="reconciliation-kicker">SALDI E MOVIMENTI</p>
          <h3 id="reconciliation-title">Riconciliazione conti</h3>
        </div>
        {#if monthlyReconciliation.length > 0}
          <span class="reconciliation-count">{monthlyReconciliation.length} {monthlyReconciliation.length === 1 ? 'conto confrontato' : 'conti confrontati'}</span>
        {/if}
      </div>

      {#if monthlyReconciliation.length > 0}
        <div class="reconciliation-list">
          {#each monthlyReconciliation as item (item.account.id)}
            <article class="reconciliation-item">
              <div class="reconciliation-account">
                <div>
                  <h4>{item.account.name}</h4>
                  <span class="reconciliation-period">{formatSnapshotDate(item.opening.date)} → {formatSnapshotDate(item.closing.date)} · {item.transactionCount} {item.transactionCount === 1 ? 'movimento' : 'movimenti'}</span>
                </div>
                <span class="reconciliation-status" class:recon-ok={item.variance === 0} class:recon-alert={item.variance !== 0}>
                  {#if item.variance === 0}
                    Allineato
                  {:else if item.variance < 0}
                    Saldo sotto di {formatCents(Math.abs(item.variance))}
                  {:else}
                    Saldo sopra di {formatCents(item.variance)}
                  {/if}
                </span>
              </div>

              <div class="reconciliation-metrics">
                <div><span>Saldo iniziale</span><strong>{formatCents(item.opening.balance)}</strong></div>
                <div><span>Entrate collegate</span><strong class="text-income">+{formatCents(item.income)}</strong></div>
                <div><span>Uscite collegate</span><strong class="text-expense">−{formatCents(item.expenses)}</strong></div>
                <div><span>Saldo atteso</span><strong>{formatCents(item.expectedBalance)}</strong></div>
                <div><span>Saldo rilevato</span><strong>{formatCents(item.closing.balance)}</strong></div>
              </div>
            </article>
          {/each}
        </div>
        <p class="reconciliation-note">Saldo atteso = saldo iniziale + entrate − uscite. Il confronto include solo transazioni associate al conto tra le due date; lo scarto può indicare movimenti non registrati, trasferimenti o commissioni.</p>
      {:else}
        <p class="reconciliation-empty">Per questo mese servono un saldo registrato prima del mese e una rilevazione nel mese. Aggiungi i saldi dalla sezione <a href={getBasePath() + '/app/account'}>Conti</a> per attivare il confronto.</p>
      {/if}
    </section>
  {/if}

  <!-- 5. Year summary compact -->
  {#if yearSummary}
    <Card padding="md" class="year-compact">
      <h3 class="year-title">Anno {yearSummary.year}</h3>
      <div class="summary-grid">
        <div class="summary-item">
          <span class="summary-label">Totale entrate</span>
          <span class="summary-value text-income">{formatCents(yearSummary.totalIncome)}</span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Totale uscite</span>
          <span class="summary-value text-expense">{formatCents(yearSummary.totalExpenses)}</span>
        </div>
        <div class="summary-item">
          <span class="summary-label">Saldo</span>
          <span
            class="summary-value {yearSummary.totalDifference >= 0 ? 'text-positive' : 'text-negative'}"
          >
            {formatCents(yearSummary.totalDifference)}
          </span>
        </div>
      </div>
    </Card>
  {/if}

  <!-- 6. Expandable annual table -->
  {#if yearSummary}
    <Card padding="md" class="year-table-section">
      <button
        class="accordion-toggle"
        onclick={() => showYearTable = !showYearTable}
      >
        <span>Dettaglio mensile</span>
        <span class="accordion-arrow">{showYearTable ? '^' : 'v'}</span>
      </button>
      {#if showYearTable}
        <div class="accordion-content">
          <SummaryTable summary={yearSummary} />
        </div>
      {/if}
    </Card>
  {/if}
{/if}

<Toast
  message={toastMessage}
  type={toastType}
  visible={toastVisible}
  ondismiss={handleToastDismiss}
/>

<style>
  .reconciliation-panel {
    margin: var(--space-lg) 0;
    padding: clamp(1.25rem, 3vw, 1.75rem);
    border: 1px solid color-mix(in srgb, var(--color-border) 52%, transparent);
    border-radius: var(--radius-xl);
    background: var(--color-surface);
    box-shadow: var(--shadow-sm);
  }
  .reconciliation-heading, .reconciliation-account {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: var(--space-md);
  }
  .reconciliation-heading { margin-bottom: var(--space-md); }
  .reconciliation-kicker { color: var(--color-text-secondary); font-size: .68rem; font-weight: 700; letter-spacing: .1em; }
  .reconciliation-heading h3 { margin-top: .2rem; font-size: var(--text-lg); }
  .reconciliation-count, .reconciliation-period { color: var(--color-text-secondary); font-size: var(--text-xs); }
  .reconciliation-list { display: grid; gap: var(--space-sm); }
  .reconciliation-item { padding: var(--space-md); border-radius: var(--radius-lg); background: var(--color-surface-raised); }
  .reconciliation-account h4 { font-size: var(--text-base); font-weight: 650; }
  .reconciliation-period { display: block; margin-top: .2rem; }
  .reconciliation-status { flex: 0 0 auto; padding: .35rem .7rem; border-radius: var(--radius-full); font-size: var(--text-xs); font-weight: 650; }
  .recon-ok { color: var(--color-positive); background: var(--color-income-bg); }
  .recon-alert { color: var(--color-negative); background: var(--color-expense-bg); }
  .reconciliation-metrics { display: grid; grid-template-columns: repeat(auto-fit, minmax(125px, 1fr)); gap: .75rem; margin-top: var(--space-md); }
  .reconciliation-metrics > div { display: flex; flex-direction: column; gap: .25rem; min-width: 0; }
  .reconciliation-metrics span { color: var(--color-text-secondary); font-size: .72rem; }
  .reconciliation-metrics strong { overflow-wrap: anywhere; font-size: var(--text-sm); font-variant-numeric: tabular-nums; }
  .reconciliation-note, .reconciliation-empty { margin-top: var(--space-md); color: var(--color-text-secondary); font-size: var(--text-xs); line-height: 1.6; }
  .reconciliation-empty { margin: 0; padding: var(--space-md); border-radius: var(--radius-md); background: var(--color-surface-raised); }

  .month-selector {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: var(--space-md);
    margin-bottom: var(--space-xl);
  }
  .month-title {
    min-width: 12rem;
    text-align: center;
    font-family: var(--font-body);
    font-size: clamp(1.45rem, 3vw, 2rem);
    font-weight: 650;
    letter-spacing: -.035em;
  }

  .loading {
    text-align: center;
    padding: var(--space-2xl);
    color: var(--color-text-secondary);
  }
  .loading-text { font-family: var(--font-body); }

  .filter-chips {
    display: flex;
    flex-wrap: wrap;
    gap: var(--space-xs);
    margin-bottom: var(--space-md);
  }
  .chip {
    min-height: 40px;
    padding: 0.45rem 1rem;
    font-size: var(--text-xs);
    font-weight: 600;
    border: 1px solid var(--color-border);
    background: var(--color-surface);
    color: var(--color-text-secondary);
    border-radius: var(--radius-full);
    cursor: pointer;
    transition: all 0.1s;
    font-family: var(--font-body);
  }
  .chip:hover {
    border-color: var(--color-primary);
    color: var(--color-primary);
  }
  .chip-active {
    background: var(--color-primary-container);
    color: var(--color-on-primary-container);
    border-color: transparent;
  }
  .chip-active:hover {
    color: var(--color-bg);
  }

  .tx-list {
    display: flex;
    flex-direction: column;
    gap: var(--space-sm);
    margin-bottom: var(--space-lg);
  }
  .tx-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: var(--space-sm);
  }
  .tx-info {
    display: flex;
    flex-direction: column;
    gap: 0.125rem;
    min-width: 0;
  }
  .tx-category {
    font-weight: 600;
    font-size: var(--text-sm);
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
    font-family: var(--font-body);
  }
  .tx-date {
    font-size: 10px;
    font-family: var(--font-body);
  }
  .tx-account {
    font-size: 10px;
    font-family: var(--font-body);
  }
  .tx-amount-group {
    display: flex;
    align-items: center;
    gap: var(--space-sm);
    flex-shrink: 0;
  }
  .tx-amount {
    font-family: var(--font-body);
    font-weight: 600;
    font-size: var(--text-sm);
    white-space: nowrap;
  }
  .tx-btn {
    width: 40px;
    height: 40px;
    display: grid;
    place-items: center;
    background: transparent;
    border: 0;
    border-radius: var(--radius-full);
    color: var(--color-text-secondary);
    cursor: pointer;
    font-size: var(--text-xs);
    font-family: var(--font-body);
    transition: color 0.1s, border-color 0.1s;
  }
  .tx-btn:hover {
    color: var(--color-primary);
    background: var(--color-primary-container);
  }
  .tx-btn svg { width: 18px; height: 18px; fill: none; stroke: currentColor; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
  .tx-btn-del:hover {
    color: var(--color-negative);
    border-color: var(--color-negative);
  }
  .tx-info-clickable {
    cursor: pointer;
    padding: 0.125rem 0;
    transition: background 0.1s;
  }
  .tx-info-clickable:hover {
    background: var(--color-surface-raised);
  }
  :global(.tx-expanded) {
    border-color: var(--color-primary) !important;
  }
  .tx-description {
    margin-top: var(--space-sm);
    padding-top: var(--space-sm);
    border-top: 1px solid var(--color-border);
    font-size: var(--text-xs);
    color: var(--color-text-secondary);
    line-height: 1.5;
    font-family: var(--font-body);
  }

  .empty-state {
    text-align: center;
    font-size: var(--text-xs);
    font-family: var(--font-body);
  }
  .empty-state a {
    color: var(--color-accent);
  }

  :global(.summary-card), :global(.year-compact), :global(.year-table-section) {
    margin-bottom: var(--space-md);
  }

  .summary-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: var(--space-md);
  }
  .summary-item {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }
  .summary-label {
    font-size: var(--text-sm);
    font-weight: 500;
    color: var(--color-text-secondary);
    text-transform: none;
    letter-spacing: 0;
    font-family: var(--font-body);
  }
  .summary-value {
    font-family: var(--font-body);
    font-weight: 700;
    font-size: clamp(1.15rem, 2vw, 1.5rem);
  }

  .year-title {
    margin-bottom: var(--space-sm);
    font-size: var(--text-sm);
    font-family: var(--font-body);
  }

  .accordion-toggle {
    display: flex;
    align-items: center;
    justify-content: space-between;
    width: 100%;
    background: none;
    border: none;
    font-size: var(--text-xs);
    font-weight: 600;
    color: var(--color-text);
    cursor: pointer;
    padding: 0;
    font-family: var(--font-body);
  }
  .accordion-arrow {
    font-size: 10px;
    color: var(--color-text-secondary);
  }
  .accordion-content {
    margin-top: var(--space-md);
  }

  @media (max-width: 640px) {
    .reconciliation-heading, .reconciliation-account { align-items: flex-start; flex-direction: column; }
    .reconciliation-metrics { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    .reconciliation-status { max-width: 100%; }
    .summary-grid {
      grid-template-columns: 1fr;
      gap: var(--space-sm);
    }
    .summary-item {
      flex-direction: row;
      justify-content: space-between;
      align-items: center;
    }
    .month-title {
      min-width: 10rem;
      font-size: var(--text-base);
    }
  }
</style>
