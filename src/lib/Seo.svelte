<script>
	import * as config from '$lib/config'

	/** @type {string} */
	export let title = 'Diana Ow - Data Visualization & Web Development Portfolio'
	/** @type {string} */
	export let description =
		"Diana Ow's portfolio showcasing data visualization and web development projects"
	/** @type {string} Path relative to site root, e.g. `/about` */
	export let path = '/'
	/** @type {string | undefined} Absolute or site-relative image URL */
	export let image = undefined
	/** @type {'website' | 'article'} */
	export let type = 'website'

	const siteOrigin = config.url.replace(/\/$/, '')
	const defaultImage = `${siteOrigin}/og-image.png`

	$: canonical = path === '/' ? `${siteOrigin}/` : `${siteOrigin}${path.startsWith('/') ? path : `/${path}`}`
	$: ogImage = image
		? image.startsWith('http')
			? image
			: `${siteOrigin}${image.startsWith('/') ? image : `/${image}`}`
		: defaultImage
</script>

<svelte:head>
	<title>{title}</title>
	<meta name="description" content={description} />
	<link rel="canonical" href={canonical} />
	<meta property="og:title" content={title} />
	<meta property="og:description" content={description} />
	<meta property="og:type" content={type} />
	<meta property="og:url" content={canonical} />
	<meta property="og:image" content={ogImage} />
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:site" content="@notforcasual" />
	<meta name="twitter:title" content={title} />
	<meta name="twitter:description" content={description} />
	<meta name="twitter:image" content={ogImage} />
</svelte:head>
