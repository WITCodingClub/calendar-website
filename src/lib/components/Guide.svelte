<script lang="ts">
	// The frame of every guide page: the title, a link back to the overview, a
	// menu of every guide and this guide's sections, the guide's text, and links
	// to the guides before and after it. The titles and the order come from
	// src/lib/guides.ts. The sections are the guide's h2 headings that have an id.
	import type { Snippet } from 'svelte';
	import type { Pathname } from '$app/types';
	import { resolve } from '$app/paths';
	import { Button } from 'm3-svelte';
	import { selected } from '$lib/store.svelte';
	import { GUIDES, guideFor, guidePath, neighborsOf } from '$lib/guides';

	let { slug, children }: { slug: string; children: Snippet } = $props();

	const guide = $derived(guideFor(slug));
	const neighbors = $derived(neighborsOf(slug));

	// Every guide is its own route, so its path is a real Pathname.
	const hrefFor = (slug: string) => resolve(guidePath(slug) as Pathname);

	let article: HTMLElement | undefined = $state();
	let sections = $state<{ id: string; title: string }[]>([]);
	let activeSection = $state('');
	let menuOpen = $state(false);

	// Read the sections from the page, and mark the one being read: the last
	// heading that has scrolled above the top quarter of the window. At the end
	// of the page, the last section is marked even if its heading is lower.
	$effect(() => {
		if (!article) return;
		const headings = [...article.querySelectorAll<HTMLElement>('h2[id]')];
		sections = headings.map((heading) => ({ id: heading.id, title: heading.textContent ?? '' }));

		const update = () => {
			const line = window.innerHeight / 4;
			let current = headings[0]?.id ?? '';
			for (const heading of headings) {
				if (heading.getBoundingClientRect().top > line) break;
				current = heading.id;
			}
			const atEnd =
				window.innerHeight + window.scrollY >= document.documentElement.scrollHeight - 2;
			if (atEnd && headings.length) current = headings[headings.length - 1].id;
			activeSection = current;
		};
		update();
		window.addEventListener('scroll', update, { passive: true });
		window.addEventListener('resize', update, { passive: true });
		return () => {
			window.removeEventListener('scroll', update);
			window.removeEventListener('resize', update);
		};
	});
</script>

