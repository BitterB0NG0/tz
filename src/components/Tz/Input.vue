<script setup lang="ts">
	const value = defineModel<string>('value', { required: true });
</script>

<template>
	<input type="text" v-model="value"/>
</template>

<style scoped>
	input[type="text"] {
		width: fit-content;
		height: 30px;

		border: 0.5px solid black;
		border-radius: 5px;
		padding: 2.5px;
	}	
</style>
