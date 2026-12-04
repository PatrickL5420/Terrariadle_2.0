<script lang="ts">
	import { imageUrl } from '$lib/images';

	/**
	 * A game's icon (static/ui/games/, from the game's emotes and menu icons). The icons range
	 * from 14 to 30 px; each fills the same `size` px square (its longer side across it, centred),
	 * so they all look the same size, point sampled so they stay sharp.
	 */
	let { src, size = 40, alt = '' }: { src: string; size?: number; alt?: string } = $props();
</script>

<img class="game-icon" src={imageUrl(src)} {alt} width={size} height={size} />

<style>
	.game-icon {
		flex-shrink: 0;
		object-fit: contain;
		image-rendering: pixelated;
	}
</style>
