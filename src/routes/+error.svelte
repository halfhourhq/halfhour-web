<script>
	import { page } from '$app/state';
	import { TriangleAlert } from '@lucide/svelte';
	import { goto } from '$app/navigation';
</script>

<div class="flex h-full w-full flex-col items-center justify-center p-4">
	<figure class="flex w-full max-w-xs items-center justify-center">
		<img
			class="max-w-xs"
			width="320px"
			src="/friends.svg"
			alt="An illustration with the cancel icon"
		/>
	</figure>
	<span class="alert-soft mt-8 mb-12 alert alert-error">
		<TriangleAlert />
		<h1 class="text-lg">{page.status}: {page.error.message}</h1>
	</span>
	{#if page.url.pathname.startsWith('/meeting/')}
		<button onclick={() => goto('/')} class="btn mt-8 btn-circle">
			<img src="/halfhour.svg" alt="Icon" class="w-[2.4rem]" />
		</button>
	{/if}
</div>
