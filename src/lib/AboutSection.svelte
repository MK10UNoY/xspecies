<script lang="ts">
	import { onMount } from 'svelte';

	let section: HTMLDivElement | null = null;
	let imageWrap: HTMLDivElement | null = null;
	let imageEl: HTMLImageElement | null = null;
	let titleEl: HTMLDivElement | null = null;
	let descEl: HTMLDivElement | null = null;
	let badgesParent: HTMLDivElement | null = null;
	let chips: HTMLElement[] = [];

	onMount(() => {
		let destroyed = false;
		let cleanup: (() => void) | undefined;

		(async () => {
			const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
			const gsap = (await import('gsap')).default;
			const ScrollTrigger = (await import('gsap/ScrollTrigger')).default;
			gsap.registerPlugin(ScrollTrigger);

			if (prefersReduced || destroyed) return;

			// collect chip elements safely
			chips = badgesParent ? Array.from(badgesParent.querySelectorAll<HTMLElement>('.chip')) : [];

			const tl = gsap.timeline({
				scrollTrigger: {
					trigger: section!,
					start: 'top 70%',
					end: 'bottom 40%',
					scrub: true
				}
			});

			// cast to any to allow CSS variable keys ('--glowAlpha')
			tl.fromTo(
				section,
				{ ['--glowAlpha']: 0, opacity: 0.6 } as any,
				{ ['--glowAlpha']: 1, opacity: 1, duration: 1.2, ease: 'power2.out' } as any,
				0
			);

			tl.fromTo(
				titleEl,
				{ y: 30, opacity: 0, filter: 'blur(4px)' },
				{ y: 0, opacity: 1, filter: 'blur(0px)', duration: 0.8, ease: 'power3.out' },
				0.1
			);

			tl.fromTo(
				descEl,
				{ y: 20, opacity: 0, filter: 'blur(6px)' },
				{ y: 0, opacity: 1, filter: 'blur(0px)', duration: 0.9, ease: 'power3.out' },
				0.2
			);

			if (chips.length) {
				tl.fromTo(
					chips,
					{ y: 14, opacity: 0 },
					{ y: 0, opacity: 1, duration: 0.6, ease: 'power2.out', stagger: 0.08 },
					0.25
				);
			}

			gsap.fromTo(
				imageWrap,
				{ scale: 0.9, rotate: -2, borderRadius: '2rem' },
				{
					scale: 1,
					rotate: 0,
					borderRadius: '1.25rem',
					duration: 1,
					ease: 'power3.out',
					scrollTrigger: {
						trigger: imageWrap!,
						start: 'top 65%',
						end: 'bottom 55%',
						scrub: true
					}
				}
			);

			gsap.to(imageEl, {
				yPercent: 8,
				ease: 'none',
				scrollTrigger: {
					trigger: section!,
					start: 'top bottom',
					end: 'bottom top',
					scrub: true
				}
			});

			const onMove = (e: MouseEvent) => {
				if (!imageWrap) return;
				const rect = imageWrap.getBoundingClientRect();
				const cx = rect.left + rect.width / 2;
				const cy = rect.top + rect.height / 2;
				const dx = (e.clientX - cx) / rect.width;
				const dy = (e.clientY - cy) / rect.height;
				gsap.to(imageWrap, {
					rotateX: dy * -6,
					rotateY: dx * 8,
					transformPerspective: 2000,
					duration: 0.1
				});
				(gsap as any).to(imageWrap, { ['--ringAlpha']: 0.9, duration: 0.3 });
			};

			const onLeave = () => {
				gsap.to(imageWrap, { rotateX: 0, rotateY: 0, duration: 0.5, ease: 'power3.out' });
				(gsap as any).to(imageWrap, { ['--ringAlpha']: 0.4, duration: 0.5 });
			};

			imageWrap?.addEventListener('mousemove', onMove);
			imageWrap?.addEventListener('mouseleave', onLeave);

			// wire real cleanup back to onMount's return
			cleanup = () => {
				imageWrap?.removeEventListener('mousemove', onMove);
				imageWrap?.removeEventListener('mouseleave', onLeave);
				ScrollTrigger.getAll().forEach((st) => st.kill());
				tl.kill();
			};
		})(); // <-- important: invoke the async IIFE

		// onMount must return a sync cleanup
		return () => {
			destroyed = true;
			cleanup?.();
		};
	});
