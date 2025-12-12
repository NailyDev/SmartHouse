<template>
	<div
		class="absolute w-[350px] h-[400px] top-[91px] right-[315px] bg-white/10 backdrop-blur-md border border-white/20 rounded-[20px] shadow-lg z-[5]"
	>
		<div
			class="bg-emerald-300 w-[50px] h-[50px] flex items-center justify-center rounded-lg absolute ml-[20px] mt-[20px]"
		>
			<img :src="bedIcon" alt="" class="w-[25px] h-[25px]" />
		</div>
		<div class="text-[#ffffff] font-semibold p-3.5 ml-[70px] text-[20px]">
			Living Room
		</div>
		<div
			class="text-[#ffffff] font-semibold ml-[85px] mt-[-13px] text-[13px] opacity-40"
		>
			41 m
		</div>
		<div>
			<button class="ml-[320px] absolute mt-[-42px]">
				<i
					class="pi pi-angle-right"
					style="font-size: 1rem; color: #ffffff"
				></i>
			</button>
		</div>
		<div>
			<img
				:src="bed"
				alt="bed"
				class="absolute rounded-xl w-[340px] h-[230px] ml-[3.5px] mt-[20px] border border-[black] transition-all duration-300 ease-in-out hover:scale-105 hover:shadow-lg"
			/>
		</div>
		<div>
			<img
				:src="camera"
				alt="camera"
				class="absolute w-[55px] mt-[265px] ml-[13px]"
			/>
		</div>
		<div class="text-[#FFFFFF] font-semibold mt-[271px] ml-[70px]">
			Camera CCTV
		</div>
		<div>
			<img
				:src="batteryIcon"
				alt="batteryIcon"
				class="w-[30px] ml-[69px] mt-[-2px]"
			/>
			<span
				class="text-[gray] font-bold text-[13px] ml-[105px] mt-[-25px] absolute"
				>52%</span
			>
		</div>
		<div class="ml-[280px] mt-[-45px]"><el-switch v-model="value1" /></div>
	</div>
</template>

<script setup>
import { ElSwitch } from 'element-plus'
import { ref } from 'vue'
import batteryIcon from '/src/assets/batteryIcon.png'
import bed from '/src/assets/bed.jpg'
import bedIcon from '/src/assets/bedIcon.png'
import camera from '/src/assets/camera.png'

const value1 = ref(true)
</script>
