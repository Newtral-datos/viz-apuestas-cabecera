<script>
  import { onMount } from 'svelte';
  import { tweened } from 'svelte/motion';
  import { cubicOut } from 'svelte/easing';
  import data from '../data.json';

  const { stats } = data;

  const OPT = { duration: 2000, easing: cubicOut };
  const t0 = tweened(0, OPT);
  const t1 = tweened(0, OPT);
  const t2 = tweened(0, OPT);

  const counters = [
    {
      label: 'locales de apuestas y salones de juego geolocalizados en España',
      store: t0, target: stats.totalLocales,
      fmt: v => Math.round(v).toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.'),
      prefix: '', suffix: '',
    },
    {
      label: 'distancia mediana entre un local y el colegio más cercano',
      store: t1, target: stats.distMediana,
      fmt: v => Math.round(v).toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.'),
      prefix: '', suffix: '\u00a0m',
    },
    {
      label: 'tiene un centro educativo a 250 metros o menos',
      store: t2, target: stats.pctMenos250,
      fmt: v => Math.round(v).toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.'),
      prefix: '', suffix: '%',
    },
  ];

  let visible = false;
  let el;

  onMount(() => {
    const obs = new IntersectionObserver(([e]) => {
      if (e.isIntersecting && !visible) {
        visible = true;
        t0.set(counters[0].target);
        t1.set(counters[1].target);
        t2.set(counters[2].target);
      }
    }, { threshold: 0.3 });
    obs.observe(el);
    return () => obs.disconnect();
  });
</script>

<section bind:this={el}>
  <h1>Las casas de <em>apuestas</em>,<br>a metros de los <em>colegios</em></h1>
  <p class="lead">
    Hemos geolocalizado los 8.666 locales de apuestas de España, los hemos cruzado con los 34.921 centros educativos del Ministerio de Educación y hemos analizado las normativas autonómicas. Estos son los resultados.
  </p>

  <div class="stats">
    {#each [[counters[0], $t0], [counters[1], $t1], [counters[2], $t2]] as [c, val], i}
      <div class="stat" class:visible style="transition-delay:{i*150}ms">
        <div class="stat-number">
          {#if c.prefix}<span class="prefix">{c.prefix}</span>{/if}
          <span class="num">{c.fmt(val)}</span>
          {#if c.suffix}<span class="suffix">{c.suffix}</span>{/if}
        </div>
        <div class="stat-label">{c.label}</div>
      </div>
    {/each}
  </div>

  <div class="scroll-hint">
    <span>Explora los datos</span>
    <svg width="16" height="24" viewBox="0 0 16 24" fill="none">
      <path d="M8 4v16M2 14l6 6 6-6" stroke="#01f3b3" stroke-width="1.5" stroke-linecap="round"/>
    </svg>
  </div>
</section>

<style>
  section {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 4rem 2rem;
    background: #ffffff;
    position: relative;
    overflow: hidden;
  }

  h1 {
    font-size: clamp(1.9rem, 4vw, 3.2rem);
    font-weight: 800;
    line-height: 1.1;
    color: #0f172a;
    margin-bottom: 1.5rem;
    max-width: 700px;
  }

  h1 em { font-style: normal; color: #01f3b3; }

  .lead {
    font-size: clamp(0.78rem, 1.1vw, 0.88rem);
    color: #494949;
    max-width: 540px;
    line-height: 1.7;
    margin-bottom: 4rem;
  }

  .stats {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1.5rem;
    width: 100%;
    max-width: 900px;
    margin-bottom: 4rem;
  }

  .stat {
    background: #fff;
    border: 1px solid #e2e8f0;
    border-radius: 16px;
    padding: 1.8rem 1.5rem;
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease, box-shadow 0.2s, border-color 0.2s;
    box-shadow: 0 1px 3px rgba(0,0,0,0.04);
  }

  .stat.visible { opacity: 1; transform: translateY(0); }
  .stat:nth-child(2) { transition-delay: 0.15s; }
  .stat:nth-child(3) { transition-delay: 0.3s; }
  .stat:hover { box-shadow: 0 4px 16px rgba(5,150,105,0.1); border-color: #a7f3d0; }

  .stat-number {
    font-size: clamp(2rem, 4vw, 3rem);
    font-weight: 800;
    color: #01f3b3;
    line-height: 1;
    margin-bottom: 0.6rem;
    display: flex;
    align-items: baseline;
    justify-content: center;
    gap: 0.12em;
  }

  .prefix { font-size: 0.45em; color: #494949; }
  .suffix { font-size: 0.5em; color: #494949; }

  .stat-label { font-size: 0.82rem; color: #494949; line-height: 1.4; }

  .scroll-hint {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    color: #494949;
    font-size: 0.72rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    animation: bob 2s ease-in-out infinite;
  }

  @keyframes bob {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(6px); }
  }
</style>
