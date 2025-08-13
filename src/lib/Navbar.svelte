<!-- src/lib/components/Navbar.svelte -->
<script lang="ts">
	import { onMount } from 'svelte';

	interface NavLink {
		label: string;
		href: string;
	}
	export let links: NavLink[] = [
		{ label: 'Home', href: '/' },
		{ label: 'Products', href: '/products' },
		{ label: 'Research', href: '/research' },
		{ label: 'About', href: '/about' }
	];
	export let logo = 'xSpecies AI';
	export let ctaLabel = 'Get Access';
	export let ctaHref = '/contact';

	let open = false;
	let activePath = '/';
	let menuEl: HTMLDivElement | null = null;

	const toggle = () => (open = !open);
	const close = () => (open = false);

	const onKey = (e: KeyboardEvent) => {
		if (e.key === 'Escape') close();
	};

	onMount(() => {
		activePath = typeof window !== 'undefined' ? window.location.pathname : '/';
		window.addEventListener('keydown', onKey);
		return () => window.removeEventListener('keydown', onKey);
	});
</script>

<nav class="nav" role="navigation" aria-label="Main">
	<div class="wrap">
		<a class="brand" href="/" aria-label="Go to homepage">
			<span class="logo-dot" aria-hidden="true"></span>
			<span class="brand-text">{logo}</span>
		</a>

		<button
			class="burger"
			on:click={toggle}
			class:active={open}
			aria-expanded={open}
			aria-controls="nav-menu"
			aria-label="Toggle menu"
		>
			<svg viewBox="0 0 24 24" width="22" height="22" aria-hidden="true">
				<path class="line top" d="M4 7H20" />
				<path class="line mid" d="M4 12H20" />
				<path class="line bot" d="M4 17H20" />
			</svg>
		</button>

		<div id="nav-menu" class="menu" data-open={open} bind:this={menuEl}>
			<ul class="links" on:click={close}>
				{#each links as l}
					<li>
						<a href={l.href} data-active={activePath === l.href}>
							<span>{l.label}</span>
							<span class="u" aria-hidden="true"></span>
						</a>
					</li>
				{/each}
			</ul>

			<a class="cta" href={ctaHref} on:click={close}>
				{ctaLabel}
			</a>
		</div>
	</div>
</nav>

<style>
	:root {
		--bg: rgba(10, 10, 12, 0.6);
		--stroke: rgba(255, 255, 255, 0.08);
		--ink: #e7e8ea;
		--muted: #a9b0c0;
		--violet: #7c4dff;
		--cyan: #16e3ff;
	}

	.nav {
		position: sticky;
		top: 0;
		z-index: 50;
		backdrop-filter: blur(12px) saturate(120%);
		background: linear-gradient(180deg, rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.35));
		border-bottom: 1px solid var(--stroke);
	}

	.wrap {
		max-width: 1200px;
		margin: 0 auto;
		padding: 0.75rem 1rem;
		display: grid;
		grid-template-columns: auto 1fr auto;
		align-items: center;
		gap: 1rem;
	}

	.brand {
		display: inline-flex;
		align-items: center;
		gap: 0.6rem;
		text-decoration: none;
		color: var(--ink);
		font-weight: 700;
		letter-spacing: 0.2px;
	}
	.logo-dot {
		width: 12px;
		height: 12px;
		border-radius: 999px;
		background: radial-gradient(60% 60% at 50% 50%, var(--cyan), var(--violet));
		box-shadow:
			0 0 18px rgba(124, 77, 255, 0.6),
			0 0 10px rgba(22, 227, 255, 0.5) inset;
		animation: throb 2.6s ease-in-out infinite;
	}
	@keyframes throb {
		0%,
		100% {
			transform: scale(1);
		}
		50% {
			transform: scale(1.15);
		}
	}

	.burger {
		display: none;
		place-items: center;
		width: 40px;
		height: 40px;
		border-radius: 10px;
		border: 1px solid var(--stroke);
		background: transparent;
		color: var(--ink);
		transition:
			transform 0.2s ease,
			background 0.2s ease,
			border-color 0.2s ease;
	}
	.burger:hover {
		background: rgba(255, 255, 255, 0.04);
	}
	.burger.active {
		background: rgba(255, 255, 255, 0.06);
	}
	.burger:focus-visible {
		outline: 2px solid var(--violet);
		outline-offset: 2px;
	}
	.burger svg .line {
		stroke: var(--ink);
		stroke-width: 2;
		stroke-linecap: round;
		transition:
			transform 0.3s ease,
			opacity 0.2s ease;
	}
	.burger.active .top {
		transform: translateY(5px) rotate(45deg);
	}
	.burger.active .mid {
		opacity: 0;
	}
	.burger.active .bot {
		transform: translateY(-5px) rotate(-45deg);
	}

	.menu {
		display: contents; /* desktop: let children flow */
	}

	.links {
		display: flex;
		gap: 1.2rem;
		list-style: none;
		margin: 0;
		padding: 0;
		justify-content: center;
	}
	.links a {
		position: relative;
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
		color: var(--muted);
		text-decoration: none;
		padding: 0.5rem 0.25rem;
		transition:
			color 0.2s ease,
			transform 0.2s ease;
	}
	.links a:hover {
		color: var(--ink);
		transform: translateY(-1px);
	}
	.links a[data-active='true'] {
		color: var(--ink);
	}
	.links a .u {
		position: absolute;
		left: 0;
		right: 0;
		bottom: 0.2rem;
		height: 2px;
		transform: scaleX(0);
		transform-origin: left;
		background: linear-gradient(90deg, var(--violet), var(--cyan));
		transition: transform 0.25s ease;
	}
	.links a:is(:hover, [data-active='true']) .u {
		transform: scaleX(1);
	}

	.cta {
		justify-self: end;
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		padding: 0.55rem 0.9rem;
		border-radius: 999px;
		font-weight: 600;
		color: #0b0b0f;
		text-decoration: none;
		background: linear-gradient(90deg, var(--violet), var(--cyan));
		box-shadow: 0 6px 24px rgba(124, 77, 255, 0.25);
		transition:
			transform 0.2s ease,
			box-shadow 0.2s ease,
			filter 0.2s ease;
	}
	.cta:hover {
		transform: translateY(-1px);
		box-shadow: 0 10px 30px rgba(22, 227, 255, 0.18);
	}
	.cta:focus-visible {
		outline: 2px solid var(--cyan);
		outline-offset: 3px;
	}

	/* Mobile */
	@media (max-width: 900px) {
		.wrap {
			grid-template-columns: auto auto 1fr;
		}
		.burger {
			display: grid;
		}
		.links {
			display: none;
		}
		.cta {
			display: none;
		}

		.menu {
			grid-column: 1 / -1;
			display: grid;
			grid-template-rows: 0fr;
			transition: grid-template-rows 0.35s ease;
			overflow: clip;
			border-top: 1px solid var(--stroke);
			margin-top: 0.5rem;
		}
		.menu[data-open='true'] {
			grid-template-rows: 1fr;
		}

		.menu > * {
			min-height: 0;
		}

		.menu .links {
			display: grid;
			padding: 0.5rem 0;
			gap: 0.2rem;
		}
		.menu .links li a {
			padding: 0.9rem 0.5rem;
			border-radius: 10px;
		}
		.menu .links li a:hover {
			background: rgba(255, 255, 255, 0.04);
		}

		.menu .cta {
			justify-self: stretch;
			display: inline-flex;
			justify-content: center;
			margin: 0.5rem 0 0 0;
		}
	}

	/* Reduced motion */
	@media (prefers-reduced-motion: reduce) {
		.links a,
		.cta,
		.burger,
		.logo-dot {
			transition: none !important;
			animation: none !important;
		}
	}
</style>
