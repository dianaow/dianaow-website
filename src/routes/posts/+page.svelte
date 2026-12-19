<script lang="ts">
	import { formatDate } from '$lib/utils'
	import Seo from '$lib/Seo.svelte'

	export let data
	$: console.log('data', data.posts)
	$: roundups = data.posts.filter(d => d.type === 'roundup')
	$: posts = data.posts.filter(d => d.type !== 'roundup' && d.type !== 'casestudy')
	$: cases = data.posts.filter(d => d.type === 'casestudy')
</script>

<Seo
	title="Writing | Diana Ow"
	description="Blog posts, case studies, and monthly roundups on data visualization, web development, and interactive graphics."
	path="/posts"
/>

<article class="p-10 lg:p-20">
	<h1 style="color: white">Writing</h1>

	<section aria-labelledby="roundup-heading">
		<h2 id="roundup-heading" style="color: white">Monthly Roundup</h2>
		{#each roundups as post}
			<div class="pb-4">
				<a href={'/posts/' + post.slug} class="title"><h3>{post.title}</h3></a>
				<p>{post.description}</p>
			</div>
		{/each}
	</section>

	<section class="mt-12" aria-labelledby="casestudy-heading">
		<h2 id="casestudy-heading" style="color: white">Case Studies</h2>
		{#each cases as post}
			<div class="pb-4">
				<a href={'/posts/' + post.slug} class="title"><h3>{post.title}</h3></a>
				<p class="date">{formatDate(post.date)}</p>
				<p>{post.description}</p>
				<div class="tags">
					{#each post.categories as category}
						<button type="button">{category}</button>
					{/each}
				</div>
			</div>
		{/each}
	</section>

	<section class="mt-12" aria-labelledby="blog-heading">
		<h2 id="blog-heading" style="color: white">Blog</h2>
		{#each posts as post}
			<div class="pb-4">
				<a href={'/posts/' + post.slug} class="title"><h3>{post.title}</h3></a>
				<p class="date">{formatDate(post.date)}</p>
				<p>{post.description}</p>
				<div class="tags">
					{#each post.categories as category}
						<button type="button">{category}</button>
					{/each}
				</div>
			</div>
		{/each}
	</section>
</article>
