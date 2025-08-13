<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';
	import ScrollTrigger from 'gsap/ScrollTrigger';

	let footer: HTMLElement;
	let logo: HTMLElement;
	let navLinks: HTMLElement[];
	let socialLinks: HTMLElement[];
	let copyright: HTMLElement;

	onMount(() => {
		async () => {
			const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

			if (prefersReduced) return;

			const tl = gsap.timeline({
				scrollTrigger: {
					trigger: footer,
					start: 'top 85%',
					end: 'bottom bottom',
					toggleActions: 'play none none none'
				}
			});

			tl.from(logo, { opacity: 0, y: 20, duration: 0.8, ease: 'power3.out' })
				// .from(navLinks, { opacity: 0, y: 20, stagger: 0.1, duration: 0.6, ease: 'power3.out' }, '-=0.5')
				// .from(socialLinks, { opacity: 0, y: 20, stagger: 0.1, duration: 0.6, ease: 'power3.out' }, '-=0.4')
				.from(copyright, { opacity: 0, y: 20, duration: 0.8, ease: 'power3.out' }, '-=0.3');

			// Interactive hover effects for links
			gsap.utils.toArray<HTMLElement>('.footer-link, .social-link').forEach((link) => {
				gsap
					.to(link, {
						scale: 1.05,
						color: '#00F7FF',
						duration: 0.2,
						paused: true,
						ease: 'power1.inOut',
						overwrite: 'auto'
					})
					.revert(); // Revert on mouseleave

				link.addEventListener('mouseenter', () => gsap.to(link, { scale: 1.05, color: '#00F7FF' }));
				link.addEventListener('mouseleave', () => gsap.to(link, { scale: 1, color: '#E7E8EA' }));
			});

			return () => {
				ScrollTrigger.getAll().forEach((st) => st.kill());
				tl.kill();
			};
		};
	});
</script>

<footer
	class="relative overflow-hidden bg-black px-4 py-12 text-white md:px-8 lg:px-16"
	bind:this={footer}
