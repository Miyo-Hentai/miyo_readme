<!-- svelte-ignore css_unused_selector -->
<!--script-->

<script lang="ts">
	import Navbar from '$lib/Navbar.svelte';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<!--index-->

<Navbar />

<header>
	<h1>MI\yo</h1>
</header>

<svelte:head>
	<link rel="preconnect" href="https://fonts.googleapis.com">
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
	<link href="https://fonts.googleapis.com/css2?family=Bitcount+Grid+Double:wght@100..900&family=JetBrains+Mono:ital,wght@0,100..800;1,100..800&display=swap" rel="stylesheet">
	<link rel="icon" href={favicon} />
	<title>Miyo-Hentai</title>
</svelte:head>

<!--style-->

<style>
	/* dark theme */
    :root {
		--ctp-base: #1e1e2e;
		--ctp-surface: #313244;
		--ctp-text: #cdd6f4;
		--ctp-accent: #89b4fa;
    }

	:global([data-theme='light']) {
		--ctp-base: #eff1f5;
		--ctp-surface: #e6e9ef;
		--ctp-text: #4c4f69;
		--ctp-accent: #1e66f5;
	}

	:global(body) {
		background-color: var(--ctp-base);
		color: var(--ctp-text);
		font-family: 'Jetbrains Mono', monospace;
		transition: background 0.3s ease, color 0.3s ease;

	}

	




</style>

{@render children?.()}
