<script lang="ts">
	import type { ClassValue } from 'svelte/elements';
	import type { Snippet } from 'svelte';

	let {
		href,
		label,
		children,
		class: className,
		...rest
	}: {
		href?: string;
		label: string;
		children: Snippet;
		class?: ClassValue;
	} & Record<string, unknown> = $props();

	// use derived to pass in className prop
	const controlClass = $derived([
		'inline-block transition duration-300 hover:scale-125 hover:text-accent-2 focus-visible:scale-125',
		className
	]);
</script>

<div class="group relative">
	{#if href}
		<a
			{...rest}
			{href}
			target="_blank"
			rel="external noopener noreferrer"
			aria-label={label}
			class={controlClass}
		>
			{@render children()}
		</a>
	{:else}
		<button {...rest} aria-label={label} class={controlClass}>
			{@render children()}
		</button>
	{/if}
	<span
		aria-hidden="true"
		class="pointer-events-none invisible absolute top-full left-1/2 z-1 mt-1.5 -translate-x-1/2 rounded-md border border-muted/40 bg-subtle px-2 py-1 text-sm whitespace-nowrap text-ink opacity-0 shadow-md transition-[opacity,visibility] duration-150 group-hover:visible group-hover:opacity-100 group-hover:delay-333 group-has-[:focus-visible]:visible group-has-[:focus-visible]:opacity-100 motion-reduce:transition-none"
	>
		<span
			class="absolute -top-1 left-1/2 size-2 -translate-x-1/2 rotate-45 border-t border-l border-muted/40 bg-subtle"
		></span>
		{label}
	</span>
</div>
