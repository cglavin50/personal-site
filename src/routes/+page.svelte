<script lang="ts">
	import { onMount } from 'svelte';
	import IconLink from '#lib/components/IconLink.svelte';
	import PortraitCard from '#lib/components/PortraitCard.svelte';

	type Theme = 'light' | 'dark';

	// default to light, <head> handles flickering
	// low risk, we aren't overriding this is just used for initial render of the icon anyways
	let theme: Theme = $state('light');
	onMount(() => {
		theme = (document.documentElement.getAttribute('data-theme') as Theme) ?? 'light';
	});

	function setTheme(next: Theme) {
		document.documentElement.setAttribute('data-theme', next);
		localStorage.setItem('theme', next);
		theme = next;
	}

	function toggleTheme() {
		setTheme(document.documentElement.getAttribute('data-theme') === 'dark' ? 'light' : 'dark');
	}
</script>

<div class="mx-3xl flex justify-between px-6">
	<!-- TODO: fix spacing to make image a little shorter  -->
	<div class="mx-auto mb-auto flex grow-2 flex-col gap-4 px-8 py-4 text-lg">
		<!-- TODO: add accent color -->
		<h1 class="w-full min-w-20 text-3xl font-medium tracking-tight text-accent">Hi, I'm Cooper</h1>
		<p>
			I'm a software engineer at <a
				href="https://www.citian.co/about"
				target="_blank"
				class="text-accent"
			>
				Citian
			</a>, building systems to help improve pedestrian accessibility and improve local
			infrastructure.
		</p>
		<p>
			I work end-to-end: fullstack <strong>(TypeScript, Go)</strong>, infrastructure
			<strong>(OpenTofu/Terraform, CDK)</strong>, and the system design and engineering workflows
			that tie projects together.
		</p>

		<p>
			I care about implementing AI in a secure, responsible, and maintainable way that empowers
			developers to produce better software.
		</p>

		<div class="flex gap-4">
			<IconLink href="https://github.com/cglavin50" label="github link">
				<span class="icon-[ant-design--github-filled]"></span>
			</IconLink>

			<IconLink href="https://www.linkedin.com/in/cooper-glavin-5852351aa/" label="linkedin link">
				<span class="icon-[ant-design--linkedin-filled]"></span>
			</IconLink>

			<IconLink
				href="https://cglavin50.github.io/resume/cooper_glavin_resume.pdf"
				label="resume pdf"
			>
				<span class="icon-[ant-design--file-pdf-filled]"></span>
			</IconLink>

			<IconLink label="toggle contrast mode" onclick={toggleTheme}>
				{#if theme === 'light'}
					<span class="icon-[ant-design--moon-outlined]"></span>
				{:else}
					<span class="icon-[ant-design--sun-filled]"></span>
				{/if}
			</IconLink>
		</div>
	</div>
	<PortraitCard class="ml-auto w-3/5" />
</div>
