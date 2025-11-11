<script>
	import {
		House,
		Info,
		ArrowBigRightDash,
		ClipboardPaste,
		Delete,
		ArrowLeft,
		SquareArrowOutUpRight
	} from '@lucide/svelte';
	import { enhance } from '$app/forms';
	import { navigating, page } from '$app/state';
	import { get_cookie } from '$lib/cookie';
	import { browser } from '$app/environment';
	import { goto, invalidate } from '$app/navigation';
	import { add_toast, toasts } from '$lib/toasts.svelte.js';
	import { PUBLIC_CLIENT_URL, PUBLIC_SERVER_URL } from '$env/static/public';
	import { argon2id } from 'hash-wasm';
	import { decodeHex, encodeHex } from '@std/encoding';
	import { onDestroy, onMount } from 'svelte';
	import database from '$lib/surrealdb';
	import { RecordId } from 'surrealdb';
	import { hashAuthenticationPass, hashEncryptionPass } from '$lib/encryption.js';
	import { number_size, data_size } from '$lib/sizes.js';
	import { LayerCake, Svg } from 'layercake';
	import LineChart from '$lib/line_chart.svelte';
	import AxisY from '$lib/axis_y.svelte';
	import AxisX from '$lib/axis_x.svelte';
	import { scaleTime } from 'd3-scale';

	let { data } = $props();

	let tag = $state('');
	let salt = $state(null);
	let password = $state('');
	let sign_in = $state('');
	let loading = $state(false);

	const date_formatter = new Intl.DateTimeFormat('en-ZA', { dateStyle: 'medium' });
	const time_formatter = new Intl.DateTimeFormat('en-ZA', { timeStyle: 'short' });

	let view = $state('');

	async function get_organiser_salt() {
		loading = true;
		const res = await fetch(`${PUBLIC_SERVER_URL}/organiser/auth/start`, {
			method: 'POST',
			headers: { 'Content-Type': 'application/json' },
			body: JSON.stringify({ meeting_tag: tag })
		});

		if (!res.ok) {
			loading = false;
			add_toast({ message: await res.text(), type: 'error', auto: true });
		} else {
			const attendee = await res.json();
			salt = attendee.password_salt;
			loading = false;
		}
	}

	async function get_attendee_salt() {
		loading = true;
		const res = await fetch(`${PUBLIC_SERVER_URL}/attendee/auth/start`, {
			method: 'POST',
			headers: { 'Content-Type': 'application/json' },
			body: JSON.stringify({ response_tag: tag })
		});

		if (!res.ok) {
			loading = false;
			add_toast({ message: await res.text(), type: 'error', auto: true });
		} else {
			const attendee = await res.json();
			salt = attendee.password_salt;
			loading = false;
		}
	}

	function reset() {
		salt = null;
		password = '';
		tag = '';
	}

	async function onExit() {
		loading = true;
		await fetch(`/canal/settings/logout`, { method: 'POST' });
		await invalidate('get:refreshed');
		goto('/', { replaceState: true });
		loading = false;
	}

	onMount(() => {
		if (page.url.hash) {
			view = page.url.hash;
		} else {
			view = '#tutorial';
		}
	});

	$effect(() => {
		if (page.url.hash) {
			view = page.url.hash;
		} else {
			view = '#tutorial';
		}
	});

	onDestroy(() => {
		reset();
	});

	const invites = $derived(
		data.graphs.invites.map((item) => ({
			x: new Date(item.day), // Convert string date to Date object
			y: item.count
		}))
	);

	const meetings = $derived(
		data.graphs.meetings.map((item) => ({
			x: new Date(item.day), // Convert string date to Date object
			y: item.count
		}))
	);

	$inspect(invites, meetings).with(console.log);
</script>

