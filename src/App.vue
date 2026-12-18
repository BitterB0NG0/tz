<script setup lang="ts">
	import TzCard from './components/Tz/Card.vue';

	import { Card } from './components/Tz/Card.vue';
	import { TzDate, TzTimezones } from '@/utils/datetime';

	import { ref, computed, onMounted, onBeforeUnmount } from 'vue';


	const date = ref<Date>(new Date());
	const cards = ref<Array<Card>>([]);
	const offset = ref<string>('0');

	const now_utc = computed((): TzDate => {
		return new TzDate(date.value, 0);
	})
	const now_lcl = computed((): TzDate => {
		return new TzDate(now_utc.value.date, Math.floor(-now_utc.value.date.getTimezoneOffset() / 60) % 24)
	})

	function handle_add() {
		cards.value.push(new Card('', undefined));
	}
	function handle_subtract(index: number) {
		cards.value.splice(index, 1);
	}
	function handle_up(index: number) {
  		if (index <= 0) return;
  		[cards.value[index], cards.value[index - 1]] = [cards.value[index - 1]!, cards.value[index]!];
	}
	function handle_down(index: number) {
  		if (index >= cards.value.length - 1) return;
  		[cards.value[index], cards.value[index + 1]] = [cards.value[index + 1]!, cards.value[index]!];
	}
	function handle_reset() {
		offset.value = '0';
	}
	function now(card: Card) {
		if (card.timezone === undefined) return undefined;
		return new TzDate(now_utc.value.date, card.timezone.offset + Number(offset.value));
	}

	let timerInterval: number;

	onMounted(() => {		  
	  	setTimeout(() => {
			timerInterval = setInterval(() => {
				date.value = new Date();
			}, 1000);
	  	}, 1000 - date.value.getMilliseconds());

	  	cards.value.push(new Card('New York', TzTimezones.EST));
		cards.value.push(new Card('Los Angeles', TzTimezones.PST));
		cards.value.push(new Card('Chicago', TzTimezones.CST_CENTRAL));
		cards.value.push(new Card('London', TzTimezones.GMT));
		cards.value.push(new Card('Tokyo', TzTimezones.JST));
	});
	
	onBeforeUnmount(() => {
  		clearInterval(timerInterval);
	});
</script>

<template>
	<div class="flex flex-row gap-[10px] p-[10px]">
		<aside class="flex flex-col gap-[10px]">
			<section>
				<h1>{{ now_lcl.toTimeString() }}</h1>
				<h2>{{ now_lcl.toDateString() }}</h2>
				<h2>{{ now_lcl.toDayString() }}</h2>
			</section>
			<section>
				<label class="text-center">LOOKAHEAD/LOOKBEHIND</label>
				<div class="flex flex-row gap-[5px]">
					<input type="range" v-model="offset" step="0.25" min="-23" max="23"/>
					<button @click="handle_reset">↺</button>
				</div>
			</section>
		</aside>
		<main class="flex flex-col gap-[10px]">
			<template v-for="(card, index) in cards">
				<div class="flex flex-row gap-[10px]">
					<TzCard v-model:name="card.name" v-model:timezone="card.timezone" :now="now(card)" :color="offset === '0' ? 'black' : 'blue'"/>
					<div class="flex flex-col gap-[10px] my-[35px]" v-if="index === 0 && index === cards.length - 1">
						<button @click="handle_subtract(index)">–</button>
					</div>
					<div class="flex flex-col gap-[10px] mt-[35px]" v-else-if="index === 0">
						<button @click="handle_subtract(index)">–</button>
						<button @click="handle_down(index)">↓</button>
					</div>
					<div class="flex flex-col gap-[10px] mb-[35px]" v-else-if="index === cards.length - 1">
						<button @click="handle_up(index)">↑</button>
						<button @click="handle_subtract(index)">–</button>
					</div>
					<div class="flex flex-col gap-[10px]" v-else>
						<button @click="handle_up(index)">↑</button>
						<button @click="handle_subtract(index)">–</button>
						<button @click="handle_down(index)">↓</button>
					</div>
				</div>
			</template>
			<button @click="handle_add()">+</button>
			<!-- {{ JSON.stringify(cards) }} -->
		</main>
	</div>
</template>

<style>
	* {
		font-size: 15px;
		line-height: 15px;
		font-family: monospace;
	}
</style>

<style scoped>
	h1 {
		font-size: 50px;
		line-height: 50px;
		text-align: center;
	}

	h2 {
		font-size: 30px;
		line-height: 30px;
		text-align: center;
	}

	input[type="range"] {
		width: 205px;
		height: 30px;
	}

	label {
		display: block;
	}

	section {
		width: fit-content;
		height: fit-content;

		border: 1px solid black;
		border-radius: 5px;
		padding: 10px;

		display: flex;
		flex-direction: column;
		gap: 5px;
	}

	button {
		width: 30px;
		height: 30px;

		border: 1px solid black;
		border-radius: 30px;
	}
</style>
