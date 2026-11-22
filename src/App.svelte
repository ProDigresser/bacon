<script>
  import './app.css';

  const STORAGE_KEY = 'bacon-calc-state';
  const THEME_KEY = 'bacon-theme';

  const defaults = {
    weight: 1000,
    unit: 'g',
    core: [
      { id: 'salt', label: 'Kosher salt', pct: 2.5, note: 'The base cure.' },
      { id: 'sugar', label: 'Brown sugar', pct: 1, note: 'Balances the salt.' },
      { id: 'cure1', label: 'Cure #1 (Prague Powder #1)', pct: 0.25, note: '6.25% sodium nitrite blend. Weigh this one carefully.' },
    ],
    extras: [
      { id: 'pepper', label: 'Cracked black pepper', pct: 0.5, note: '', on: false },
      { id: 'maple', label: 'Maple syrup', pct: 2, note: 'Swap sugar for this, or use both.', on: false },
      { id: 'garlic', label: 'Garlic powder', pct: 0.3, note: '', on: false },
    ],
  };

  function loadState() {
    try {
      const saved = JSON.parse(localStorage.getItem(STORAGE_KEY));
      if (!saved) return structuredClone(defaults);
      return {
        weight: saved.weight ?? defaults.weight,
        unit: saved.unit ?? defaults.unit,
        core: defaults.core.map((d) => ({ ...d, pct: saved.core?.find((s) => s.id === d.id)?.pct ?? d.pct })),
        extras: defaults.extras.map((d) => ({
          ...d,
          pct: saved.extras?.find((s) => s.id === d.id)?.pct ?? d.pct,
          on: saved.extras?.find((s) => s.id === d.id)?.on ?? d.on,
        })),
      };
    } catch {
      return structuredClone(defaults);
    }
  }

  let weight = $state(0);
  let unit = $state('g');
  let core = $state([]);
  let extras = $state([]);

  const initial = loadState();
  weight = initial.weight;
  unit = initial.unit;
  core = initial.core;
  extras = initial.extras;

  $effect(() => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify({ weight, unit, core, extras }));
  });

  const GRAMS_PER_UNIT = { g: 1, kg: 1000, lb: 453.592 };

  let weightInGrams = $derived(weight * GRAMS_PER_UNIT[unit]);

  function amountFor(pct) {
    return Math.round(weightInGrams * (pct / 100) * 10) / 10;
  }

  let activeExtras = $derived(extras.filter((e) => e.on && e.pct > 0));

  let totalMix = $derived(
    core.reduce((sum, i) => sum + amountFor(i.pct), 0) +
      activeExtras.reduce((sum, i) => sum + amountFor(i.pct), 0)
  );

  function reset() {
    const d = structuredClone(defaults);
    weight = d.weight;
    unit = d.unit;
    core = d.core;
    extras = d.extras;
  }

  // theme toggle, same mechanic as the main site
  let theme = $state('lavender');
  function applyTheme(next, persist = false) {
    theme = next;
    document.documentElement.dataset.theme = next;
    const colours = next === 'forest'
      ? { paper: '#12352b', ink: '#edf4e9' }
      : { paper: '#f7f3fb', ink: '#292342' };
    const themeColor = document.getElementById('theme-color');
    if (themeColor) themeColor.content = colours.paper;
    if (persist) localStorage.setItem(THEME_KEY, next);
  }
  $effect(() => {
    const saved = localStorage.getItem(THEME_KEY);
    const systemDark = window.matchMedia('(prefers-color-scheme: dark)');
    applyTheme(saved || (systemDark.matches ? 'forest' : 'lavender'));
    const onChange = (e) => {
      if (!localStorage.getItem(THEME_KEY)) applyTheme(e.matches ? 'forest' : 'lavender');
    };
    systemDark.addEventListener('change', onChange);
    return () => systemDark.removeEventListener('change', onChange);
  });
</script>

<div class="wrap">
  <header class="site-header">
    <a class="wordmark" href="https://laurencewalshe.dev/">bacon<span>.</span></a>
    <div class="theme-sampler" aria-label="Colour mode">
      <button type="button" aria-pressed={theme === 'lavender'} onclick={() => applyTheme('lavender', true)}>Light</button>
      <button type="button" aria-pressed={theme === 'forest'} onclick={() => applyTheme('forest', true)}>Dark</button>
    </div>
  </header>

  <p class="eyebrow">Cure ratio calculator</p>
  <h1>Weigh the belly,<br />get the cure.</h1>
  <p class="lede">Enter your pork belly weight and get exact salt, sugar, and cure #1 amounts, scaled to ratio. Your ratios are remembered for next time, so you never have to dig this page out of your notes again.</p>

  <div class="panel">
    <h2>Pork belly weight</h2>
    <div class="weight-row">
      <input type="number" min="0" step="1" bind:value={weight} aria-label="Weight" />
      <select bind:value={unit} aria-label="Unit">
        <option value="g">grams</option>
        <option value="kg">kilograms</option>
        <option value="lb">pounds</option>
      </select>
    </div>
  </div>

  <div class="panel">
    <h2>Core cure (always applied)</h2>
    <div class="ratio-list">
      {#each core as ing}
        <div class="ratio-row">
          <span></span>
          <label for={`pct-${ing.id}`}>
            {ing.label}
            {#if ing.note}<span class="note">{ing.note}</span>{/if}
          </label>
          <input id={`pct-${ing.id}`} type="number" min="0" step="0.05" bind:value={ing.pct} />
        </div>
      {/each}
    </div>
  </div>

  <div class="panel">
    <h2>Optional extras</h2>
    <div class="ratio-list">
      {#each extras as ing}
        <div class="ratio-row extra" class:on={ing.on}>
          <input id={`on-${ing.id}`} type="checkbox" bind:checked={ing.on} />
          <label for={`on-${ing.id}`}>
            {ing.label}
            {#if ing.note}<span class="note">{ing.note}</span>{/if}
          </label>
          <input id={`pct-${ing.id}`} type="number" min="0" step="0.05" bind:value={ing.pct} disabled={!ing.on} aria-label={`${ing.label} percent`} />
        </div>
      {/each}
    </div>
  </div>

  <div class="panel results">
    <h2>Your recipe — {weightInGrams.toLocaleString()}g belly</h2>
    {#each core as ing}
      <div class="result-row">
        <span>{ing.label} ({ing.pct}%)</span>
        <span class="amount">{amountFor(ing.pct)}g</span>
      </div>
    {/each}
    {#each activeExtras as ing}
      <div class="result-row">
        <span>{ing.label} ({ing.pct}%)</span>
        <span class="amount">{amountFor(ing.pct)}g</span>
      </div>
    {/each}
    <div class="result-total">
      <span>Total cure mix</span>
      <span>{Math.round(totalMix * 10) / 10}g</span>
    </div>
  </div>

  <button class="button" onclick={reset}>Reset to defaults</button>

  <div class="warning">
    <strong>Weigh cure #1 precisely.</strong> These are standard home-curing ratios (salt 2.5%, sugar 1%, cure #1 0.25% of meat weight), not a substitute for a trusted curing reference. Use a scale accurate to 0.1g for cure #1, cure in the fridge (≈2–4°C) for the recommended time for your belly's thickness, and rinse before cooking. Cross-check against a source like Ruhlman's <em>Charcuterie</em> or your local food-safety guidance before relying on this for a first cure.
  </div>

  <footer>
    <span>bacon.laurencewalshe.dev</span>
  </footer>
</div>
