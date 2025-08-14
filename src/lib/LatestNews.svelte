<script>
  import { onMount } from 'svelte';
  import { gsap } from 'gsap';

  onMount(() => {
    // Initial load timeline
    const tl = gsap.timeline({ defaults: { ease: "power3.out" } });

    tl.from('h2', {
      y: 50,
      opacity: 0,
      duration: 1.2
    })
    .from('.latest-card', {
      y: 50,
      scale: 0.9,
      opacity: 0,
      duration: 1,
      stagger: 0.3
    }, "-=0.5"); // This starts the cards animation slightly before the heading finishes

    // On-hover animations
    const cards = document.querySelectorAll('.latest-card');
    cards.forEach(card => {
      // Mouse enter animation
      card.addEventListener('mouseenter', () => {
        gsap.to(card, {
          y: -10, // Lift the card up
          scale: 1.05, // Slightly increase its size
          duration: 0.1,
          ease: 'power2.out',
          overwrite: 'auto'
        });
        gsap.to(card.querySelector('img'), {
          scale: 1.0, // Zoom the image
          duration: 0.3,
          ease: 'power2.out',
          overwrite: 'auto'
        });
        gsap.to(card.querySelector('h3'), {
          color: '#00fff7', // Change heading color to cyberpunk cyan
          duration: 0.1,
          ease: 'power2.out',
          overwrite: 'auto'
        });
      });

      // Mouse leave animation
      card.addEventListener('mouseleave', () => {
        gsap.to(card, {
          y: 0, // Return card to its original position
          scale: 1,
          duration: 0.1,
          ease: 'power2.out',
          overwrite: 'auto'
        });
        gsap.to(card.querySelector('img'), {
          scale: 1, // Return image to its original size
          duration: 0.3,
          ease: 'power2.out',
          overwrite: 'auto'
        });
        gsap.to(card.querySelector('h3'), {
          color: '#ffffff', // Return heading color to white
          duration: 0.1,
          ease: 'power2.out',
          overwrite: 'auto'
        });
      });
    });
  });
</script>

<section class="relative w-full min-h-[60vh] py-16 px-4 bg-black flex flex-col items-center justify-center">
  <h2 class="text-5xl md:text-4xl font-extrabold font-orbitron text-white tracking-tight mb-14 text-center drop-shadow-[0_2px_16px_rgba(255,255,255,0.15)]">
    Latest Updates
  </h2>
  <div class="w-full max-w-7xl grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-10">
    <div class="group latest-card bg-black border border-white/20 rounded-2xl overflow-hidden shadow-xl hover:shadow-cyberpunk transition-shadow duration-300 relative">
      <div class="overflow-hidden">
        <img src="https://images.unsplash.com/photo-1519125323398-675f0ddb6308?auto=format&fit=crop&w=600&q=80" alt="Robot" class="w-full h-56 object-cover grayscale group-hover:grayscale-0 transition duration-500" />
      </div>
      <div class="p-7 flex flex-col h-full">
        <h3 class="text-2xl font-bold text-white mb-3 font-orbitron leading-tight">Why the Future of Robotics Is Not Just Industrial—It's Personal</h3>
        <p class="text-white/70 mb-6 text-base font-light">For decades, robots have been confined to factories. But the next frontier lies in our homes, hospitals, offices, and communities...</p>
        <a href="/#" class="mt-auto text-white font-semibold flex items-center gap-2 group-hover:text-cyan-400 transition-colors">Read More <span class="text-cyan-400 group-hover:translate-x-1 transition-transform">→</span></a>
      </div>
      <div class="absolute inset-0 pointer-events-none border-2 border-cyan-400 opacity-0 group-hover:opacity-100 rounded-2xl transition-opacity duration-300"></div>
    </div>
    <div class="group latest-card bg-black border border-white/20 rounded-2xl overflow-hidden shadow-xl hover:shadow-cyberpunk transition-shadow duration-300 relative">
      <div class="overflow-hidden">
        <img src="https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=600&q=80" alt="Robot Hand" class="w-full h-56 object-cover grayscale group-hover:grayscale-0 transition duration-500" />
      </div>
      <div class="p-7 flex flex-col h-full">
        <h3 class="text-2xl font-bold text-white mb-3 font-orbitron leading-tight">Building Intelligence into Movement: The Species AI Approach</h3>
        <p class="text-white/70 mb-6 text-base font-light">One of the hardest problems in robotics is manipulation. At Species AI, we're solving this with AIWare—our unified AI platform...</p>
        <a href="/#" class="mt-auto text-white font-semibold flex items-center gap-2 group-hover:text-cyan-400 transition-colors">Read More <span class="text-cyan-400 group-hover:translate-x-1 transition-transform">→</span></a>
      </div>
      <div class="absolute inset-0 pointer-events-none border-2 border-cyan-400 opacity-0 group-hover:opacity-100 rounded-2xl transition-opacity duration-300"></div>
    </div>
    <div class="group latest-card bg-black border border-white/20 rounded-2xl overflow-hidden shadow-xl hover:shadow-cyberpunk transition-shadow duration-300 relative">
      <div class="overflow-hidden">
        <img src="https://images.unsplash.com/photo-1563207123-535e07661073?auto=format&fit=crop&w=600&q=80" alt="Lab" class="w-full h-56 object-cover grayscale group-hover:grayscale-0 transition duration-500" />
      </div>
      <div class="p-7 flex flex-col h-full">
        <h3 class="text-2xl font-bold text-white mb-3 font-orbitron leading-tight">Why India Needs Its Own Humanoid Robot</h3>
        <p class="text-white/70 mb-6 text-base font-light">India is on the cusp of a demographic transformation. By 2050, over 140 million Indians will be over the age of 60...</p>
        <a href="/#" class="mt-auto text-white font-semibold flex items-center gap-2 group-hover:text-cyan-400 transition-colors">Read More <span class="text-cyan-400 group-hover:translate-x-1 transition-transform">→</span></a>
      </div>
      <div class="absolute inset-0 pointer-events-none border-2 border-cyan-400 opacity-0 group-hover:opacity-100 rounded-2xl transition-opacity duration-300"></div>
    </div>
  </div>
</section>

<style>
  .font-orbitron {
    font-family: 'Orbitron', sans-serif;
  }
  .shadow-cyberpunk {
    box-shadow: 0 0 24px 0 #00fff7, 0 0 2px 0 #fff, 0 2px 24px 0 #00fff7;
  }
</style>