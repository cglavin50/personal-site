<script lang="ts">
	import { onMount } from 'svelte';

	type Theme = 'light' | 'dark';

	let {
		class: classProp = '',
		hidden = false,
		ontoggle
	}: { class?: string; hidden?: boolean; ontoggle?: (theme: Theme) => void } = $props();

	// default to light, <head> handles flickering; only drives the initial icon
	let theme: Theme = $state('light');
	onMount(() => {
		theme = (document.documentElement.getAttribute('data-theme') as Theme) ?? 'light';
	});

	function toggleTheme() {
		const next: Theme = theme === 'dark' ? 'light' : 'dark';
		document.documentElement.setAttribute('data-theme', next);
		localStorage.setItem('theme', next);
		theme = next;
		ontoggle?.(next);
	}
</script>

<button
	type="button"
	aria-label={theme === 'light' ? 'Switch to dark mode' : 'Switch to light mode'}
	onclick={toggleTheme}
	class={[
		'flex rounded-full border-2 border-accent bg-canvas p-1.5 text-[0.5rem] text-accent shadow-md transition duration-200',
		hidden
			? 'pointer-events-none opacity-0'
			: 'opacity-80 hover:scale-110 hover:opacity-100 focus-visible:scale-110 focus-visible:opacity-100',
		classProp
	]}
>
	{#if theme === 'light'}
		<span class="icon-[ant-design--moon-filled]"></span>
	{:else}
		<span class="icon-[ant-design--sun-filled]"></span>
	{/if}
</button>
