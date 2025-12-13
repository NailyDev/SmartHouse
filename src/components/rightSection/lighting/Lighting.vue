<template>
	<div
		class="absolute w-[350px] h-[120px] top-[501px] right-[315px] bg-white/10 backdrop-blur-md border border-white/20 rounded-[20px] flex flex-col justify-center"
	>
		<div class="flex items-center">
			<img :src="lightIcon" alt="lightIcon" class="w-[45px] ml-[20px]" />
			<div class="ml-[10px]">
				<div class="text-[#FFFFFF] font-medium">Lighting</div>
				<div class="text-gray-400 text-[13px] mt-1">Chandler, Dimmers</div>
			</div>
		</div>

		<div class="mt-4 px-6">
			<ProgressBar
				:value="value"
				:showValue="false"
				class="custom-progressbar"
			/>
			<div class="flex justify-between text-xs text-gray-400 mt-1">
				<span>0%</span>
				<span class="text-white">{{ value }}%</span>
				<span>100%</span>
			</div>
		</div>
	</div>
</template>

<script setup>
import ProgressBar from 'primevue/progressbar'
import { ref } from 'vue'
import lightIcon from '/src/assets/lightIcon.png'

const value = ref(65)
</script>

<style scoped>
:deep(.p-progressbar) {
	height: 6px;
	background: rgba(255, 255, 255, 0.1);
	border-radius: 10px;
}

:deep(.p-progressbar-value) {
	background: linear-gradient(90deg, #3b82f6, #8b5cf6);
	border-radius: 10px;
}

:deep(.p-progressbar .p-progressbar-label) {
	display: none;
}
</style>