</script>

<div class="about" bind:this={section}>
	<div class="inner">
		<div>
			<div class="title" bind:this={titleEl}>Who We Are</div>
			<div class="desc" bind:this={descEl}>
				xSpecies AI builds next-gen general-purpose robots and humanoids by fusing cutting-edge AI
				with high-performance mechatronics. We design embodied systems that learn, adapt, and
				operate safely alongside people.
			</div>

			<!-- FIX: bind to a variable, no inline assignment or any -->
			<div class="badges" bind:this={badgesParent}>
				<div class="chip">
					<svg viewBox="0 0 32 32"
						><rect x="6" y="6" width="20" height="20" rx="4" /><line
							x1="10"
							y1="12"
							x2="22"
							y2="12"
						/><line x1="10" y1="18" x2="22" y2="18" /><line x1="10" y1="24" x2="22" y2="24" /></svg
					>
					Humanoid Robotics
				</div>
				<div class="chip">
					<svg viewBox="0 0 32 32"
						><rect x="8" y="8" width="16" height="16" rx="4" /><rect
							x="14"
							y="14"
							width="4"
							height="4"
							rx="1"
						/></svg
					>
					Physical AI Systems
				</div>
				<div class="chip">
					<svg viewBox="0 0 32 32"
						><path d="M8 24 L16 8 L24 24 Z" /><circle cx="16" cy="20" r="2" /></svg
					>
					Safety & Alignment
				</div>
				<div class="chip">
					<svg viewBox="0 0 32 32"
						><rect x="4" y="10" width="24" height="12" rx="3" /><path
							d="M8 10 V8 a2 2 0 0 1 2-2 h12 a2 2 0 0 1 2 2 v2"
						/></svg
					>
					Edge Compute
				</div>
			</div>
		</div>

		<div class="media">
			<div class="frame" bind:this={imageWrap}>
				<span class="sweep"></span>
				<img
					bind:this={imageEl}
					alt="Humanoid Robot"
					src="https://images.unsplash.com/photo-1518779578993-ec3579fee39f?q=80&w=1200&auto=format&fit=crop"
				/>
			</div>
		</div>
	</div>
</div>

