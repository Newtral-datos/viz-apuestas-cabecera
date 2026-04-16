<script>
  import Hero from './lib/Hero.svelte';
</script>

<main>
  <Hero />
</main>

<style>
  :global(*, *::before, *::after) { box-sizing: border-box; margin: 0; padding: 0; }
  :global(html) { scroll-behavior: smooth; }
  :global(body) {
    background: #ffffff;
    color: #0f172a;
    font-family: 'Inter', system-ui, -apple-system, sans-serif;
    overflow-x: hidden;
  }
  :global(::-webkit-scrollbar) { width: 6px; }
  :global(::-webkit-scrollbar-track) { background: #f4f6fb; }
  :global(::-webkit-scrollbar-thumb) { background: #cbd5e1; border-radius: 3px; }

  main { display: flex; flex-direction: column; }

</style>
