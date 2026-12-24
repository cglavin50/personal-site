<script lang="ts">
	import type { Snippet } from 'svelte';

	let {
		href,
		label,
		children,
		...rest
	}: { href?: string; label: string; children: Snippet } & Record<string, unknown> = $props();
</script>

{#if href}
	<a
		{href}
		target="_blank"
		rel="external noopener noreferrer"
		aria-label={label}
		class="transition duration-300 hover:scale-110 hover:text-accent-2 focus-visible:scale-110"
		{...rest}
	>
		{@render children()}
	</a>
{:else}
	<button
		aria-label={label}
		class="transition duration-300 hover:scale-110 hover:text-accent-2 focus-visible:scale-110"
		{...rest}
	>
		{@render children()}
	</button>
{/if}
