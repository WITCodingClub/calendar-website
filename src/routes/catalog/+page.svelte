<script lang="ts">
	import { resolve } from '$app/paths';
	import CatalogPage from '$lib/components/catalog/CatalogPage.svelte';
	import { Button } from 'm3-svelte';
	import { selected } from '$lib/store.svelte';
</script>

<svelte:head>
	<title>WIT-Calendar - Course Catalog</title>
</svelte:head>

<CatalogPage
	title="Course Catalog"
	subtitle="Browse Wentworth courses and instructors. No sign-in needed."
>
	<div class="peak gap-3 sm:gap-4 px-4 flex flex-wrap items-center justify-center">
		<Button variant="outlined" onclick={() => ($selected = '/')}
			><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"
				><path
					fill="currentColor"
					d="M6.325 12.85q-.225-.15-.337-.375T5.874 12t.113-.475t.337-.375l8.15-5.175q.125-.075.263-.112T15 5.825q.4 0 .7.288t.3.712v10.35q0 .425-.3.713t-.7.287q-.125 0-.262-.038t-.263-.112z"
				/></svg
			>
			Back home
		</Button>
	</div>
	<ul class="list">
		<li>
			<h2><a href={resolve('/catalog/courses')}>Courses</a></h2>
			<p class="hint">
				Every course in the catalog: its description, prerequisites, and the sections of each term.
			</p>
		</li>
		<li>
			<h2><a href={resolve('/catalog/instructors')}>Instructors</a></h2>
			<p class="hint">Everyone who teaches a section, with ratings from Rate My Professors.</p>
		</li>
	</ul>
</CatalogPage>
