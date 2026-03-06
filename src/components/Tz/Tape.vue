<script setup lang="ts">
	import TzBar from './Bar.vue';

	import type { TzDate } from '@/utils/datetime';

	import { computed } from 'vue';


	const props = defineProps<{
		color: string,
		now: TzDate | undefined,
	}>();

	const value = computed(() => {
		if (props.now === undefined) return undefined;
		return (props.now.getHours() * 60 + props.now.getMinutes()) * 5 / 72;
	})
</script>

<template>
	<section id="tape">
		<TzBar :value="value" :color="color">
			{{ color === 'blue' ? 'LOOK' : 'NOW'}}
		</TzBar>
	</section>
</template>

<style scoped>
	#tape {
		width: calc(100% - 30px);
		height: 20pt;

		margin: 20px auto 5px auto;
		border-radius: 5px;

		position: relative;

		background: #87CEEB;
		background: radial-gradient(circle, rgba(135, 206, 235, 1) 0%, rgba(135, 206, 235, 1) 45%, rgba(255, 209, 71, 1) 47%, rgba(222, 125, 51, 1) 49%, rgba(148, 53, 53, 1) 51%, rgba(57, 10, 64, 1) 53%, rgba(16, 20, 48, 1) 55%, rgba(16, 20, 48, 1) 100%);
	}
</style>
