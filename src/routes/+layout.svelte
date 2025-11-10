<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
	import '$lib/main.css';
	let addActive = (event : MouseEvent) => {
		const target = event.currentTarget as HTMLAnchorElement;
		document.querySelectorAll('nav a').forEach((a) => a.classList.remove('active'));
		target.classList.add('active')
	};

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<link rel="preconnect" href="https://fonts.googleapis.com">
	<link rel="preconnect" href="https://fonts.gstatic.com">
	<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:ital,wght@0,100..800;1,100..800&display=swap" rel="stylesheet">
	<link rel="preconnect" href="https://fonts.googleapis.com">
	<link rel="preconnect" href="https://fonts.gstatic.com">
	<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:ital,wght@0,100..800;1,100..800&family=Montserrat:ital,wght@0,100..900;1,100..900&display=swap" rel="stylesheet">
</svelte:head>

<nav class = "nav montserrat-text">
	<a href="/" class="active" onclick={addActive}>Playground</a>
	<a href="/info" onclick={addActive}>Info</a>
	<a href="/about" onclick={addActive}>About Author</a>
</nav>

{@render children()}
