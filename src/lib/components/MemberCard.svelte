<script lang="ts">
	import * as Card from '$lib/components/ui/card';
	import * as Avatar from '$lib/components/ui/avatar';

	export let name: string;
	export let major: string;
	export let imageUrl: string;
</script>

<Card.Root class="hover:shadow-primary/10 transition-all hover:-translate-y-1 hover:shadow-lg">
	<Card.Header class="items-center text-center">
		<Avatar.Root class="mb-4 h-24 w-24">
			<Avatar.Image src={imageUrl} alt={name} />
			<Avatar.Fallback>{name.substring(0, 2)}</Avatar.Fallback>
		</Avatar.Root>
		<Card.Title>{name}</Card.Title>
		<Card.Description>{major}</Card.Description>
	</Card.Header>
</Card.Root>