<div class="flex flex-col items-center justify-items-start">
	{#if data?.user}
		<div class="card-border card w-full max-w-sm min-w-xs border-base-300 bg-base-100 card-sm">
			<section class="card-body">
				<h2 class="card-title uppercase">
					Hello, {`${data.user.response_tag ? 'attendee' : 'organiser'}`}!
				</h2>
				<form
					class="mt-4 card-actions"
					method="POST"
					action="?/logout"
					use:enhance={async ({ formData, cancel }) => {
						loading = true;
						return async ({ result, update }) => {
							if (result.data?.error) {
								add_toast({ message: result.data.error, type: 'error', auto: true });
							} else {
								const db = await database();
								await db.delete(new RecordId('crypto', 'user'));
							}

							await update();
							loading = false;
						};
					}}
				>
					<button class="btn flex-1 btn-outline"> Logout </button>
					<a
						href={`/${data.user.response_tag ? 'attendee' : 'organiser'}`}
						class="btn flex-1 btn-primary">Meeting</a
					>
				</form>
			</section>
		</div>
	{:else}
		<div class="card-border card w-full max-w-sm border-base-300 bg-base-100 card-sm">
			<section class="card-body">
				<h1 class="card-title uppercase">
					Join Meeting {sign_in === 'organiser'
						? 'as Organiser'
						: sign_in === 'attendee'
							? 'as Attendee'
							: ''}
				</h1>

				{#if sign_in === 'organiser'}
					<form
						method="POST"
						action="?/organiser"
						use:enhance={async ({ formData, cancel }) => {
							loading = true;
							if (!tag || !salt || password.length === 0) {
								add_toast({ message: 'Enter meeting tag and password', type: 'error', auto: true });
								cancel();
								loading = false;
							} else {
								const saltBuffer = decodeHex(salt);

								const hash_auth = await hashAuthenticationPass(password, saltBuffer);
								formData.append('password_hash', hash_auth);
								formData.append('meeting_tag', tag);

								const hash_encrypt = await hashEncryptionPass(password, saltBuffer);
								const db = await database();
								await db
									.upsert(new RecordId('crypto', 'user'), { key: hash_encrypt })
									.catch((err) => {
										add_toast({
											message: 'Failed to save encryption keys',
											type: 'error',
											auto: true
										});
										cancel();
										loading = false;
									});
							}

							return async ({ result, update }) => {
								if (result.data?.error) {
									const db = await database();
									await db.delete(new RecordId('crypto', 'user'));
									add_toast({ message: result.data.error, type: 'error', auto: true });
								}

								await update();
								loading = false;
							};
						}}
					>
						<fieldset class="fieldset">
							{#if salt}
								<label for="password" class="fieldset-legend">Password</label>
								<input
									bind:value={password}
									autocomplete="off"
									type="password"
									class="input w-full"
									placeholder="Password"
								/>
							{:else}
								<label for="meeting_tag" class="fieldset-legend">Meeting tag</label>
								<input
									id="meeting_tag"
									bind:value={tag}
									autocomplete="off"
									type="text"
									class="input w-full"
									placeholder="ZA_BW_CA"
								/>
							{/if}
						</fieldset>
						<div class="card-actions justify-end">
							<button
								onclick={() => {
									sign_in = '';
									reset();
								}}
								disabled={loading}
								class="btn mt-4 flex-1 btn-outline"
								type="button">Cancel</button
							>
							{#if salt}
								<button disabled={loading} class={`btn mt-4 flex-1 btn-accent`} type="submit"
									>Join</button
								>
							{:else}
								<button
									onclick={get_organiser_salt}
									disabled={loading}
									class={`btn mt-4 flex-1 btn-accent`}
									type="button">Continue</button
								>
							{/if}
						</div>
					</form>
				{:else if sign_in === 'attendee'}
					<form
						method="POST"
						action="?/attendee"
						use:enhance={async ({ formData, cancel }) => {
							loading = true;
							if (!tag || !salt || password.length === 0) {
								add_toast({ message: 'Enter meeting tag and password', type: 'error', auto: true });
								cancel();
								loading = false;
							} else {
								const salt_buffer = decodeHex(salt);

								const hash_auth = await hashAuthenticationPass(password, salt_buffer);
								formData.append('password_hash', hash_auth);
								formData.append('response_tag', tag);

								const hash_encrypt = await hashEncryptionPass(password, salt_buffer);
								const db = await database();
								await db
									.upsert(new RecordId('crypto', 'user'), { key: hash_encrypt })
									.catch((err) => {
										add_toast({
											message: 'Failed to save encryption keys',
											type: 'error',
											auto: true
										});
										cancel();
										loading = false;
									});
							}

							return async ({ result, update }) => {
								if (result.data?.error) {
									const db = await database();
									await db.delete(new RecordId('crypto', 'user'));
									add_toast({ message: result.data.error, type: 'error', auto: true });
								}

								await update();
								loading = false;
							};
						}}
					>
						<fieldset class="fieldset">
							{#if salt}
								<label for="password" class="fieldset-legend">Password</label>
								<input
									id="password"
									bind:value={password}
									autocomplete="off"
									type="password"
									class="input w-full"
									placeholder="Password"
								/>
							{:else}
								<label for="response_tag" class="fieldset-legend">Response tag</label>
								<input
									id="response_tag"
									bind:value={tag}
									autocomplete="off"
									type="text"
									class="input w-full"
									placeholder="GH_NG_RU"
								/>
							{/if}
						</fieldset>
						<div class="card-actions justify-end">
							<button
								onclick={() => {
									sign_in = '';
									reset();
								}}
								disabled={loading}
								class="btn mt-4 flex-1 btn-outline"
								type="button">Cancel</button
							>
							{#if salt}
								<button disabled={loading} class={`btn mt-4 flex-1 btn-accent`} type="submit"
									>Join</button
								>
							{:else}
								<button
									onclick={get_attendee_salt}
									disabled={loading}
									class={`btn mt-4 flex-1 btn-accent`}
									type="button">Continue</button
								>
							{/if}
						</div>
					</form>
				{/if}

				{#if sign_in !== 'attendee' && sign_in !== 'organiser'}
					<div class="mt-2 card-actions flex-col">
						<button
							onclick={() => {
								sign_in = 'organiser';
							}}
							type="button"
							class="btn w-full btn-neutral">As Organiser</button
						>
						<div class="divider">OR</div>
						<button
							onclick={() => {
								sign_in = 'attendee';
							}}
							type="button"
							class="btn w-full btn-neutral">As Attendee</button
						>
					</div>
				{/if}
			</section>
		</div>
	{/if}
	<div class="card-border card mt-4 w-full max-w-sm min-w-xs border-base-300 bg-base-100 card-sm">
		<div class="card-body">
			<h2 class="card-title uppercase">Meeting Invitation</h2>
			<div class="mt-4 card-actions flex-row justify-evenly">
				<a href="/respond" class="btn w-auto flex-1 btn-error">Respond</a>
				<a href="/create" class="btn w-auto flex-1 btn-accent">Create</a>
			</div>
		</div>
	</div>

	<div class="card-border card mt-4 w-full min-w-xs bg-base-200 card-xs">
		<div class="card-body items-center text-center">
			<h2 class="text-4xl font-black tracking-widest text-neutral uppercase">HalfHour</h2>
			<span class="text-lg font-light opacity-70"
				>Meet with Internet strangers without sharing personal info beforehand</span
			>
			<div role="tablist" class="tabs-border mt-4 tabs tabs-md">
				<a role="tab" href="#statistics" class={`tab ${view === '#statistics' ? 'tab-active' : ''}`}
					>Statistics</a
				>
				<a role="tab" href="#tutorial" class={`tab ${view === '#tutorial' ? 'tab-active' : ''}`}
					>Tutorial</a
				>
				<a
					role="tab"
					href="https://github.com/halfhourhq"
					target="_blank"
					rel="noreferrer"
					class={`tab ${view === '#opensource' ? 'tab-active' : ''}`}
					>Open Source <span class="ml-2"><SquareArrowOutUpRight size={15} /></span></a
				>
			</div>
			{#if view === '#statistics'}
				<div class="card-border card mt-8 w-full max-w-5xl min-w-xs card-sm">
					<div class="card-body gap-10 md:flex-row">
						<div class="mb-4 flex h-[20rem] w-full flex-col items-center">
							<h3 class="card-title">Invites</h3>
							<LayerCake
								x="x"
								y="y"
								data={invites}
								xScale={scaleTime()}
								yDomain={[0, 10]}
								padding={{ top: 8, right: 10, bottom: 20, left: 10 }}
							>
								<Svg>
									<AxisX
										ticks={7}
										format={(d) =>
											d.toLocaleDateString('en-US', { month: 'short', day: 'numeric' })}
									/>
									<AxisY />
									<LineChart />
								</Svg>
							</LayerCake>
						</div>
						<div class="mb-4 flex h-[20rem] w-full flex-col items-center">
							<h3 class="card-title">Meetings</h3>
							<LayerCake
								x="x"
								y="y"
								data={meetings}
								xScale={scaleTime()}
								yDomain={[0, 10]}
								padding={{ top: 8, right: 10, bottom: 20, left: 10 }}
							>
								<Svg>
									<AxisX
										ticks={7}
										format={(d) =>
											d.toLocaleDateString('en-US', { month: 'short', day: 'numeric' })}
									/>
									<AxisY />
									<LineChart />
								</Svg>
							</LayerCake>
						</div>
					</div>
					<div class="row-auto mt-16 grid grid-cols-1 gap-2 sm:grid-cols-3 lg:grid-cols-3">
						<div class="card-body items-end">
							<div class="stats w-full stats-vertical shadow">
								<div class="stat place-items-center">
									<div class="stat-title text-neutral">Total Messages</div>
									<div class="stat-value">{number_size(data.meetings.total_messages)}</div>
								</div>
								<div class="stat place-items-center">
									<div class="stat-title text-neutral">Total Storage</div>
									<div class="stat-value">{data_size(data.meetings.total_storage)}</div>
								</div>
							</div>
						</div>

						<div class="card-body items-end">
							<div class="stats w-full stats-vertical shadow">
								<div class="stat place-items-center">
									<div class="stat-title text-neutral">Active Invites</div>
									<div class="stat-value">{number_size(data.meetings.total_active_invites)}</div>
								</div>
								<div class="stat place-items-center">
									<div class="stat-title text-neutral">Active Meetings</div>
									<div class="stat-value">
										{number_size(data.meetings.total_active_connections)}
									</div>
								</div>
							</div>
						</div>

						<div class="card-body items-end">
							<div class="stats w-full stats-vertical shadow">
								<div class="stat place-items-center">
									<div class="stat-title text-neutral">Median Responses</div>
									<div class="stat-value">{number_size(data.meetings.median_responses ?? 0)}</div>
								</div>

								<div class="stat place-items-center">
									<div class="stat-title text-neutral">Frequent Responses</div>
									<div class="stat-value">{number_size(data.meetings.mode_responses ?? 0)}</div>
								</div>
							</div>
						</div>
					</div>
					<div class="mt-16 mb-16 card-body items-center">
						<h3 class="card-title">Status</h3>
						<div class="flex items-stretch gap-5 pt-8 md:gap-10">
							<div class="flex flex-col items-center justify-between">
								<div class="mb-4 inline-grid *:[grid-area:1/1]">
									{#if data.jobs.files.last_success}
										<div class="status status-xl animate-ping status-success"></div>
										<div aria-label="status" class="status status-xl status-success"></div>
									{:else}
										<div class="status animate-ping status-error"></div>
										<div aria-label="status" class="status status-error"></div>
									{/if}
								</div>
								<span class="text-[0.8rem]"
									>{data.jobs.files.last_success
										? 'Files Task Completed'
										: 'Files Task Failed'}</span
								>
							</div>

							<div class="flex flex-col items-center justify-between">
								<div class="mb-4 inline-grid *:[grid-area:1/1]">
									{#if data.jobs.organisers.last_success}
										<div class="status status-xl animate-ping status-success"></div>
										<div aria-label="status" class="status status-xl status-success"></div>
									{:else}
										<div class="status animate-ping status-error"></div>
										<div aria-label="status" class="status status-error"></div>
									{/if}
								</div>
								<span class="text-[0.8rem]"
									>{data.jobs.organisers.last_success
										? 'Organisers Task Completed'
										: 'Organisers Task Failed'}</span
								>
							</div>

							<div class="flex flex-col items-center justify-between">
								<div class="mb-4 inline-grid *:[grid-area:1/1]">
									{#if data.jobs.attendees.last_success}
										<div class="status status-xl animate-ping status-success"></div>
										<div aria-label="status" class="status status-xl status-success"></div>
									{:else}
										<div class="status animate-ping status-error"></div>
										<div aria-label="status" class="status status-error"></div>
									{/if}
								</div>
								<span class="text-[0.8rem]"
									>{data.jobs.attendees.last_success
										? 'Attendees Task Completed'
										: 'Attendees Task Failed'}</span
								>
							</div>

							<div class="flex flex-col items-center justify-between">
								<div class="mb-4 inline-grid *:[grid-area:1/1]">
									{#if data.jobs.sessions.last_success}
										<div class="status status-xl animate-ping status-success"></div>
										<div aria-label="status" class="status status-xl status-success"></div>
									{:else}
										<div class="status animate-ping status-error"></div>
										<div aria-label="status" class="status status-error"></div>
									{/if}
								</div>
								<span class="text-[0.8rem]"
									>{data.jobs.sessions.last_success
										? 'Sessions Task Completed'
										: 'Sessions Task Failed'}</span
								>
							</div>
						</div>
					</div>
				</div>
			{/if}
			{#if view === '#tutorial'}
				<ul class="steps steps-vertical text-left">
					<li class="step step-accent">Organiser schedules a meeting.</li>
					<li class="step step-accent text-left">Organiser shares meeting tag with attendee.</li>
					<li class="step step-secondary">Attendee responds to meeting tag.</li>
					<li class="step step-secondary">Attendee shares response tag with organiser.</li>
					<li class="step step-accent">Organiser logs back to accept the response tag.</li>
					<li class="step step-neutral">Attendee & organiser are connected.</li>
					<li class="step step-neutral">Meeting starts as scheduled.</li>
					<li class="step step-neutral">Meeting ends after 30 minutes.</li>
					<li class="step step-neutral">Everything is deleted.</li>
				</ul>
				<iframe
					class="w-full max-w-3xl rounded-3xl"
					width="775"
					height="436"
					src="https://www.youtube.com/embed/j1aNMu8JkA4"
					title="How to use HalfHour anonymous scheduled chats"
					frameborder="0"
					allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
					referrerpolicy="strict-origin-when-cross-origin"
					allowfullscreen
				></iframe>
			{/if}
		</div>
	</div>
</div>

{#if loading}
	<div class="toast-top toast-center toast">
		<div class={`btn btn-circle btn-primary`}>
			<span class="loading loading-md loading-spinner"></span>
		</div>
	</div>
{/if}

<div class="toast-top toast-center toast">
	{#each toasts as toast (toast.id)}
		<div class={`alert alert-${toast.type}`}>
			<span class="font-bold">{toast.message}</span>
		</div>
	{/each}
</div>
