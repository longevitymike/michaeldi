<script lang="ts">
	import '../app.css';
	import { onMount } from 'svelte';

	let { children } = $props();

	const site = {
		name: 'Michael Di',
		title: 'Michael Di',
		description: 'Builder. US + China.',
		url: 'https://michaeldi.com',
		image: 'https://michaeldi.com/og-image.png',
		twitter: '@michaeldi_'
	};

	// Smooth scroll with Lenis
	onMount(async () => {
		const Lenis = (await import('lenis')).default;
		const lenis = new Lenis({
			duration: 1.2,
			easing: (t: number) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
			smoothWheel: true
		});

		function raf(time: number) {
			lenis.raf(time);
			requestAnimationFrame(raf);
		}
		requestAnimationFrame(raf);
	});
</script>

<svelte:head>
	<!-- Primary Meta Tags -->
	<title>{site.title}</title>
	<meta name="title" content={site.title} />
	<meta name="description" content={site.description} />
	<meta name="author" content={site.name} />
	<meta name="robots" content="index, follow" />
	<link rel="canonical" href={site.url} />

	<!-- Open Graph / Facebook -->
	<meta property="og:type" content="website" />
	<meta property="og:url" content={site.url} />
	<meta property="og:title" content={site.title} />
	<meta property="og:description" content={site.description} />
	<meta property="og:image" content={site.image} />
	<meta property="og:site_name" content={site.name} />
	<meta property="og:locale" content="en_US" />

	<!-- Twitter -->
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:url" content={site.url} />
	<meta name="twitter:title" content={site.title} />
	<meta name="twitter:description" content={site.description} />
	<meta name="twitter:image" content={site.image} />
	<meta name="twitter:site" content={site.twitter} />
	<meta name="twitter:creator" content={site.twitter} />

	<!-- Favicon -->
	<link rel="icon" href="/favicon.svg" type="image/svg+xml" />
	<link rel="apple-touch-icon" href="/apple-touch-icon.png" />

	<!-- Fonts -->
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Space+Mono:wght@400&display=swap" rel="stylesheet" />

	<!-- Schema.org Person structured data -->
	{@html `<script type="application/ld+json">
	{
		"@context": "https://schema.org",
		"@type": "Person",
		"name": "Michael Di",
		"url": "https://michaeldi.com",
		"jobTitle": "Founder & CEO",
		"worksFor": {
			"@type": "Organization",
			"name": "YouthPerformance"
		},
		"sameAs": [
			"https://twitter.com/michaeldi_",
			"https://linkedin.com/in/michaeldi",
			"https://github.com/michaeldi"
		],
		"description": "Builder. US + China."
	}
	</script>`}
</svelte:head>

{@render children()}
