<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<script defer src="https://cloud.umami.is/script.js" data-website-id="SOME_ID"></script>
</svelte:head>

{@render children?.()}
