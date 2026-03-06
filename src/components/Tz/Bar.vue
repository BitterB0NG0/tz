<script setup lang="ts">
	const props = defineProps<{
		color: string,
		value: number | undefined,
	}>();
</script>

<template>
	<div v-if="value !== undefined">
		<span>
			<slot/>
		</span>
	</div>
</template>

<style scoped>
	div {
		width: 4.5px;
		height: calc(20pt + 10px);

		border-radius: 5px;

		position: absolute;
		top: 50%;
		transform: translateY(-50%);
		left: v-bind('`${props.value ?? 0}%`');

		background-color: v-bind('color');
		color: v-bind('color');
		border: 1px solid white;
	}

	span {
		position: absolute;
		top: -50%;
		left: 50%;
		transform: translateX(-50%);

		overflow: visible;

		font-size: 10pt;
		font-family: monospace;
	}	
</style>
