<script lang="ts">
  import { onMount } from 'svelte';
  import { api, type Account, type AccountBalanceLog } from '$lib/api/client';
  import { formatCents, parseInput, formatInput } from '$lib/format';
  import Button from '$lib/components/Button.svelte';
  import AmountInput from '$lib/components/AmountInput.svelte';

  // ── State ──────────────────────────────────────────────────────────────
  let accounts = $state<Account[]>([]);
  let selectedAccountId = $state<string | null>(null);
  let balances = $state<AccountBalanceLog[]>([]);
  let loading = $state(true);
  let error = $state('');

  // Latest balance per account id
  let latestBalancesMap = $state<Map<string, number>>(new Map());

  // Wealth history data
  let wealthHistory = $state<{ date: string; netWealth: number; accountCount: number }[]>([]);
  let wealthHistoryLoading = $state(false);

  // Reconciliation data
  let reconciliation = $state<{
    deltas: { fromDate: string; fromBalance: number; toDate: string; toBalance: number; delta: number; daysBetween: number }[];
    balanceLogCount: number;
    latestBalance: number | null;
    firstBalance: number | null;
    totalChange: number | null;
  } | null>(null);
  let reconciliationLoading = $state(false);

  // Modal state
  let showAccountModal = $state(false);
  let editingAccount = $state<Account | null>(null);
  let showBalanceModal = $state(false);
  let editingBalance = $state<AccountBalanceLog | null>(null);

  // Form state
  let formName = $state('');
  let formType = $state('');
  let formColor = $state('#ff7700');
  let formBalance = $state(0);
  let formDate = $state('');
  let formNote = $state('');
  let formSaving = $state(false);
  let accountTypeSuggestions = $state<string[]>([]);

  // ── Derived ────────────────────────────────────────────────────────────
  let selectedAccount = $derived(
    accounts.find(a => a.id === selectedAccountId) ?? null
  );

  let currentBalance = $derived.by(() => {
    if (balances.length === 0) return null;
    return balances.reduce((latest, b) => b.date > latest.date ? b : latest);
  });

  // ── Wealth statistics ──────────────────────────────────────────────────
  interface TypeWealth {
    type: string;
    label: string;
    total: number;
    count: number;
    pct: number;
  }

  const accountTypeLabels: Record<string, string> = {
    bank: 'Conto Corrente',
    credit_card: 'Carta di Credito',
    debit_card: 'Carta di Debito',
    savings: 'Conto Risparmio',
    cash: 'Contanti',
    other: 'Altro',
  };

  const accountTypeColors: Record<string, string> = {
    bank: '#3399ff',
    credit_card: '#ff7700',
    debit_card: '#14b8a6',
    savings: '#16a34a',
    cash: '#8b5cf6',
    other: '#6b7280',
  };

  function typeLabel(t: string): string {
    return accountTypeLabels[t] ?? t;
  }

  function typeColor(t: string): string {
    return accountTypeColors[t] ?? '#6b7280';
  }

  let totalNetWorth = $derived(
    Array.from(latestBalancesMap.values()).reduce((sum, b) => sum + b, 0)
  );

  let wealthByType = $derived.by(() => {
    const byType = new Map<string, { total: number; count: number }>();
    for (const acc of accounts) {
      const bal = latestBalancesMap.get(acc.id) ?? 0;
      const entry = byType.get(acc.type) ?? { total: 0, count: 0 };
      entry.total += bal;
      entry.count++;
      byType.set(acc.type, entry);
    }

    const result: TypeWealth[] = [];
    for (const [type, data] of byType) {
      result.push({
        type,
        label: typeLabel(type),
        total: data.total,
        count: data.count,
        pct: totalNetWorth !== 0 ? data.total / totalNetWorth : 0,
      });
    }
    result.sort((a, b) => b.total - a.total);
    return result;
  });

  let maxTypeWealth = $derived(
    wealthByType.length > 0 ? Math.max(...wealthByType.map(w => Math.abs(w.total))) : 1
  );

  // Wealth history derived
  let wealthHistorySorted = $derived(
    [...wealthHistory].sort((a, b) => a.date.localeCompare(b.date))
  );

  let wealthMin = $derived(
    wealthHistorySorted.length > 0 ? Math.min(...wealthHistorySorted.map(w => w.netWealth)) : 0
  );
  let wealthMax = $derived(
    wealthHistorySorted.length > 0 ? Math.max(...wealthHistorySorted.map(w => w.netWealth)) : 1
  );
  let wealthRange = $derived(Math.max(1, wealthMax - wealthMin));

  // Monthly deltas
  interface MonthDelta {
    year: number;
    month: number;
    startBalance: number | null;
    endBalance: number | null;
    delta: number | null;
  }

  let monthlyDeltas = $derived.by(() => {
    if (balances.length < 2) return [];
    const sorted = [...balances].sort((a, b) => a.date.localeCompare(b.date));
    const deltas: MonthDelta[] = [];
    const months = new Set<string>();

    for (const b of sorted) {
      const d = new Date(b.date + 'T00:00:00');
      months.add(`${d.getFullYear()}-${d.getMonth() + 1}`);
    }

    const sortedMonths = Array.from(months).sort();
    for (const ym of sortedMonths) {
      const [year, month] = ym.split('-').map(Number);
      const monthLogs = sorted.filter(b => {
        const d = new Date(b.date + 'T00:00:00');
        return d.getFullYear() === year && d.getMonth() + 1 === month;
      });
      if (monthLogs.length === 0) continue;

      const startBalance = monthLogs[0].balance;
      const endBalance = monthLogs[monthLogs.length - 1].balance;
      const delta = endBalance - startBalance;

      deltas.push({ year, month, startBalance, endBalance, delta });
    }

    return deltas;
  });

  let maxDelta = $derived(
    monthlyDeltas.length > 0
      ? Math.max(1, ...monthlyDeltas.map(d => Math.abs(d.delta ?? 0)))
      : 1
  );

  // Reconciliation derived
  let reconAvgDelta = $derived.by(() => {
    if (!reconciliation || reconciliation.deltas.length === 0) return null;
    const total = reconciliation.deltas.reduce((s, d) => s + d.delta, 0);
    return total / reconciliation.deltas.length;
  });

  let reconAbsAvgDelta = $derived.by(() => {
    if (!reconciliation || reconciliation.deltas.length === 0) return null;
    const total = reconciliation.deltas.reduce((s, d) => s + Math.abs(d.delta), 0);
    return total / reconciliation.deltas.length;
  });

  let reconMaxDelta = $derived.by(() => {
    if (!reconciliation || reconciliation.deltas.length === 0) return null;
    return Math.max(...reconciliation.deltas.map(d => Math.abs(d.delta)));
  });

  let reconVolatility = $derived.by(() => {
    if (!reconciliation || reconciliation.deltas.length < 2) return null;
    const mean = reconAvgDelta ?? 0;
    const sqDiffs = reconciliation.deltas.map(d => (d.delta - mean) ** 2);
    return Math.sqrt(sqDiffs.reduce((s, v) => s + v, 0) / sqDiffs.length);
  });

  // ── Data loading ───────────────────────────────────────────────────────
  async function loadAccounts() {
    loading = true;
    error = '';
    try {
      accounts = await api.listAccounts();
      const latestMap = new Map<string, number>();
      await Promise.all(accounts.map(async (acc) => {
        try {
          const accBalances = await api.listBalances(acc.id);
          if (accBalances.length > 0) {
            const latest = accBalances.reduce((a, b) => a.date > b.date ? a : b);
            latestMap.set(acc.id, latest.balance);
          }
        } catch { /* skip */ }
      }));
      latestBalancesMap = latestMap;

      if (selectedAccountId && accounts.some(a => a.id === selectedAccountId)) {
        await loadBalances(selectedAccountId);
      } else {
        selectedAccountId = accounts.length > 0 ? accounts[0].id : null;
        if (selectedAccountId) await loadBalances(selectedAccountId);
        else balances = [];
      }

      loadWealthHistory();
    } catch (err) {
      error = err instanceof Error ? err.message : 'Errore nel caricamento';
    } finally {
      loading = false;
    }
  }

  async function loadBalances(accountId: string) {
    try {
      balances = await api.listBalances(accountId);
      loadReconciliation(accountId);
    } catch {
      balances = [];
    }
  }

  async function loadWealthHistory() {
    wealthHistoryLoading = true;
    try {
      wealthHistory = await api.wealthHistory();
    } catch {
      // non-critical
    } finally {
      wealthHistoryLoading = false;
    }
  }

  async function loadReconciliation(accountId: string) {
    reconciliationLoading = true;
    try {
      const result = await api.accountReconciliation(accountId);
      reconciliation = result;
    } catch {
      reconciliation = null;
    } finally {
      reconciliationLoading = false;
    }
  }

  onMount(loadAccounts);

  $effect(() => {
    api.accountTypes().then(types => {
      accountTypeSuggestions = types;
    }).catch(() => { /* ignore */ });
  });

  // ── Account CRUD ───────────────────────────────────────────────────────
  function openAddAccount() {
    editingAccount = null;
    formName = '';
    formType = '';
    formColor = '#ff7700';
    showAccountModal = true;
  }

  function openEditAccount(acc: Account) {
    editingAccount = acc;
    formName = acc.name;
    formType = acc.type;
    formColor = acc.color;
    showAccountModal = true;
  }

  async function saveAccount() {
    if (!formName.trim()) return;
    formSaving = true;
    try {
      if (editingAccount) {
        await api.updateAccount(editingAccount.id, {
          name: formName.trim(),
          type: formType,
          color: formColor,
        });
      } else {
        await api.createAccount({
          name: formName.trim(),
          type: formType,
          color: formColor,
        });
      }
      showAccountModal = false;
      await loadAccounts();
    } catch (err) {
      alert(err instanceof Error ? err.message : 'Errore');
    } finally {
      formSaving = false;
    }
  }

  async function deleteAccount(acc: Account) {
    if (!confirm(`Eliminare "${acc.name}"? Tutti i saldi associati verranno rimossi.`)) return;
    try {
      await api.deleteAccount(acc.id);
      if (selectedAccountId === acc.id) {
        selectedAccountId = null;
        balances = [];
      }
      await loadAccounts();
    } catch (err) {
      alert(err instanceof Error ? err.message : 'Errore');
    }
  }

  function selectAccount(id: string) {
    selectedAccountId = id;
    loadBalances(id);
  }

  // ── Balance CRUD ───────────────────────────────────────────────────────
  function openAddBalance() {
    if (!selectedAccount) return;
    editingBalance = null;
    formBalance = 0;
    formDate = new Date().toISOString().split('T')[0];
    formNote = '';
    showBalanceModal = true;
  }

  function openEditBalance(log: AccountBalanceLog) {
    editingBalance = log;
    formBalance = log.balance;
    formDate = log.date;
    formNote = log.note ?? '';
    showBalanceModal = true;
  }

  async function saveBalance() {
    if (!formDate || !selectedAccount) return;

    formSaving = true;
    try {
      if (editingBalance) {
        await api.updateBalance(editingBalance.id, {
          balance: formBalance,
          date: formDate,
          note: formNote.trim() || undefined,
        });
      } else {
        await api.createBalance(selectedAccount.id, {
          balance: formBalance,
          date: formDate,
          note: formNote.trim() || undefined,
        });
      }
      showBalanceModal = false;
      await loadBalances(selectedAccount.id);
      const updatedBalances = await api.listBalances(selectedAccount.id);
      if (updatedBalances.length > 0) {
        const latest = updatedBalances.reduce((a, b) => a.date > b.date ? a : b);
        const newMap = new Map(latestBalancesMap);
        newMap.set(selectedAccount.id, latest.balance);
        latestBalancesMap = newMap;
      }
      await loadReconciliation(selectedAccount.id);
      await loadWealthHistory();
    } catch (err) {
      alert(err instanceof Error ? err.message : 'Errore');
    } finally {
      formSaving = false;
    }
  }

  async function deleteBalance(id: string) {
    if (!confirm('Eliminare questa registrazione di saldo?')) return;
    try {
      await api.deleteBalance(id);
      if (selectedAccountId) {
        await loadBalances(selectedAccountId);
        const updatedBalances = await api.listBalances(selectedAccountId);
        const newMap = new Map(latestBalancesMap);
        if (updatedBalances.length > 0) {
          const latest = updatedBalances.reduce((a, b) => a.date > b.date ? a : b);
          newMap.set(selectedAccountId, latest.balance);
        } else {
          newMap.delete(selectedAccountId);
        }
        latestBalancesMap = newMap;
        await loadReconciliation(selectedAccountId);
        await loadWealthHistory();
      }
    } catch (err) {
      alert(err instanceof Error ? err.message : 'Errore');
    }
  }

  // ── Chart helpers ──────────────────────────────────────────────────────
  const CHART_W = 600;
  const CHART_H = 180;
  const CHART_PAD = 8;

  const WH_CHART_W = 600;
  const WH_CHART_H = 140;
  const WH_CHART_PAD = 6;

  function balanceLinePath(): string | null {
    if (sortedBalances.length < 2) return null;
    const stepX = balStepX;
    let d = '';
    for (let i = 0; i < sortedBalances.length; i++) {
      const x = CHART_PAD + i * stepX;
      const y = CHART_PAD + ((maxBal - sortedBalances[i].balance) / balRange) * (CHART_H - CHART_PAD * 2);
      d += i === 0 ? `M${x},${y}` : `L${x},${y}`;
    }
    return d;
  }

  function balanceAreaPath(): string | null {
    if (sortedBalances.length < 2) return null;
    const stepX = balStepX;
    let d = '';
    for (let i = 0; i < sortedBalances.length; i++) {
      const x = CHART_PAD + i * stepX;
      const y = CHART_PAD + ((maxBal - sortedBalances[i].balance) / balRange) * (CHART_H - CHART_PAD * 2);
      d += i === 0 ? `M${x},${y}` : `L${x},${y}`;
    }
    const lastX = CHART_PAD + (sortedBalances.length - 1) * stepX;
    d += `L${lastX},${CHART_H - CHART_PAD}L${CHART_PAD},${CHART_H - CHART_PAD}Z`;
    return d;
  }

  const monthNamesShort = ['Gen', 'Feb', 'Mar', 'Apr', 'Mag', 'Giu', 'Lug', 'Ago', 'Set', 'Ott', 'Nov', 'Dic'];

  let sortedBalances = $derived(
    [...balances].sort((a, b) => a.date.localeCompare(b.date))
  );
  let minBal = $derived(sortedBalances.length > 0 ? Math.min(...sortedBalances.map(b => b.balance)) : 0);
  let maxBal = $derived(sortedBalances.length > 0 ? Math.max(...sortedBalances.map(b => b.balance)) : 1);
  let balRange = $derived(Math.max(1, maxBal - minBal));
  let balStepX = $derived((CHART_W - CHART_PAD * 2) / Math.max(1, sortedBalances.length - 1));

  let whStepXAcc = $derived((WH_CHART_W - WH_CHART_PAD * 2) / Math.max(1, wealthHistorySorted.length - 1));

  function formatEuroShort(c: number): string {
    const eur = c / 100;
    if (Math.abs(eur) >= 1000) return (eur / 1000).toFixed(1) + 'k';
    return eur.toFixed(0) + '€';
  }

  function whAreaPathAcc(): string {
    if (wealthHistorySorted.length < 2) return '';
    const stepX = (WH_CHART_W - WH_CHART_PAD * 2) / Math.max(1, wealthHistorySorted.length - 1);
    let d = `M${WH_CHART_PAD},${WH_CHART_H - WH_CHART_PAD}`;
    for (let i = 0; i < wealthHistorySorted.length; i++) {
      const x = WH_CHART_PAD + i * stepX;
      const y = WH_CHART_PAD + ((wealthMax - wealthHistorySorted[i].netWealth) / wealthRange) * (WH_CHART_H - WH_CHART_PAD * 2);
      d += `L${x},${y}`;
    }
    const lastX = WH_CHART_PAD + (wealthHistorySorted.length - 1) * stepX;
    d += `L${lastX},${WH_CHART_H - WH_CHART_PAD}Z`;
    return d;
  }

  function whLinePathAcc(): string {
    if (wealthHistorySorted.length < 2) return '';
    const stepX = (WH_CHART_W - WH_CHART_PAD * 2) / Math.max(1, wealthHistorySorted.length - 1);
    let d = '';
    for (let i = 0; i < wealthHistorySorted.length; i++) {
      const x = WH_CHART_PAD + i * stepX;
      const y = WH_CHART_PAD + ((wealthMax - wealthHistorySorted[i].netWealth) / wealthRange) * (WH_CHART_H - WH_CHART_PAD * 2);
      d += i === 0 ? `M${x},${y}` : `L${x},${y}`;
    }
    return d;
  }
