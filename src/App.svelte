<script>
  import './app.css';

  const STORAGE_KEY = 'bacon-calc-state';
  const THEME_KEY = 'bacon-theme';

  // Fixed cure ratios — these don't change batch to batch.
  const RATIOS = [
    { id: 'salt', label: 'Sea salt', pct: 2.5, note: 'The base cure.' },
    { id: 'sugar', label: 'Demerara sugar', pct: 2, note: 'Takes the edge off the salt.' },
    { id: 'cure2', label: 'Prague Powder #2', pct: 0.25, note: 'Sodium nitrite + nitrate blend. Weigh this one carefully.' },
  ];

  const SPICES = [
    { label: 'Core', note: 'Black and pink peppercorns, cracked.' },
    { label: 'Winter', note: 'Cinnamon, cloves, and allspice, whole — allspice gently cracked open.' },
    { label: 'Summer', note: '1 clove of garlic, smashed, plus a shake of chilli flakes.' },
  ];

  const DIRECTIONS = [
    'Vacuum seal, or seal in a ziploc bag with the air pushed out.',
    'Turn it over daily in the fridge for 5–7 days.',
    'Rinse thoroughly and pat dry.',
    'Air dry, uncovered in the fridge, for 1–2 days before cooking.',
  ];

  function loadState() {
    try {
      const saved = JSON.parse(localStorage.getItem(STORAGE_KEY));
      return { weight: saved?.weight ?? 1000, unit: saved?.unit ?? 'g' };
    } catch {
      return { weight: 1000, unit: 'g' };
    }
  }

  const initial = loadState();
  let weight = $state(initial.weight);
  let unit = $state(initial.unit);

  $effect(() => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify({ weight, unit }));
  });

  const GRAMS_PER_UNIT = { g: 1, kg: 1000, lb: 453.592 };

  let weightInGrams = $derived(weight * GRAMS_PER_UNIT[unit]);

  function amountFor(pct) {
    return Math.round(weightInGrams * (pct / 100) * 10) / 10;
  }

  let totalMix = $derived(RATIOS.reduce((sum, i) => sum + amountFor(i.pct), 0));

  function resetWeight() {
    weight = 1000;
    unit = 'g';
  }

  // theme toggle
  let theme = $state('brunch');
  function applyTheme(next, persist = false) {
    theme = next;
    document.documentElement.dataset.theme = next;
    const colours = next === 'griddle' ? { paper: '#22140f' } : { paper: '#fff3e4' };
    const themeColor = document.getElementById('theme-color');
    if (themeColor) themeColor.content = colours.paper;
    if (persist) localStorage.setItem(THEME_KEY, next);
  }
  $effect(() => {
    const saved = localStorage.getItem(THEME_KEY);
    const systemDark = window.matchMedia('(prefers-color-scheme: dark)');
    applyTheme(saved || (systemDark.matches ? 'griddle' : 'brunch'));
    const onChange = (e) => {
      if (!localStorage.getItem(THEME_KEY)) applyTheme(e.matches ? 'griddle' : 'brunch');
    };
    systemDark.addEventListener('change', onChange);
    return () => systemDark.removeEventListener('change', onChange);
  });
</script>

<div class="wrap">
  <header class="site-header">
    <a class="wordmark" href="https://laurencewalshe.dev/">bacon<span class="dot">.</span></a>
    <div class="theme-sampler" aria-label="Colour mode">
      <button type="button" aria-pressed={theme === 'brunch'} onclick={() => applyTheme('brunch', true)}>Brunch</button>
      <button type="button" aria-pressed={theme === 'griddle'} onclick={() => applyTheme('griddle', true)}>Griddle</button>
    </div>
  </header>

  <span class="eyebrow">Cure ratio calculator</span>
  <h1>Weigh the belly, cure it.<br />Never lose this recipe again.</h1>
  <p class="lede">Enter your pork belly weight and get exact sea salt, demerara, and Prague #2 amounts. Your weight is remembered, so you never have to go digging for this recipe again.</p>

  <div class="panel">
    <h2>Pork belly weight</h2>
    <p class="weight-note">Rind off, trimmed — weigh it after trimming, not before.</p>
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
    <h2>The cure</h2>
    <div class="ratio-static">
      {#each RATIOS as ing}
        <div class="ratio-item">
          <span>
            <span class="name">{ing.label}</span>
            <span class="note">{ing.note}</span>
          </span>
          <span class="pct">{ing.pct}%</span>
        </div>
      {/each}
    </div>
  </div>

  <div class="panel">
    <h2>Spices — unweighed, eyeball it</h2>
    <div class="spice-list">
      {#each SPICES as s}
        <div class="spice-row">
          <span class="spice-label spice-{s.label.toLowerCase()}">{s.label}</span>
          <span>{s.note}</span>
        </div>
      {/each}
    </div>
  </div>

  <div class="panel">
    <h2>Directions</h2>
    <ol class="directions">
      {#each DIRECTIONS as step}
        <li>{step}</li>
      {/each}
    </ol>
  </div>

  <div class="panel results">
    <div class="results-head">
      <h2>Your recipe</h2>
      <span class="weight-badge">{weightInGrams.toLocaleString()}g belly</span>
    </div>
    <div class="result-list">
      {#each RATIOS as ing}
        <div class="result-row">
          <span>{ing.label} ({ing.pct}%)</span>
          <span class="amount">{amountFor(ing.pct)}g</span>
        </div>
      {/each}
    </div>
    <div class="result-total">
      <span>Total cure mix</span>
      <span>{Math.round(totalMix * 10) / 10}g</span>
    </div>
  </div>

  <div class="actions">
    <button class="button" onclick={resetWeight}>Reset weight</button>
    <a class="button button-ghost" href="https://github.com/ProDigresser/bacon/issues" target="_blank" rel="noopener noreferrer">Leave a review</a>
  </div>

  <div class="warning">
    <strong>Weigh Prague Powder #2 precisely.</strong> It's a sodium nitrite + sodium nitrate blend — not interchangeable with Cure #1 or table salt. Use a scale accurate to 0.1g, cure in the fridge (≈2–4°C) for the time appropriate to your belly's thickness, and rinse before cooking. Cross-check against a trusted curing reference before relying on this for a first cure.
  </div>

  <footer>
    <span>bacon.laurencewalshe.dev</span>
  </footer>
</div>
