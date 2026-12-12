<script lang="ts">
	import type { PageProps } from './$types';

	let { data }: PageProps = $props();

	try {
		const post = await import(`#lib/server/writings/`);

		return {
			content: post.default,
			meta: post.metadata
		};
	} catch (e) {
		error(404, `Could not find ${params.slug}`);
	}
</script>

<h1>{data.title}</h1>
<div>{@html data.content}</div>
