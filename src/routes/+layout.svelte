<script>
	import '../app.css';
	import '@fontsource-variable/inter';
	import '@fontsource-variable/jetbrains-mono';
	import favicon from '$lib/assets/halfhour-social.png';
	import { PUBLIC_CLIENT_URL, PUBLIC_DATABUDDY_CLIENT_ID } from '$env/static/public';
	import { page, navigating } from '$app/state';
	import { onMount } from 'svelte';
	import { browser } from '$app/environment';
	import { ArrowLeft } from '@lucide/svelte';

	let { children } = $props();

	let mounted = $state(false);

	const path = $derived(page.url.pathname);

	onMount(() => {
		requestAnimationFrame(() => {
			mounted = true;
		});
	});
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>HalfHour - Private scheduled meetings</title>
	<meta
		name="description"
		content="Encrypted anonymous private scheduled meetings with no email and no trail."
	/>

	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content="HalfHour - Private scheduled meetings" />
	<meta
		name="twitter:description"
		content="Encrypted anonymous private scheduled meetings with no email and no trail."
	/>
	<meta name="twitter:image" content="/elela-minimal-display.webp" />

	<meta property="og:title" content="HalfHour - Private scheduled meetings" />
	<meta
		property="og:description"
		content="Encrypted anonymous private scheduled meetings with no email and no trail."
	/>
	<meta property="og:image" content="/elela-minimal-display.webp" />
	<meta property="og:image:width" content="1920" />
	<meta property="og:image:height" content="1920" />
	<meta property="og:url" content={`${PUBLIC_CLIENT_URL}`} />
	<meta property="og:type" content="website" />
	<meta property="og:site_name" content="Elela" />
	<meta property="og:locale" content="en_ZA" />

	{#if PUBLIC_DATABUDDY_CLIENT_ID}
		{@html `
			<script
				src="https://cdn.databuddy.cc/databuddy.js"
				data-client-id="${PUBLIC_DATABUDDY_CLIENT_ID}"
				data-track-engagement="true"
				data-track-exit-intent="true"
				data-track-bounce-rate="true"
				data-track-web-vitals="true"
				data-enable-batching="true"
				crossorigin="anonymous"
				async
			 ✂prettier:content✂="">{}</script>
		`}
	{/if}
</svelte:head>

{#if !page.url.pathname.startsWith('/meeting/')}
	<header class="w-full">
		<nav class="flex items-center justify-center bg-base-200 p-4 shadow-sm">
			{#if page.url.pathname !== '/'}
				<button onclick={() => history.back()} class="btn btn-circle btn-sm btn-neutral">
					<ArrowLeft />
				</button>
			{/if}
			<a class="flex flex-1 items-center justify-center text-xl" href="/">
				<img src="/halfhour.svg" alt="name logo" class="w-[2.25rem]" />
			</a>
		</nav>
	</header>
{/if}

<main
	class={`scrollbar-hide h-full flex-grow overflow-y-auto bg-base-200 pr-4 pb-4 pl-4 ${page.url.pathname.startsWith('/meeting/') ? 'mb-0 pt-4' : ''}`}
>
	{#if mounted && browser}
		{@render children?.()}
	{:else}
		<div class="flex h-full flex-col items-center justify-center p-4">
			<span class="loading loading-lg loading-spinner text-primary"></span>
		</div>
	{/if}
</main>
