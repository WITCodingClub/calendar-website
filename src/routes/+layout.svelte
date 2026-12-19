<script lang="ts">
	import { browser } from '$app/environment';
	import { beforeNavigate } from '$app/navigation';
	import { page } from '$app/state';
	import favicon from '$lib/assets/favicon.png';
	import { SHARE_IMAGE_URL, SITE_NAME, canonicalUrl, metaFor } from '$lib/site';
	import BottomBar from '$lib/components/BottomBar.svelte';
	import TopBar from '$lib/components/TopBar.svelte';
	import { DOCS, docPath } from '$lib/docs';
	import { GUIDES, guidePath } from '$lib/guides';
	import { selected } from '$lib/store.svelte';
	import { cubicInOut } from 'svelte/easing';
	import { get, writable } from 'svelte/store';
	import { fly } from 'svelte/transition';
	import '../app.css';
	import '../main.css';

	let { children } = $props();

	const meta = $derived(metaFor(page.url.pathname));

	const order = [
		'/',
		'/about',
		'/guides',
		...GUIDES.map((guide) => guidePath(guide.slug)),
		...DOCS.map((doc) => docPath(doc.slug)),
		'/catalog',
		'/changelog',
		'/contact',
		'/privacy',
		'/tos',
		'/security'
	];
	const inX = writable(0);
	const outX = writable(0);
	const activeTransitions = writable(0);
	const skipAnim = writable(false);
	const slide = writable(true);
	const animate = $derived(!$skipAnim);
	const duration = $derived($skipAnim ? 0 : $slide ? 500 : 250);
	const inParams = $derived(
		$slide
			? { x: $inX, opacity: 1, duration, easing: cubicInOut }
			: { opacity: 0, duration, delay: $skipAnim ? 0 : 100, easing: cubicInOut }
	);
	const outParams = $derived(
		$slide
			? { x: $outX, opacity: 1, duration, easing: cubicInOut }
			: { opacity: 0, duration: $skipAnim ? 0 : 200, easing: cubicInOut }
	);

	// A page that is not listed, such as /catalog/courses/COMP1000, takes the
	// place of the closest listed page above it, and its depth below that page
	// decides whether the slide goes forward or back.
	function place(path: string) {
		const depth = path.split('/').filter(Boolean).length;
		if (path === '/') return { idx: 0, depth };
		for (let p = path; p; p = p.slice(0, p.lastIndexOf('/'))) {
			const idx = order.indexOf(p);
			if (idx !== -1) return { idx, depth };
		}
		return { idx: -1, depth };
	}

	beforeNavigate(({ from, to }) => {
		const a = place(from?.url.pathname ?? page.url.pathname);
		const b = place(to?.url.pathname ?? page.url.pathname);
		// Pages with no direction between them, such as two courses, fade, as
		// they would sit on top of each other for the whole of a slide.
		const sameSection = a.idx === b.idx;
		slide.set(a.idx !== -1 && b.idx !== -1 && (!sameSection || a.depth !== b.depth));
		if (!get(slide)) return;
		const forward = sameSection ? b.depth > a.depth : b.idx > a.idx;
		const dist = browser ? Math.ceil(window.innerWidth) : 120;
		inX.set(forward ? dist : -dist);
		outX.set(forward ? -dist : dist);
	});

	// The top bar also sets the value to the path it has just arrived at, which
	// is not a new navigation, so it must not cut the transition short.
	selected.subscribe((value) => {
		if (value !== page.url.pathname && get(activeTransitions) > 0) {
			activeTransitions.set(0);
			skipAnim.set(true);
			setTimeout(() => skipAnim.set(false));
		}
	});
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<link rel="preload" as="image" href="/calendar 2.webp" />
	<link rel="preload" as="image" href="/calendar.webp" />
	<link rel="preload" as="image" href="/help.webp" />
	<title>WIT-Calendar</title>
	{#if meta}
		<meta name="description" content={meta.description} />
		<link rel="canonical" href={canonicalUrl(page.url.pathname)} />
		<meta property="og:type" content="website" />
		<meta property="og:site_name" content={SITE_NAME} />
		<meta property="og:title" content={meta.title} />
		<meta property="og:description" content={meta.description} />
		<meta property="og:url" content={canonicalUrl(page.url.pathname)} />
		<meta property="og:image" content={SHARE_IMAGE_URL} />
		<meta property="og:image:alt" content="The WIT-Calendar extension showing a class schedule" />
		<meta name="twitter:card" content="summary_large_image" />
	{/if}
</svelte:head>

<TopBar />

<div
	class="relative flex min-h-screen flex-col overflow-hidden overflow-x-hidden overflow-y-hidden"
>
	{#key page.url.pathname}
		<div
			in:fly={inParams}
			out:fly={outParams}
			onintrostart={() => activeTransitions.update((n) => n + 1)}
			onoutrostart={() => activeTransitions.update((n) => n + 1)}
			onintroend={() => activeTransitions.update((n) => Math.max(0, n - 1))}
			onoutroend={() => activeTransitions.update((n) => Math.max(0, n - 1))}
			class:absolute={$activeTransitions > 0 && animate}
			class:inset-0={$activeTransitions > 0 && animate}
			class="flex-1"
		>
			{@render children()}
		</div>
	{/key}
	<BottomBar />
</div>
