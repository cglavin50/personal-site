<script lang="ts">
	import IconLink from '#lib/components/IconLink.svelte';
	import PortraitCard from '#lib/components/PortraitCard.svelte';
</script>

<div class="mx-3xl flex justify-between px-6">
	<div class="mx-auto mb-auto flex grow-2 flex-col gap-4 px-8 py-6 text-lg">
		<div>
			<h1 class="w-full min-w-20 pb-2 text-5xl font-medium tracking-tight text-accent">
				Hi, I'm Cooper!
			</h1>
			<i>Washington, DC</i>
		</div>
		<p>
			I am a software engineer at <a
				href="https://www.citian.co/about"
				target="_blank"
				class="text-accent-2 underline decoration-accent-2/40 decoration-2 underline-offset-4 transition-colors hover:decoration-accent-2"
			>
				Citian
			</a>, building systems to help improve pedestrian accessibility and improve local
			infrastructure.
		</p>
		<p>
			I work end-to-end: fullstack <strong class="text-accent">(TypeScript, Go)</strong>,
			infrastructure
			<strong class="text-accent">(OpenTofu/Terraform, CDK)</strong>, and the system design. I care
			about working together to define engineering workflows that best suite each project.
		</p>

		<p>
			I am passionate about implementing AI in a secure, responsible, and maintainable way that
			empowers developers to produce better software.
		</p>

		<strong class="text-accent">My Links:</strong>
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
		</div>
	</div>
	<PortraitCard class="w-2/5" />
</div>