{#snippet menu(label: string)}
	<nav class="guide-menu" aria-label={label}>
		<a class="menu-all" href={resolve('/guides')}>All guides</a>
		<ol class="menu-guides">
			{#each GUIDES as item (item.slug)}
				<li>
					<a
						class="menu-guide"
						href={hrefFor(item.slug)}
						aria-current={item.slug === slug ? 'page' : undefined}>{item.title}</a
					>
					{#if item.slug === slug && sections.length}
						<ol class="menu-sections">
							{#each sections as section (section.id)}
								<li>
									<a
										href="#{section.id}"
										aria-current={section.id === activeSection ? 'location' : undefined}
										onclick={() => (menuOpen = false)}>{section.title}</a
									>
								</li>
							{/each}
						</ol>
					{/if}
				</li>
			{/each}
		</ol>
	</nav>
{/snippet}

<svelte:head>
	<title>WIT-Calendar - {guide?.title ?? 'Guide'}</title>
</svelte:head>

<div class="mt-12 md:mt-24 px-4 flex flex-row items-center justify-center text-center">
	<h1 class="roboto-flex-wit-main text-4xl sm:text-5xl md:text-6xl leading-tight">
		{guide?.title}
	</h1>
</div>

<div class="mt-4 peak gap-3 sm:gap-4 px-4 flex flex-wrap items-center justify-center">
	<Button variant="outlined" onclick={() => ($selected = '/guides')}
		><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"
			><path
				fill="currentColor"
				d="M6.325 12.85q-.225-.15-.337-.375T5.874 12t.113-.475t.337-.375l8.15-5.175q.125-.075.263-.112T15 5.825q.4 0 .7.288t.3.712v10.35q0 .425-.3.713t-.7.287q-.125 0-.262-.038t-.263-.112z"
			/></svg
		>
		All guides
	</Button>
</div>

<div class="guide-layout px-4 sm:px-6 mt-8 pb-16">
	<aside class="guide-sidebar">
		{@render menu('Guides')}
	</aside>

	<div class="guide-main max-w-3xl gap-10 flex w-full flex-col">
		<details class="guide-menu-mobile bg-surface-container-high" bind:open={menuOpen}>
			<summary>
				<span>Guides and sections</span>
				<svg
					xmlns="http://www.w3.org/2000/svg"
					width="20"
					height="20"
					viewBox="0 0 24 24"
					aria-hidden="true"
					><path fill="currentColor" d="M12 15.4L6.6 10L8 8.6l4 4l4-4l1.4 1.4z" /></svg
				>
			</summary>
			{@render menu('Guides menu')}
		</details>

		{#if guide}
			<p class="summary text-xl font-medium text-on-surface">{guide.summary}</p>
		{/if}

		<article class="guide-body text-lg text-secondary" bind:this={article}>
			{@render children()}
		</article>

		{#if neighbors.previous || neighbors.next}
			<nav class="pager" aria-label="More guides">
				{#if neighbors.previous}
					<a class="pager-link bg-surface-container-high" href={hrefFor(neighbors.previous.slug)}>
						<span class="text-secondary">Previous</span>
						<span class="text-primary font-bold">{neighbors.previous.title}</span>
					</a>
				{:else}
					<span></span>
				{/if}
				{#if neighbors.next}
					<a class="pager-link next bg-surface-container-high" href={hrefFor(neighbors.next.slug)}>
						<span class="text-secondary">Next</span>
						<span class="text-primary font-bold">{neighbors.next.title}</span>
					</a>
				{/if}
			</nav>
		{/if}
	</div>
</div>

<style>
	.roboto-flex-wit-main {
		font-family: 'Roboto Flex', sans-serif;
		color: var(--color-primary);
		font-optical-sizing: 144;
		font-weight: 900;
		font-style: normal;
		font-variation-settings:
			'slnt' 0,
			'wdth' 129,
			'GRAD' 0,
			'XOPQ' 140,
			'XTRA' 468,
			'YOPQ' 51,
			'YTAS' 750,
			'YTDE' -203,
			'YTFI' 738,
			'YTLC' 514,
			'YTUC' 712;
	}

	.summary {
		margin: 0;
		text-align: center;
		line-height: 1.6;
		text-wrap: pretty;
	}

	/* The guide's text comes from each guide page, so these rules reach into
       it with :global. They are scoped to .guide-body. */
	.guide-body {
		display: flex;
		flex-direction: column;
		gap: 1rem;
	}

	.guide-body :global(h2) {
		font-family: 'Roboto Flex', sans-serif;
		color: var(--color-primary);
		font-weight: 800;
		font-variation-settings:
			'wdth' 129,
			'XTRA' 468;
		font-size: clamp(1.35rem, 2.5vw, 1.85rem);
		line-height: 1.2;
		letter-spacing: -0.02em;
		margin: 1.5rem 0 0;
		scroll-margin-top: 1.5rem;
	}

	.guide-body :global(h3) {
		color: rgb(var(--m3-scheme-on-surface));
		font-weight: 700;
		font-size: 1.2rem;
		margin: 0.75rem 0 0;
		scroll-margin-top: 1.5rem;
	}

	.guide-body :global(p),
	.guide-body :global(li) {
		margin: 0;
		line-height: 1.7;
		text-wrap: pretty;
	}

	.guide-body :global(ol),
	.guide-body :global(ul) {
		margin: 0;
		padding-left: 1.5rem;
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}

	.guide-body :global(ol) {
		list-style: decimal;
	}

	.guide-body :global(ul) {
		list-style: disc;
	}

	.guide-body :global(a) {
		color: var(--color-primary);
		text-decoration: underline;
		text-underline-offset: 0.18em;
	}

	.guide-body :global(strong) {
		color: rgb(var(--m3-scheme-on-surface));
	}

	.guide-body :global(code) {
		font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
		font-size: 0.9em;
		padding: 0.1em 0.35em;
		border-radius: 0.375rem;
		background: rgb(var(--m3-scheme-surface-container-high));
		color: rgb(var(--m3-scheme-on-surface));
	}

	.guide-body :global(pre) {
		margin: 0;
		padding: 1rem 1.25rem;
		border-radius: 0.75rem;
		background: rgb(var(--m3-scheme-surface-container-high));
		overflow-x: auto;
	}

	.guide-body :global(pre code) {
		padding: 0;
		background: none;
	}

	.pager {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 1rem;
	}

	.pager-link {
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
		padding: 1rem 1.25rem;
		border-radius: 1rem;
		transition: filter 0.15s ease;
	}

	.pager-link:hover {
		filter: brightness(1.08);
	}

	.pager-link.next {
		grid-column: 2;
		text-align: right;
	}

	/* Below 80rem the menu is a dropdown above the guide. From 80rem, it is a
	   sidebar that stays in view, and the guide stays centered on the page. */
	.guide-layout {
		display: flex;
		justify-content: center;
	}

	.guide-sidebar {
		display: none;
	}

	@media (min-width: 80rem) {
		.guide-layout {
			display: grid;
			grid-template-columns: 1fr minmax(0, 48rem) 1fr;
			column-gap: 2rem;
		}

		.guide-sidebar {
			display: block;
			grid-column: 1;
			justify-self: end;
			align-self: start;
			position: sticky;
			top: 1.5rem;
			width: 100%;
			max-width: 15rem;
			max-height: calc(100vh - 3rem);
			overflow-y: auto;
		}

		.guide-main {
			grid-column: 2;
		}

		.guide-menu-mobile {
			display: none;
		}
	}

	.guide-menu-mobile {
		border-radius: 1rem;
		padding: 0.25rem 1rem;
	}

	.guide-menu-mobile summary {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 0.5rem 0;
		color: rgb(var(--m3-scheme-on-surface));
		font-weight: 600;
		cursor: pointer;
		list-style: none;
	}

	.guide-menu-mobile summary::-webkit-details-marker {
		display: none;
	}

	.guide-menu-mobile[open] summary svg {
		transform: rotate(180deg);
	}

	.guide-menu-mobile .guide-menu {
		padding: 0.25rem 0 0.75rem;
	}

	.guide-menu {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
		font-size: 0.95rem;
	}

	.guide-menu ol {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		flex-direction: column;
	}

	.guide-menu a {
		display: block;
		border-radius: 0.5rem;
		color: rgb(var(--m3-scheme-on-surface-variant));
		text-decoration: none;
	}

	.guide-menu a:hover {
		color: rgb(var(--m3-scheme-on-surface));
	}

	.guide-menu a:focus-visible {
		outline: 2px solid rgb(var(--m3-scheme-primary));
		outline-offset: 1px;
	}

	.menu-all {
		font-size: 0.85rem;
		font-weight: 600;
		letter-spacing: 0.02em;
		text-transform: uppercase;
	}

	.menu-guides {
		gap: 0.125rem;
	}

	.menu-guide {
		padding: 0.375rem 0.75rem;
		font-weight: 600;
	}

	.menu-guide[aria-current='page'] {
		background: rgb(var(--m3-scheme-secondary-container));
		color: rgb(var(--m3-scheme-on-secondary-container));
	}

	.menu-sections {
		margin: 0.25rem 0 0.5rem 0.75rem;
		border-left: 1px solid rgb(var(--m3-scheme-outline-variant));
	}

	.menu-sections a {
		margin-left: -1px;
		padding: 0.25rem 0.75rem;
		border-left: 2px solid transparent;
		border-radius: 0;
		line-height: 1.35;
	}

	.menu-sections a[aria-current='location'] {
		border-left-color: rgb(var(--m3-scheme-primary));
		color: rgb(var(--m3-scheme-primary));
		font-weight: 600;
	}
</style>
