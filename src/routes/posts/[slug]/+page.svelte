<script lang="ts">
	import { formatDate } from '$lib/utils'
	import Seo from '$lib/Seo.svelte'
	import { page } from '$app/stores'

	export let data

	$: path = `/posts/${$page.params.slug}`
</script>

<Seo
	title={data.meta.title}
	description={data.meta.description}
	path={path}
	image={data.meta.thumbnail}
	type="article"
/>

{#if data.meta.type !== 'casestudy'}
<article>
	<header>
		<hgroup>
			<h1>{data.meta.title}</h1>
			<p>Published at {formatDate(data.meta.date)}</p>
		</hgroup>

		{#if data.meta.categories?.length}
			<div class="tags">
				{#each data.meta.categories as category}
					<button type="button">{category}</button>
				{/each}
			</div>
		{/if}
	</header>

	<section>
		<svelte:component this={data.content} />
	</section>
</article>
{/if}

{#if data.meta.type === 'casestudy'}
<article class="centered">
	<header style="text-align: center;">
		<hgroup>
			<h1>{data.meta.title}</h1>
		</hgroup>

		{#if data.meta.image}
			<div class="image-container">
				<img src={data.meta.image} alt={data.meta.title} style="border-radius: 8px;"/>
			</div>
		{/if}

		<div class="tags" style="text-align: center;">
			<p style="font-size: 0.75em;">{formatDate(data.meta.date)}</p>
			{#each data.meta.categories as category}
				<button type="button">{category}</button>
			{/each}
		</div>

		{#if data.meta.website || data.meta.github}
			<nav class="links" style="text-align: center;" aria-label="Project links">
				{#if data.meta.website}
					<a href={data.meta.website} target="_blank" rel="noopener noreferrer" style="margin-right: 10px;">Website</a>
				{/if}
				{#if data.meta.github}
					<a href={data.meta.github} target="_blank" rel="noopener noreferrer" style="margin-right: 10px;">GitHub</a>
				{/if}
			</nav>
		{/if}
	</header>

	<section>
		<svelte:component this={data.content} />
	</section>
</article>
{/if}

<style>
  .centered {
    max-width: 1000px;
    margin: 0 auto;
  }
</style>
