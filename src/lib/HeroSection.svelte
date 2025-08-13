<script lang="ts">
  import { onMount } from 'svelte';
  import { cubicOut } from 'svelte/easing';
  import { tweened } from 'svelte/motion';
  let scrollY = 0;
  let y1 = tweened(0, { duration: 400, easing: cubicOut });
  let y2 = tweened(0, { duration: 400, easing: cubicOut });

  function handleScroll() {
    scrollY = window.scrollY;
    y1.set(-scrollY * (50 / 300));
    y2.set(scrollY * (50 / 300));
  }

  onMount(() => {
    window.addEventListener('scroll', handleScroll);
    // Remove Spline watermark if present
    const removeWatermark = () => {
      const watermark = document.querySelector('a.spline-watermark');
      if (watermark) {
        watermark.remove();
      }
    };
    removeWatermark();
    setTimeout(removeWatermark, 2000);
    setTimeout(removeWatermark, 5000);
    return () => window.removeEventListener('scroll', handleScroll);
  });
</script>

<style>
  .font-orbitron {
    font-family: 'Orbitron', sans-serif;
  }
  .hero-bg {
    position: absolute;
    inset: 0;
    width: 100vw;
    height: 100vh;
    background: #000;
    z-index: 10;
  }
  .hero-content {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    z-index: 20;
    pointer-events: none;
    width: 100vw;
    padding-bottom: 2rem;
    display: flex;
    justify-content: center;
    align-items: flex-end;
  }
  .text-reveal {
    display: inline-block;
    overflow: hidden;
    white-space: nowrap;
    animation: slideIn 1s cubic-bezier(0.77,0,0.175,1) 1.2s both;
  }
  @keyframes slideIn {
    from { transform: translateY(30px); opacity: 0; }
    to { transform: translateY(0); opacity: 1; }
  }
  .fade-scale {
    display: inline-block;
    opacity: 0;
    transform: scale(0.8);
    animation: fadeScaleIn 0.8s cubic-bezier(0.77,0,0.175,1) 1.6s both;
  }
  @keyframes fadeScaleIn {
    to { opacity: 1; transform: scale(1); }
  }
</style>

<section class="min-h-screen flex items-end justify-center relative overflow-hidden bg-black font-orbitron ">
  <!-- Full Screen 3D Model Background -->
  <div class="hero-bg">
    <iframe
      src="https://my.spline.design/nexbotrobotcharacterconcept-Ck0wH1GvI4lMgScsQVKwqtHg/"
      width="100%"
      height="100%"
      class="w-full h-full border-none"
      title="xSpecies AI 3D Robot Character"
      loading="eager"
      style="border: none; background: #000000;"
    ></iframe>
  </div>

  <div class="hero-content font-orbitron">
    <div class="max-w-7xl w-full">
      <div class="flex flex-col items-center justify-end text-center space-y-6 lg:space-y-8 font-orbitron">
        <div class="space-y-4 lg:space-y-6">
          <h1 class="text-3xl sm:text-4xl md:text-5xl lg:text-6xl xl:text-7xl font-bold leading-tight tracking-tight text-black dark:text-white">
            <span class="text-reveal">Advanced AI Solutions for</span>
            <span class="fade-scale block sm:inline text-black dark:text-white">Enterprise Innovation</span>
          </h1>
        </div>
      </div>
    </div>
  </div>
  <div class="pointer-events-none absolute -top-10 left-0 right-0 h-10 bg-gradient-to-b from-transparent to-black/40"></div>
</section>
