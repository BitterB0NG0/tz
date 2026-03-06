<script lang="ts">
	import type { TzDate, TzTimezone } from '@/utils/datetime';

	export class Card {
		constructor(public readonly name: string, public readonly timezone: TzTimezone | undefined) {}
	}
</script>

<script setup lang="ts">
	import TzTape from './Tape.vue';
	import TzInput from './Input.vue';
	import TzSelect from './Select.vue';

	import type { ModelRef } from 'vue';


	defineProps<{
		now: TzDate | undefined,
		color: string,
	}>();

	const name: ModelRef<string> = defineModel<string>('name', { required: true });
	const timezone: ModelRef<TzTimezone | undefined> = defineModel<TzTimezone | undefined>('timezone', { required: true });
</script>

<template>
	<table>
		<tbody>
			<tr>
				<td class="flex flex-row gap-[5px] rounded-tl-[5px]">
					<TzInput v-model:value="name"/>
					<TzSelect v-model:value="timezone"/>
				</td>
				<td rowspan="2" class="text-center rounded-r-[5px]">
					<div :style="{'color': color ?? 'none'}">
						<p>{{ now !== undefined ?  now.toTimeString() : '??:??:??' }}</p>
						<p>{{ now !== undefined ? now.toDateString() : '??/??/????'}}</p>
						<p>{{ now !== undefined ? now.toDayString() : '???'}}</p>
					</div>
				</td>
			</tr>
			<tr>
				<td class="rounded-bl-[5px]">
					<TzTape :now="now" :color="color"/>
				</td>
			</tr>
		</tbody>
	</table>
</template>

<style scoped>
	table {
		height: fit-content;

		border-collapse: separate;
		border-spacing: 1px;
	}
	
	table > tbody > tr > th {
		box-shadow: 0 0 0 1px black;
		padding: 5px;

		text-align: center;
	}
	
	table > tbody > tr > td {
		box-shadow: 0 0 0 1px black;
		padding: 5px;
	}
</style>
