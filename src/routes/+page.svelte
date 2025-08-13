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
		// Try immediately and also after a short delay in case iframe loads late
		removeWatermark();
		setTimeout(removeWatermark, 2000);
		setTimeout(removeWatermark, 5000);
		return () => window.removeEventListener('scroll', handleScroll);
	});
	import HeroSection from '$lib/HeroSection.svelte';
	import AboutSection from '$lib/AboutSection.svelte';
	import LatestNews from '$lib/LatestNews.svelte';
	import Footer from '$lib/Footer.svelte';
</script>

<HeroSection />

<div class="h-px w-full bg-transparent border-none shadow-[0_-10px_20px_rgba(0,0,0,0.2)]"></div>

<AboutSection />
<LatestNews />
<Footer />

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
		animation: slideIn 1s cubic-bezier(0.77, 0, 0.175, 1) 1.2s both;
	}
	@keyframes slideIn {
		from {
			transform: translateY(30px);
			opacity: 0;
		}
		to {
			transform: translateY(0);
			opacity: 1;
		}
	}
	.fade-scale {
		display: inline-block;
		opacity: 0;
		transform: scale(0.8);
		animation: fadeScaleIn 0.8s cubic-bezier(0.77, 0, 0.175, 1) 1.6s both;
	}
	@keyframes fadeScaleIn {
		to {
			opacity: 1;
			transform: scale(1);
		}
	}
</style>