</script>

<svelte:head>
  <title>Conti — Bilancio</title>
</svelte:head>

<!-- ── Header ──────────────────────────────────────────────────────────── -->
<div class="page-header">
  <h2 class="page-title">Conti</h2>
  <Button onclick={openAddAccount}>+ Nuovo Conto</Button>
</div>

<!-- ── Loading / Error ─────────────────────────────────────────────────── -->
{#if loading}
  <div class="loading"><p class="loading-text">Caricamento...</p></div>
{:else if error}
  <div class="error-card">
    <p class="text-expense">{error}</p>
    <Button onclick={loadAccounts}>Riprova</Button>
  </div>
{:else if accounts.length === 0}
  <div class="empty-state">
    <p class="empty-symbol">~ ~ ~</p>
    <p class="empty-text">Nessun conto</p>
    <p class="empty-sub text-muted">Aggiungi un conto corrente, carta o salvadanaio</p>
    <Button onclick={openAddAccount}>Crea il primo conto</Button>
  </div>
{:else}

  <!-- ════════════════════════════════════════════════════════════════════ -->
  <!-- WEALTH OVERVIEW                                                      -->
  <!-- ════════════════════════════════════════════════════════════════════ -->
  <div class="wealth-section">
    <div class="wealth-hero">
      <span class="wealth-hero-label">Patrimonio Netto</span>
      <span class="wealth-hero-amount {totalNetWorth >= 0 ? 'text-positive' : 'text-negative'}">
        {formatCents(totalNetWorth)}
      </span>
      <span class="wealth-hero-sub text-muted">{accounts.length} conti</span>
    </div>

    {#if wealthByType.length > 0}
      <div class="wealth-breakdown">
        <h3 class="wealth-title">Suddivisione per Tipo</h3>
        <div class="wealth-stacked-bar">
          {#each wealthByType as w}
            <div
              class="wealth-bar-segment"
              style="width: {Math.abs(w.pct) * 100}%; background: {typeColor(w.type)}"
              title="{w.label}: {formatCents(w.total)}"
            ></div>
          {/each}
        </div>
        <div class="wealth-type-list">
          {#each wealthByType as w}
            <div class="wealth-type-row">
              <span class="wealth-type-label">{w.label}</span>
              <span class="wealth-type-count">{w.count}</span>
              <div class="wealth-type-bar-track">
                <div
                  class="wealth-type-bar-fill"
                  style="width: {(w.total / maxTypeWealth) * 100}%; background: {typeColor(w.type)}"
                ></div>
              </div>
              <span class="wealth-type-amount">{formatCents(w.total)}</span>
              <span class="wealth-type-pct">{(Math.abs(w.pct) * 100).toFixed(1)}%</span>
            </div>
          {/each}
        </div>
      </div>
    {/if}

    {#if wealthHistorySorted.length >= 2}
      <div class="wealth-chart-section">
        <h3 class="wealth-title">Evoluzione Patrimonio Netto</h3>
        <svg viewBox="0 0 {WH_CHART_W} {WH_CHART_H + 20}" class="line-chart">
          <!-- Area -->
          <path d={whAreaPathAcc()} fill="var(--color-income-dim)" />
          <!-- Line -->
          <path d={whLinePathAcc()} fill="none" stroke="var(--color-accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
          <!-- Dots -->
          {#each wealthHistorySorted as w, i}
            {@const x = WH_CHART_PAD + i * whStepXAcc}
            {@const y = WH_CHART_PAD + ((wealthMax - w.netWealth) / wealthRange) * (WH_CHART_H - WH_CHART_PAD * 2)}
            <circle cx={x} cy={y} r="2.5" fill="var(--color-accent)" stroke="var(--color-bg)" stroke-width="1">
              <title>{new Date(w.date + 'T00:00:00').toLocaleDateString('it-IT')}: {formatCents(w.netWealth)}</title>
            </circle>
          {/each}
        </svg>
      </div>
    {/if}
  </div>

  <!-- ── Account list ──────────────────────────────────────────────────── -->
  <div class="accounts-grid">
    {#each accounts as acc}
      <div
        class="account-card"
        class:account-card-selected={selectedAccountId === acc.id}
        onclick={() => selectAccount(acc.id)}
        onkeydown={(e) => { if (e.key === 'Enter') selectAccount(acc.id); }}
        role="button"
        tabindex="0"
        style="--accent-color: {acc.color}"
      >
        <div class="acct-top">
          <span class="acct-type-badge">{typeLabel(acc.type)}</span>
        </div>
        <span class="acct-name">{acc.name}</span>
        <span class="acct-balance">
          {#if latestBalancesMap.has(acc.id)}
            <span class="acct-balance-amount">{formatCents(latestBalancesMap.get(acc.id)!)}</span>
          {:else}
            <span class="acct-balance-none text-muted">—</span>
          {/if}
        </span>
        <div class="acct-actions">
          <span class="acct-btn" role="button" tabindex="0" onclick={(e) => { e.stopPropagation(); openEditAccount(acc); }} onkeydown={(e) => { if (e.key === 'Enter') { e.stopPropagation(); openEditAccount(acc); } }} aria-label="Modifica">[edit]</span>
          <span class="acct-btn acct-btn-del" role="button" tabindex="0" onclick={(e) => { e.stopPropagation(); deleteAccount(acc); }} onkeydown={(e) => { if (e.key === 'Enter') { e.stopPropagation(); deleteAccount(acc); } }} aria-label="Elimina">[del]</span>
        </div>
      </div>
    {/each}
  </div>

  <!-- ── Account detail panel ──────────────────────────────────────────── -->
  {#if selectedAccount}
    <div class="detail-panel">
      <div class="balance-hero" style="--accent-color: {selectedAccount.color}">
        <div class="balance-hero-left">
          <span class="balance-label">Saldo attuale</span>
          {#if currentBalance}
            <span class="balance-amount">{formatCents(currentBalance.balance)}</span>
            <span class="balance-date text-muted">al {new Date(currentBalance.date + 'T00:00:00').toLocaleDateString('it-IT')}</span>
          {:else}
            <span class="balance-amount text-muted">—</span>
            <span class="balance-date text-muted">Nessun saldo registrato</span>
          {/if}
        </div>
        <Button onclick={openAddBalance}>+ Registra Saldo</Button>
      </div>

      {#if sortedBalances.length >= 2}
        {@const path = balanceLinePath()}
        {@const areaPath = balanceAreaPath()}
        <div class="chart-card">
          <h3 class="section-title">Evoluzione del Saldo</h3>
          <svg viewBox="0 0 {CHART_W} {CHART_H + 20}" class="line-chart">
            {#if areaPath}
              <path d={areaPath} fill="var(--color-expense-dim)" />
            {/if}
            {#if path}
              <path d={path} fill="none" stroke={selectedAccount.color} stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
            {/if}
            {#each sortedBalances as b, i}
              {@const x = CHART_PAD + i * balStepX}
              {@const y = CHART_PAD + ((maxBal - b.balance) / balRange) * (CHART_H - CHART_PAD * 2)}
              <circle cx={x} cy={y} r="3" fill={selectedAccount.color} stroke="var(--color-bg)" stroke-width="1">
                <title>{new Date(b.date + 'T00:00:00').toLocaleDateString('it-IT')}: {formatCents(b.balance)}</title>
              </circle>
            {/each}
          </svg>
        </div>
      {/if}

      {#if monthlyDeltas.length > 0}
        <div class="chart-card">
          <h3 class="section-title">Variazioni Mensili</h3>
          <div class="delta-chart-container">
            <svg viewBox="0 0 {Math.max(monthlyDeltas.length * 50, 200)} 170" class="delta-chart">
              {#each monthlyDeltas as d, i}
                {@const barW = 28}
                {@const barGap = Math.max(8, Math.min(28, 400 / monthlyDeltas.length - barW))}
                {@const x = i * (barW + barGap) + 10}
                {@const delta = d.delta ?? 0}
                {@const absH = Math.abs(delta) / maxDelta * 130}
                {@const h = Math.max(3, absH)}
                {@const isPositive = delta >= 0}
                {@const y = isPositive ? 150 - h : 150}
                <rect x={x} y={y} width={barW} height={h}
                  fill={isPositive ? 'var(--color-positive)' : 'var(--color-negative)'} rx="0">
                  <title>{monthNamesShort[d.month - 1]} {d.year}: {formatCents(delta)}</title>
                </rect>
                <text x={x + barW / 2} y={164} text-anchor="middle" class="delta-label">{monthNamesShort[d.month - 1]}</text>
              {/each}
            </svg>
          </div>
        </div>
      {/if}

      <!-- ── Reconciliation statistics ───────────────────────────────── -->
      {#if reconciliation && reconciliation.deltas.length > 0}
        <div class="chart-card">
          <h3 class="section-title">Analisi Saldo</h3>
          <div class="recon-stats-grid">
            <div class="recon-stat">
              <span class="recon-stat-label">Saldo Iniziale</span>
              <span class="recon-stat-value">{formatCents(reconciliation.firstBalance!)}</span>
            </div>
            <div class="recon-stat">
              <span class="recon-stat-label">Saldo Attuale</span>
              <span class="recon-stat-value">{formatCents(reconciliation.latestBalance!)}</span>
            </div>
            <div class="recon-stat">
              <span class="recon-stat-label">Variazione Totale</span>
              <span class="recon-stat-value {reconciliation.totalChange! >= 0 ? 'text-positive' : 'text-negative'}">
                {formatCents(reconciliation.totalChange!)}
              </span>
            </div>
            <div class="recon-stat">
              <span class="recon-stat-label">Registrazioni</span>
              <span class="recon-stat-value">{reconciliation.balanceLogCount}</span>
            </div>
            <div class="recon-stat">
              <span class="recon-stat-label">Delta Medio</span>
              <span class="recon-stat-value text-muted">{reconAvgDelta !== null ? formatCents(Math.round(reconAvgDelta)) : '—'}</span>
            </div>
            <div class="recon-stat">
              <span class="recon-stat-label">Delta Medio (ass.)</span>
              <span class="recon-stat-value text-muted">{reconAbsAvgDelta !== null ? formatCents(Math.round(reconAbsAvgDelta)) : '—'}</span>
            </div>
            <div class="recon-stat">
              <span class="recon-stat-label">Delta Massimo</span>
              <span class="recon-stat-value">{reconMaxDelta !== null ? formatCents(reconMaxDelta) : '—'}</span>
            </div>
            <div class="recon-stat">
              <span class="recon-stat-label">Volatilità</span>
              <span class="recon-stat-value text-muted">{reconVolatility !== null ? formatCents(Math.round(reconVolatility)) : '—'}</span>
            </div>
          </div>
          <div class="recon-delta-table">
            <div class="recon-delta-table-scroll">
              <table>
                <thead>
                  <tr>
                    <th>Da</th>
                    <th>A</th>
                    <th>Giorni</th>
                    <th>Variazione</th>
                    <th>Giornaliero</th>
                  </tr>
                </thead>
                <tbody>
                  {#each reconciliation.deltas as d}
                    <tr>
                      <td>{new Date(d.fromDate + 'T00:00:00').toLocaleDateString('it-IT')}</td>
                      <td>{new Date(d.toDate + 'T00:00:00').toLocaleDateString('it-IT')}</td>
                      <td class="recon-td-num">{d.daysBetween}</td>
                      <td class="recon-td-num {d.delta >= 0 ? 'text-positive' : 'text-negative'}">{formatCents(d.delta)}</td>
                      <td class="recon-td-num text-muted">
                        {d.daysBetween > 0 ? formatCents(Math.round(d.delta / d.daysBetween)) : '—'}
                      </td>
                    </tr>
                  {/each}
                </tbody>
              </table>
            </div>
          </div>
        </div>
      {/if}

      <div class="log-table-card">
        <div class="log-table-header">
          <h3 class="section-title">Registrazioni Saldo</h3>
          <span class="log-count">{balances.length} registrazioni</span>
        </div>
        {#if balances.length === 0}
          <p class="empty-log text-muted">Nessuna registrazione. Aggiungi il primo saldo.</p>
        {:else}
          <div class="log-table">
            <div class="log-row log-row-header">
              <span class="log-cell log-date">Data</span>
              <span class="log-cell log-bal">Saldo</span>
              <span class="log-cell log-note">Nota</span>
              <span class="log-cell log-actions"></span>
            </div>
            {#each balances as log (log.id)}
              <div class="log-row">
                <span class="log-cell log-date">{new Date(log.date + 'T00:00:00').toLocaleDateString('it-IT')}</span>
                <span class="log-cell log-bal log-bal-value">{formatCents(log.balance)}</span>
                <span class="log-cell log-note">{log.note ?? '—'}</span>
                <span class="log-cell log-actions">
                  <button class="log-btn" onclick={() => openEditBalance(log)} aria-label="Modifica">[edit]</button>
                  <button class="log-btn log-btn-del" onclick={() => deleteBalance(log.id)} aria-label="Elimina">[del]</button>
                </span>
              </div>
            {/each}
          </div>
        {/if}
      </div>
    </div>
  {/if}
{/if}

<!-- ── Account modal ──────────────────────────────────────────────────── -->
{#if showAccountModal}
  <div class="modal-overlay" onclick={() => showAccountModal = false} role="presentation">
    <div class="modal" onclick={(e) => e.stopPropagation()} role="dialog" tabindex="-1" onkeydown={(e) => { if (e.key === 'Escape') showAccountModal = false; }}>
      <h3 class="modal-title">{editingAccount ? 'Modifica Conto' : 'Nuovo Conto'}</h3>

      <label class="field">
        <span class="field-label">Nome</span>
        <input type="text" class="field-input" bind:value={formName} placeholder="es. Intesa Sanpaolo" />
      </label>

      <label class="field">
        <span class="field-label">Tipo</span>
        <input
          type="text"
          class="field-input"
          bind:value={formType}
          placeholder="es. Conto Corrente, Carta, Contanti..."
        />
        {#if accountTypeSuggestions.length > 0}
          <div class="tag-suggestions">
            {#each accountTypeSuggestions as t}
              <button
                type="button"
                class="tag"
                class:tag-active={formType === t}
                onclick={() => formType = t}
              >
                {t}
              </button>
            {/each}
          </div>
        {/if}
      </label>

      <label class="field">
        <span class="field-label">Colore</span>
        <div class="color-picker-row">
          {#each ['#3399ff', '#ff7700', '#8b5cf6', '#ec4899', '#16a34a', '#14b8a6', '#6b7280', '#e4e4e8'] as c}
            <button
              class="color-swatch {formColor === c ? 'color-swatch-active' : ''}"
              style="background: {c}"
              onclick={() => formColor = c}
              aria-label={c}
            ></button>
          {/each}
        </div>
      </label>

      <div class="modal-actions">
        <Button variant="ghost" onclick={() => showAccountModal = false}>Annulla</Button>
        <Button onclick={saveAccount} disabled={!formName.trim() || formSaving}>
          {formSaving ? 'Salvataggio...' : editingAccount ? 'Salva' : 'Crea'}
        </Button>
      </div>
    </div>
  </div>
{/if}

<!-- ── Balance modal ──────────────────────────────────────────────────── -->
{#if showBalanceModal}
  <div class="modal-overlay" onclick={() => showBalanceModal = false} role="presentation">
    <div class="modal" onclick={(e) => e.stopPropagation()} role="dialog" tabindex="-1" onkeydown={(e) => { if (e.key === 'Escape') showBalanceModal = false; }}>
      <h3 class="modal-title">{editingBalance ? 'Modifica Saldo' : 'Registra Saldo'}</h3>

      <label class="field">
        <span class="field-label">Data</span>
        <input type="date" class="field-input" bind:value={formDate} />
      </label>

      <div class="field">
        <span class="field-label">Saldo</span>
        <AmountInput bind:value={formBalance} />
      </div>

      <label class="field">
        <span class="field-label">Nota (opzionale)</span>
        <input type="text" class="field-input" bind:value={formNote} placeholder="es. Saldo dopo stipendio" />
      </label>

      <div class="modal-actions">
        <Button variant="ghost" onclick={() => showBalanceModal = false}>Annulla</Button>
        <Button onclick={saveBalance} disabled={!formDate || formSaving}>
          {formSaving ? 'Salvataggio...' : editingBalance ? 'Salva' : 'Registra'}
        </Button>
      </div>
    </div>
  </div>
{/if}

<style>
  /* ── Page header ───────────────────────────────────────────────────────── */
  .page-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: var(--space-lg);
  }
  .page-title { font-size: var(--text-base); font-family: var(--font-body); }

  /* ── Loading / Error / Empty ────────────────────────────────────────────── */
  .loading { display: flex; flex-direction: column; align-items: center; gap: var(--space-md); padding: var(--space-2xl); color: var(--color-text-secondary); font-size: var(--text-sm); }
  .loading-text { font-family: var(--font-body); }
  .error-card { padding: var(--space-md); background: var(--color-surface); border: 1px solid var(--color-negative); border-radius: var(--radius-md); display: flex; flex-direction: column; gap: var(--space-sm); }
  .empty-state { display: flex; flex-direction: column; align-items: center; gap: var(--space-sm); padding: var(--space-2xl); background: var(--color-surface); border: 1px solid var(--color-border); border-radius: var(--radius-md); text-align: center; }
  .empty-symbol { color: var(--color-text-dim); font-family: var(--font-body); font-size: var(--text-lg); margin-bottom: var(--space-sm); }
  .empty-text { font-size: var(--text-sm); font-weight: 600; font-family: var(--font-body); }
  .empty-sub { font-size: var(--text-xs); font-family: var(--font-body); }

  /* ════════════════════════════════════════════════════════════════════════ */
  /* WEALTH OVERVIEW                                                         */
  /* ════════════════════════════════════════════════════════════════════════ */
  .wealth-section {
    padding: var(--space-lg);
    background: var(--color-surface);
    border: 1px solid var(--color-border);
    border-radius: var(--radius-md);
    margin-bottom: var(--space-lg);
  }

  .wealth-hero {
    text-align: center;
    padding-bottom: var(--space-lg);
    border-bottom: 1px solid var(--color-border);
    margin-bottom: var(--space-lg);
  }
  .wealth-hero-label {
    display: block;
    font-size: 10px;
    font-weight: 500;
    color: var(--color-text-secondary);
    text-transform: uppercase;
    letter-spacing: 0.05em;
    margin-bottom: var(--space-xs);
    font-family: var(--font-body);
  }
  .wealth-hero-amount {
    display: block;
    font-family: var(--font-body);
    font-weight: 700;
    font-size: var(--text-xl);
    margin-bottom: var(--space-xs);
  }
  .wealth-hero-sub {
    font-size: var(--text-sm);
    font-family: var(--font-body);
  }

  .wealth-title {
    font-size: var(--text-xs);
    font-weight: 600;
    margin-bottom: var(--space-md);
    font-family: var(--font-body);
  }

  .wealth-stacked-bar {
    display: flex;
    height: 6px;
    overflow: hidden;
    margin-bottom: var(--space-md);
    background: var(--color-border);
  }
  .wealth-bar-segment {
    height: 100%;
    transition: width 0.3s ease;
    min-width: 2px;
  }

  .wealth-type-list {
    display: flex;
    flex-direction: column;
    gap: var(--space-sm);
  }
  .wealth-type-row {
    display: grid;
    grid-template-columns: 1fr 2rem 1fr 7rem 3.5rem;
    align-items: center;
    gap: var(--space-sm);
    font-size: var(--text-xs);
  }
  .wealth-type-label { font-weight: 500; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-family: var(--font-body); }
  .wealth-type-count {
    font-size: 10px;
    color: var(--color-text-secondary);
    text-align: center;
    font-family: var(--font-body);
  }
  .wealth-type-bar-track { height: 12px; background: var(--color-border); overflow: hidden; }
  .wealth-type-bar-fill { height: 100%; transition: width 0.3s ease; min-width: 3px; }
  .wealth-type-amount { font-family: var(--font-body); font-weight: 600; text-align: right; font-size: var(--text-xs); }
  .wealth-type-pct { font-family: var(--font-body); color: var(--color-text-secondary); text-align: right; font-size: 10px; }

  /* ── Account grid ──────────────────────────────────────────────────────── */
  .accounts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: var(--space-md);
    margin-bottom: var(--space-lg);
  }

  .account-card {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
    padding: var(--space-md);
    background: var(--color-surface);
    border: 1px solid color-mix(in srgb, var(--color-border) 52%, transparent);
    border-left: 4px solid var(--accent-color);
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-sm);
    cursor: pointer;
    transition: border-color 0.18s, box-shadow 0.18s, transform 0.18s;
    text-align: left;
    font-family: var(--font-body);
    color: var(--color-text);
    width: 100%;
  }
  .account-card:hover { border-color: var(--accent-color); box-shadow: var(--shadow-md); transform: translateY(-2px); }
  .account-card-selected { border-color: var(--accent-color); background: var(--color-surface-raised); }

  .acct-top { display: flex; align-items: center; justify-content: space-between; margin-bottom: var(--space-xs); }
  .acct-type-badge { font-size: .7rem; font-weight: 600; color: var(--color-text-secondary); padding: 0.25rem 0.6rem; background: var(--color-surface-raised); border-radius: var(--radius-full); }
  .acct-name { font-weight: 650; font-size: var(--text-sm); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .acct-balance { margin-top: var(--space-xs); }
  .acct-balance-amount { font-family: var(--font-body); font-weight: 700; font-size: var(--text-sm); }
  .acct-balance-none { font-family: var(--font-body); font-size: var(--text-sm); }
  .acct-actions { display: flex; gap: var(--space-xs); margin-top: var(--space-xs); opacity: 0; transition: opacity 0.1s; }
  .account-card:hover .acct-actions { opacity: 1; }
  .acct-btn { background: none; border: 1px solid var(--color-border); color: var(--color-text-secondary); cursor: pointer; font-size: 10px; padding: 0.125rem 0.25rem; transition: color 0.1s, border-color 0.1s; font-family: var(--font-body); }
  .acct-btn:hover { color: var(--color-primary); border-color: var(--color-primary); }
  .acct-btn-del:hover { color: var(--color-negative); border-color: var(--color-negative); }

  /* ── Detail panel ──────────────────────────────────────────────────────── */
  .detail-panel { display: flex; flex-direction: column; gap: var(--space-md); }

  .balance-hero { display: flex; align-items: center; justify-content: space-between; padding: var(--space-lg); background: var(--color-surface); border: 1px solid var(--color-border); border-left: 4px solid var(--accent-color); border-radius: var(--radius-xl); box-shadow: var(--shadow-sm); }
  .balance-hero-left { display: flex; flex-direction: column; gap: 0.125rem; }
  .balance-label { font-size: 10px; font-weight: 500; color: var(--color-text-secondary); text-transform: uppercase; letter-spacing: 0.05em; font-family: var(--font-body); }
  .balance-amount { font-family: var(--font-body); font-weight: 700; font-size: var(--text-lg); }
  .balance-date { font-size: var(--text-xs); font-family: var(--font-body); }

  /* ── Charts ────────────────────────────────────────────────────────────── */
  .chart-card { padding: var(--space-lg); background: var(--color-surface); border: 1px solid var(--color-border); border-radius: var(--radius-xl); box-shadow: var(--shadow-sm); }
  .section-title { font-size: var(--text-sm); font-weight: 600; margin-bottom: var(--space-md); font-family: var(--font-body); }
  .line-chart { width: 100%; height: 200px; display: block; }
  .delta-chart-container { width: 100%; overflow-x: auto; }
  .delta-chart { width: 100%; height: 170px; display: block; min-width: 200px; }
  .delta-label { font-size: 9px; fill: var(--color-text-secondary); font-family: var(--font-body); }

  /* ── Balance log table ─────────────────────────────────────────────────── */
  .log-table-card { padding: var(--space-lg); background: var(--color-surface); border: 1px solid var(--color-border); border-radius: var(--radius-xl); box-shadow: var(--shadow-sm); }
  .log-table-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: var(--space-md); }
  .log-count { font-size: 10px; color: var(--color-text-secondary); font-weight: 500; font-family: var(--font-body); }
  .empty-log { font-size: var(--text-xs); text-align: center; padding: var(--space-md); font-family: var(--font-body); }
  .log-table { display: flex; flex-direction: column; }
  .log-row { display: grid; grid-template-columns: 7rem 1fr 1fr 5rem; gap: var(--space-sm); padding: 0.4rem 0; border-bottom: 1px solid var(--color-border); font-size: var(--text-xs); align-items: center; }
  .log-row:last-child { border-bottom: none; }
  .log-row-header { font-size: 10px; font-weight: 600; color: var(--color-text-secondary); text-transform: uppercase; letter-spacing: 0.05em; border-bottom: 2px solid var(--color-border); padding: 0.3rem 0; font-family: var(--font-body); }
  .log-date { font-family: var(--font-body); color: var(--color-text-secondary); }
  .log-bal { font-family: var(--font-body); font-weight: 600; }
  .log-bal-value { font-size: var(--text-xs); }
  .log-note { color: var(--color-text-secondary); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-family: var(--font-body); }
  .log-actions { display: flex; gap: var(--space-xs); justify-content: flex-end; }
  .log-btn { background: none; border: 1px solid var(--color-border); color: var(--color-text-secondary); cursor: pointer; font-size: 10px; padding: 0.125rem 0.25rem; transition: color 0.1s, border-color 0.1s; font-family: var(--font-body); }
  .log-btn:hover { color: var(--color-primary); border-color: var(--color-primary); }
  .log-btn-del:hover { color: var(--color-negative); border-color: var(--color-negative); }

  /* ── Tag suggestions ──────────────────────────────────────────────────── */
  .tag-suggestions {
    display: flex;
    flex-wrap: wrap;
    gap: var(--space-xs);
    margin-top: var(--space-xs);
  }
  .tag {
    padding: 0.2rem 0.5rem;
    font-size: 10px;
    font-weight: 500;
    border: 1px solid var(--color-border);
    background: var(--color-surface);
    color: var(--color-text-secondary);
    cursor: pointer;
    transition: all 0.1s;
    font-family: var(--font-body);
    line-height: 1.4;
  }
  .tag:hover {
    border-color: var(--color-primary);
    color: var(--color-primary);
  }
  .tag-active {
    background: var(--color-primary);
    color: var(--color-bg);
    border-color: var(--color-primary);
  }
  .tag-active:hover {
    color: var(--color-bg);
  }

  /* ── Modal ──────────────────────────────────────────────────────────────── */
  .modal-overlay { position: fixed; inset: 0; background: rgba(0, 0, 0, 0.6); display: flex; align-items: center; justify-content: center; z-index: 200; padding: var(--space-md); }
  .modal { width: 100%; max-width: 420px; background: var(--color-surface); border: 1px solid var(--color-border); border-radius: var(--radius-md); padding: var(--space-xl); display: flex; flex-direction: column; gap: var(--space-md); }
  .modal-title { font-size: var(--text-base); font-weight: 600; font-family: var(--font-body); }
  .field { display: flex; flex-direction: column; gap: 0.25rem; }
  .field-label { font-size: 10px; font-weight: 500; color: var(--color-text-secondary); text-transform: uppercase; letter-spacing: 0.05em; font-family: var(--font-body); }
  .field-input { padding: 0.4rem 0.5rem; font-size: var(--text-xs); border: 1px solid var(--color-border); border-radius: var(--radius-md); background: var(--color-bg); color: var(--color-text); font-family: var(--font-body); outline: none; transition: border-color 0.1s; }
  .field-input:focus { border-color: var(--color-primary); }
  .color-picker-row { display: flex; gap: var(--space-xs); flex-wrap: wrap; }
  .color-swatch { width: 28px; height: 28px; border: 2px solid transparent; cursor: pointer; transition: border-color 0.1s; }
  .color-swatch:hover { border-color: var(--color-text); }
  .color-swatch-active { border-color: var(--color-text); }
  .modal-actions { display: flex; justify-content: flex-end; gap: var(--space-sm); margin-top: var(--space-sm); }

  /* ── Wealth chart section ──────────────────────────────────────────────── */
  .wealth-chart-section {
    margin-top: var(--space-lg);
    padding-top: var(--space-lg);
    border-top: 1px solid var(--color-border);
  }

  /* ── Reconciliation statistics ─────────────────────────────────────────── */
  .recon-stats-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: var(--space-md);
    margin-bottom: var(--space-lg);
  }
  .recon-stat {
    display: flex;
    flex-direction: column;
    gap: 0.125rem;
  }
  .recon-stat-label {
    font-size: 10px;
    font-weight: 500;
    color: var(--color-text-secondary);
    text-transform: uppercase;
    letter-spacing: 0.05em;
    font-family: var(--font-body);
  }
  .recon-stat-value {
    font-family: var(--font-body);
    font-weight: 600;
    font-size: var(--text-xs);
  }
  .recon-delta-table {
    font-size: var(--text-xs);
  }
  .recon-delta-table-scroll {
    overflow-x: auto;
  }
  .recon-delta-table table {
    width: 100%;
    border-collapse: collapse;
    font-family: var(--font-body);
  }
  .recon-delta-table th {
    text-align: left;
    font-size: 10px;
    font-weight: 600;
    color: var(--color-text-secondary);
    text-transform: uppercase;
    letter-spacing: 0.05em;
    padding: 0.3rem 0.5rem;
    border-bottom: 2px solid var(--color-border);
  }
  .recon-delta-table td {
    padding: 0.3rem 0.5rem;
    border-bottom: 1px solid var(--color-border);
    font-family: var(--font-body);
  }
  .recon-td-num {
    text-align: right;
  }

  /* ── Responsive ─────────────────────────────────────────────────────────── */
  @media (max-width: 640px) {
    .accounts-grid { grid-template-columns: 1fr 1fr; }
    .balance-hero { flex-direction: column; align-items: flex-start; gap: var(--space-md); }
    .log-row { grid-template-columns: 6rem 1fr 4rem; }
    .log-note { display: none; }
    .wealth-type-row { grid-template-columns: 1fr 2rem 5rem; }
    .wealth-type-bar-track { display: none; }
    .wealth-type-pct { display: none; }
    .recon-stats-grid { grid-template-columns: repeat(2, 1fr); }
  }
</style>
