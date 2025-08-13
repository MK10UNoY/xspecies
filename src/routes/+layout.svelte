<script lang="ts">
  import '../app.css';
  import favicon from '$lib/assets/favicon.svg';
  import Navbar from '$lib/Navbar.svelte';

  let { children } = $props();

  const links = [
    { label: 'Home', href: '/' },
    { label: 'Products', href: '/products' },
    { label: 'Research', href: '/research' },
    { label: 'About', href: '/about' }
  ];
</script>

<svelte:head>
  <link rel="icon" href={favicon} />
</svelte:head>

<Navbar {links} logo="xSpecies AI" ctaLabel="Request Demo" ctaHref="/contact" />

{@render children?.()}