>
	<div class="mx-auto grid max-w-7xl grid-cols-1 items-start gap-8 md:grid-cols-3">
		<!-- Logo and Description -->
		<div class="flex flex-col space-y-4">
			<div class="font-orbitron text-3xl font-bold text-cyan-400" bind:this={logo}>xSpecies AI</div>
			<p class="max-w-xs text-sm text-gray-400">
				Pioneering the future of AI and robotics for a better tomorrow.
			</p>
		</div>

		<!-- Navigation Links -->
		<div class="flex flex-col space-y-3">
			<h3 class="mb-2 text-lg font-semibold text-white">Quick Links</h3>
			<a
				href="/"
				class="footer-link text-gray-400 transition-colors duration-200 hover:text-cyan-400">Home</a
			>
			<a
				href="/about"
				class="footer-link text-gray-400 transition-colors duration-200 hover:text-cyan-400"
				>About Us</a
			>
			<a
				href="/solutions"
				class="footer-link text-gray-400 transition-colors duration-200 hover:text-cyan-400"
				>Solutions</a
			>
			<a
				href="/careers"
				class="footer-link text-gray-400 transition-colors duration-200 hover:text-cyan-400"
				>Careers</a
			>
			<a
				href="/contact"
				class="footer-link text-gray-400 transition-colors duration-200 hover:text-cyan-400"
				>Contact</a
			>
		</div>

		<!-- Social Media Links -->
		<div class="flex flex-col space-y-3">
			<h3 class="mb-2 text-lg font-semibold text-white">Connect With Us</h3>
			<div class="flex space-x-4">
				<a
					href="https://twitter.com"
					target="_blank"
					rel="noopener noreferrer"
					class="social-link text-gray-400 transition-colors duration-200 hover:text-cyan-400"
					aria-label="Twitter"
				>
					<svg
						class="h-6 w-6"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						viewBox="0 0 24 24"
						><path
							d="M23 3a10.9 10.9 0 01-3.14 1.53A4.48 4.48 0 0022.4.36a9.09 9.09 0 01-2.88 1.1A4.52 4.52 0 0016.11 0c-2.5 0-4.52 2.02-4.52 4.52 0 .35.04.7.11 1.03C7.69 5.4 4.07 3.6 1.64.96c-.38.65-.6 1.4-.6 2.2 0 1.52.77 2.86 1.94 3.65A4.48 4.48 0 01.96 6v.06c0 2.13 1.52 3.91 3.54 4.31-.37.1-.76.16-1.16.16-.28 0-.55-.03-.81-.08.55 1.7 2.16 2.94 4.07 2.97A9.05 9.05 0 010 21.54a12.8 12.8 0 006.92 2.03c8.3 0 12.85-6.88 12.85-12.85 0-.2 0-.39-.01-.58A9.22 9.22 0 0023 3z"
						/></svg
					>
				</a>
				<a
					href="https://linkedin.com"
					target="_blank"
					rel="noopener noreferrer"
					class="social-link text-gray-400 transition-colors duration-200 hover:text-cyan-400"
					aria-label="LinkedIn"
				>
					<svg
						class="h-6 w-6"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						viewBox="0 0 24 24"
						><rect x="2" y="2" width="20" height="20" rx="5" /><path
							d="M16 8a6 6 0 016 6v5h-4v-5a2 2 0 00-4 0v5h-4v-9h4v1.5"
						/></svg
					>
				</a>
				<a
					href="https://github.com"
					target="_blank"
					rel="noopener noreferrer"
					class="social-link text-gray-400 transition-colors duration-200 hover:text-cyan-400"
					aria-label="GitHub"
				>
					<svg
						class="h-6 w-6"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						viewBox="0 0 24 24"
						><path
							d="M12 2C6.48 2 2 6.58 2 12.26c0 4.5 2.87 8.32 6.84 9.67.5.09.68-.22.68-.48 0-.24-.01-.87-.01-1.7-2.78.62-3.37-1.36-3.37-1.36-.45-1.18-1.1-1.5-1.1-1.5-.9-.63.07-.62.07-.62 1 .07 1.53 1.06 1.53 1.06.89 1.56 2.34 1.11 2.91.85.09-.66.35-1.11.63-1.37-2.22-.26-4.56-1.14-4.56-5.07 0-1.12.39-2.03 1.03-2.75-.1-.26-.45-1.3.1-2.7 0 0 .84-.28 2.75 1.05A9.38 9.38 0 0112 6.8c.85.004 1.7.11 2.5.32 1.9-1.33 2.74-1.05 2.74-1.05.55 1.4.2 2.44.1 2.7.64.72 1.03 1.63 1.03 2.75 0 3.94-2.34 4.8-4.57 5.06.36.32.68.94.68 1.9 0 1.37-.01 2.47-.01 2.8 0 .27.18.58.69.48A10.01 10.01 0 0022 12.26C22 6.58 17.52 2 12 2z"
						/></svg
					>
				</a>
				<a
					href="https://facebook.com"
					target="_blank"
					rel="noopener noreferrer"
					class="social-link text-gray-400 transition-colors duration-200 hover:text-cyan-400"
					aria-label="Facebook"
				>
					<svg
						class="h-6 w-6"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						viewBox="0 0 24 24"
						><rect x="2" y="2" width="20" height="20" rx="5" /><path
							d="M16 11.37V9.5a2 2 0 00-2-2h-1.5a2 2 0 00-2 2v1.87H8v2.26h2V21h2.5v-7.37h2l.5-2.26h-2.5z"
						/></svg
					>
				</a>
			</div>
		</div>
	</div>

	<!-- Copyright -->
	<div
		class="mt-12 border-t border-gray-800 pt-8 text-center text-sm text-gray-500"
		bind:this={copyright}
	>
		&copy; {new Date().getFullYear()} xSpecies AI. All rights reserved.
	</div>
</footer>

<style>
	.font-orbitron {
		font-family: 'Orbitron', sans-serif;
	}
</style>
