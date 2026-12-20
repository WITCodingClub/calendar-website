<script lang="ts">
	// Puts screenshots side by side, such as two steps of one flow. Give each
	// <Screenshot> its width and height, and the row sizes them to the same
	// height. On a narrow screen they stack. On a wide screen the row is wider
	// than the text column, so two screenshots stay big enough to read.
	import type { Snippet } from 'svelte';

	let { children }: { children: Snippet } = $props();
</script>

<div class="screenshot-row">
	{@render children()}
</div>

<style>
	.screenshot-row {
		display: flex;
		flex-direction: column;
		gap: 1rem;
	}

	@media (min-width: 640px) {
		.screenshot-row {
			flex-direction: row;
			align-items: flex-start;
			/* Up to 64rem wide, centered on the text column, with 1rem of space at
			   each edge of the window. 50% is half the column's width. */
			width: min(64rem, calc(100vw - 2rem));
			margin-inline: calc(50% - min(32rem, 50vw - 1rem));
		}

		/* --ratio is the screenshot's width over its height. Growing each one
           by its ratio gives them all the same height. */
		.screenshot-row > :global(figure) {
			flex: var(--ratio, 1) 1 0;
			min-width: 0;
		}
	}
</style>
