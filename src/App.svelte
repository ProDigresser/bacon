<script>
  import './app.css';

  const STORAGE_KEY = 'bacon-calc-state';
  const THEME_KEY = 'bacon-theme';

  // Fixed cure ratios – these don't change batch to batch.
  const RATIOS = [
    { id: 'salt', label: 'Sea salt', pct: 2.5, note: 'The base cure.' },
    { id: 'sugar', label: 'Demerara sugar', pct: 2, note: 'Takes the edge off the salt.' },
    { id: 'cure2', label: 'Prague Powder #2', pct: 0.25, note: 'Sodium nitrite + nitrate blend. Weigh this one carefully.' },
  ];

  const SPICES = [
    { label: 'Core', note: 'Black and pink peppercorns, cracked.' },
    { label: 'Winter', note: 'Cinnamon, cloves, and allspice, whole – allspice gently cracked open.' },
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

  // Reveal the new theme in a circle growing out from the clicked button.
  function pickTheme(next, event) {
    const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    if (next === theme || !document.startViewTransition || reduceMotion) {
      applyTheme(next, true);
      return;
    }
    const rect = event.currentTarget.getBoundingClientRect();
    const x = rect.left + rect.width / 2;
    const y = rect.top + rect.height / 2;
    const radius = Math.hypot(Math.max(x, innerWidth - x), Math.max(y, innerHeight - y));
    const transition = document.startViewTransition(() => applyTheme(next, true));
    transition.ready.then(() => {
      document.documentElement.animate(
        { clipPath: [`circle(0 at ${x}px ${y}px)`, `circle(${radius}px at ${x}px ${y}px)`] },
        { duration: 500, easing: 'cubic-bezier(.4, 0, .2, 1)', pseudoElement: '::view-transition-new(root)' },
      );
    });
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
      <button type="button" aria-pressed={theme === 'brunch'} onclick={(e) => pickTheme('brunch', e)}>Brunch</button>
      <button type="button" aria-pressed={theme === 'griddle'} onclick={(e) => pickTheme('griddle', e)}>Griddle</button>
    </div>
  </header>

  <span class="eyebrow">Cure ratio calculator</span>
  <h1>Weigh the belly, cure it.<br />Never lose this recipe again.</h1>
  <p class="lede">Enter your pork belly weight and get exact sea salt, demerara, and Prague #2 amounts. Your weight is remembered, so you never have to go digging for this recipe again.</p>

  <div class="panel">
    <h2>Pork belly weight</h2>
    <p class="weight-note">Rind off, trimmed – weigh it after trimming, not before.</p>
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
    <h2>Spices – unweighed, eyeball it</h2>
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
    <strong>Weigh Prague Powder #2 precisely.</strong> It's a sodium nitrite + sodium nitrate blend – not interchangeable with Cure #1 or table salt. Use a scale accurate to 0.1g, cure in the fridge (≈2–4°C) for the time appropriate to your belly's thickness, and rinse before cooking. Cross-check against a trusted curing reference before relying on this for a first cure.
  </div>

  <footer>
    <span>bacon.laurencewalshe.dev</span>
    <a class="svelte-credit" href="https://svelte.dev" target="_blank" rel="noopener noreferrer">
      Built with Svelte
      <svg viewBox="0 0 107 128" aria-hidden="true">
        <path d="M94.1566,22.8189c-10.4-14.8851-30.94-19.2971-45.7914-9.8348L22.2825,29.6078A29.9234,29.9234,0,0,0,8.7639,49.6506a31.5136,31.5136,0,0,0,3.1076,20.2318A30.0061,30.0061,0,0,0,7.3953,81.0653a31.8886,31.8886,0,0,0,5.4473,24.1157c10.4022,14.8865,30.9423,19.2966,45.7914,9.8348L84.7167,98.3921A29.9177,29.9177,0,0,0,98.2353,78.3493,31.5263,31.5263,0,0,0,95.13,58.117a30,30,0,0,0,4.4743-11.1824,31.88,31.88,0,0,0-5.4473-24.1157" fill="var(--pink)" />
        <path d="M45.8171,106.5815A20.7182,20.7182,0,0,1,23.58,98.3389a19.1739,19.1739,0,0,1-3.2766-14.5025,18.1886,18.1886,0,0,1,.6233-2.4357l.4912-1.4978,1.3363.9815a33.6443,33.6443,0,0,0,10.203,5.0978l.9694.2941-.0893.9675a5.8474,5.8474,0,0,0,1.052,3.8781,6.2389,6.2389,0,0,0,6.6952,2.485,5.7449,5.7449,0,0,0,1.6021-.7041L69.27,76.281a5.4306,5.4306,0,0,0,2.4506-3.631,5.7948,5.7948,0,0,0-.9875-4.3712,6.2436,6.2436,0,0,0-6.6978-2.4864,5.7427,5.7427,0,0,0-1.6.7036l-9.9532,6.3449a19.0329,19.0329,0,0,1-5.2965,2.3259,20.7181,20.7181,0,0,1-22.2368-8.2427,19.1725,19.1725,0,0,1-3.2766-14.5024,17.9885,17.9885,0,0,1,8.13-12.0513L55.8833,23.7472a19.0038,19.0038,0,0,1,5.3-2.3287A20.7182,20.7182,0,0,1,83.42,29.6611a19.1739,19.1739,0,0,1,3.2766,14.5025,18.4,18.4,0,0,1-.6233,2.4357l-.4912,1.4978-1.3356-.98a33.6175,33.6175,0,0,0-10.2037-5.1l-.9694-.2942.0893-.9675a5.8588,5.8588,0,0,0-1.052-3.878,6.2389,6.2389,0,0,0-6.6952-2.485,5.7449,5.7449,0,0,0-1.6021.7041L37.73,51.719a5.4218,5.4218,0,0,0-2.4487,3.63,5.7862,5.7862,0,0,0,.9856,4.3717,6.2437,6.2437,0,0,0,6.6978,2.4864,5.7652,5.7652,0,0,0,1.602-.7041l9.9519-6.3425a18.978,18.978,0,0,1,5.2959-2.3278,20.7181,20.7181,0,0,1,22.2368,8.2427,19.1725,19.1725,0,0,1,3.2766,14.5024,17.9977,17.9977,0,0,1-8.13,12.0532L51.1167,104.2528a19.0038,19.0038,0,0,1-5.3,2.3287" fill="var(--paper)" />
      </svg>
    </a>
  </footer>
</div>