<style lang="css">
	:root {
		--bg: #000;
		--ink: #e7e8ea;
		--muted: #a9b0c0;
		--violet: #7c4dff;
		--cyan: #16e3ff;
	}

	.about {
		position: relative;
		isolation: isolate;
		background:
			radial-gradient(1400px 800px at 10% -10%, rgba(124, 77, 255, 0.12), transparent 60%),
			radial-gradient(1200px 700px at 110% 10%, rgba(22, 227, 255, 0.1), transparent 55%), var(--bg);
		padding: clamp(2rem, 5vw, 5rem) clamp(1rem, 5vw, 3rem);
		overflow: hidden;
		--glowAlpha: 0;
	}

	/* holo grid */
	.about::before {
		content: '';
		position: absolute;
		inset: -20%;
		background:
			linear-gradient(transparent 31px, rgba(255, 255, 255, 0.05) 32px, transparent 33px),
			linear-gradient(90deg, transparent 31px, rgba(255, 255, 255, 0.05) 32px, transparent 33px);
		background-size: 34px 34px;
		mask-image: radial-gradient(60% 60% at 50% 50%, rgba(0, 0, 0, 0.9), transparent 70%);
		pointer-events: none;
	}

	/* soft neon rim */
	.about::after {
		content: '';
		position: absolute;
		inset: 0;
		box-shadow:
			inset 0 0 120px rgba(124, 77, 255, calc(0.35 * var(--glowAlpha))),
			inset 0 0 180px rgba(22, 227, 255, calc(0.25 * var(--glowAlpha)));
		pointer-events: none;
	}

	.inner {
		max-width: 1200px;
		margin: 0 auto;
		display: grid;
		grid-template-columns: 1.05fr 0.95fr;
		align-items: center;
		gap: clamp(2rem, 5vw, 4rem);
	}

	.title {
		color: var(--ink);
		font-weight: 800;
		letter-spacing: 0.4px;
		font-size: clamp(1.8rem, 3.3vw, 3rem);
		line-height: 1.1;
		margin-bottom: 1rem;
		background: linear-gradient(90deg, #fff, #cfcfff 35%, #9aa8ff);
		-webkit-background-clip: text;
		background-clip: text;
		color: transparent;
		filter: drop-shadow(0 2px 10px rgba(124, 77, 255, 0.15));
	}

	.desc {
		color: var(--muted);
		font-size: clamp(1rem, 1.2vw, 1.125rem);
		line-height: 1.75;
		max-width: 62ch;
	}

	.badges {
		display: flex;
		flex-wrap: wrap;
		gap: 1rem 1.25rem;
		margin-top: 1.5rem;
	}

	.chip {
		--ringAlpha: 0.4;
		display: inline-flex;
		align-items: center;
		gap: 0.6rem;
		padding: 0.7rem 1rem;
		border-radius: 999px;
		color: #cfd4e6;
		background: rgba(255, 255, 255, 0.04);
		border: 1px solid rgba(255, 255, 255, 0.08);
		position: relative;
		transition:
			transform 0.2s ease,
			background 0.2s ease,
			border-color 0.2s ease;
	}
	.chip::after {
		content: '';
		position: absolute;
		inset: -1px;
		border-radius: 999px;
		background: conic-gradient(
			from 120deg,
			rgba(124, 77, 255, var(--ringAlpha)),
			rgba(22, 227, 255, var(--ringAlpha)) 35%,
			transparent 60%,
			rgba(124, 77, 255, var(--ringAlpha))
		);
		filter: blur(14px);
		z-index: -1;
		opacity: 0.6;
	}
	.chip:hover {
		transform: translateY(-2px);
		background: rgba(255, 255, 255, 0.06);
	}

	.chip svg {
		width: 22px;
		height: 22px;
		stroke: #bba7ff;
		fill: none;
		stroke-width: 2.25;
		filter: drop-shadow(0 0 6px rgba(124, 77, 255, 0.35));
	}

	.media {
		perspective: 1000px;
		display: grid;
		place-items: center;
	}

	.frame {
		--ringAlpha: 0.4;
		width: min(480px, 92vw);
		aspect-ratio: 1/1;
		border-radius: 1.25rem;
		background:
			radial-gradient(60% 60% at 50% 45%, rgba(124, 77, 255, 0.18), transparent 70%),
			linear-gradient(180deg, rgba(255, 255, 255, 0.04), rgba(255, 255, 255, 0.02));
		border: 1px solid rgba(255, 255, 255, 0.08);
		box-shadow:
			0 10px 50px rgba(0, 0, 0, 0.6),
			0 0 0 1px rgba(255, 255, 255, 0.04) inset;
		overflow: hidden;
		position: relative;
		transform-style: preserve-3d;
		transition:
			box-shadow 0.3s ease,
			border-color 0.3s ease;
	}

	.frame::before {
		content: '';
		position: absolute;
		inset: -2px;
		border-radius: inherit;
		background: conic-gradient(
			from 200deg,
			rgba(124, 77, 255, 0.35),
			rgba(22, 227, 255, 0.35),
			transparent 55%,
			rgba(124, 77, 255, 0.35)
		);
		filter: blur(18px);
		opacity: 0.7;
		z-index: 0;
		pointer-events: none;
	}

	.media img {
		position: relative;
		z-index: 1;
		width: 100%;
		height: 100%;
		object-fit: cover;
		transform: translateZ(30px);
		filter: saturate(1.05) contrast(1.02);
	}

	/* light sweep */
	.sweep {
		position: absolute;
		inset: 0;
		background: linear-gradient(
			110deg,
			transparent 30%,
			rgba(255, 255, 255, 0.05),
			transparent 70%
		);
		transform: translateX(-60%);
		animation: sweep 5.5s linear infinite;
		z-index: 1;
		pointer-events: none;
	}
	@keyframes sweep {
		to {
			transform: translateX(120%);
		}
	}

	/* responsive */
	@media (max-width: 980px) {
		.inner {
			grid-template-columns: 1fr;
			gap: 2.2rem;
		}
		.media {
			order: -1;
		}
	}
</style>
