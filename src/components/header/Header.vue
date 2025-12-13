<template>
	<div
		class="min-h-screen flex items-center justify-center bg-gradient-to-r from-[#140f04] to-[#3b3b3b]"
	>
		<div
			class="w-[1300px] h-[800px] bg-gradient-to-r from-[#3f3a1b] to-[#000000] rounded-[30px]"
		>
			<Avatar
				image="https://primefaces.org/cdn/primevue/images/organization/walter.jpg"
				size="xlarge"
				shape="circle"
				:style="{ width: '50px', height: '50px' }"
				class="ml-[30px] mt-[20px]"
			/>
			<div class="text-[#FFFFFF] font-semibold ml-[90px] mt-[-55px]">
				Smart House
			</div>
			<div class="text-[#ffffff] text-[15px] opacity-[50%] ml-[89px]">
				12 Dec 2025
			</div>
			<div class="ml-[30px] mt-[20px]">
				<i
					class="pi pi-align-justify"
					style="
						font-size: 1rem;
						color: #ffffff;
						background-color: transparent;
						border: 1px;
						position: absolute;
						margin-left: 170px;
						margin-top: -48px;
						cursor: pointer;
					"
				></i>
			</div>
			<div
				class="w-[230px] h-[60px] bg-white/10 backdrop-blur-md border border-white/20 rounded-lg shadow-lg ml-[600px] flex items-center p-4 relative mt-[-65px]"
			>
				<div class="flex items-center gap-2">
					<i class="pi pi-cloud" style="font-size: 1.5rem; color: #ffffff"></i>
					<span class="text-white text-[17px]">
						11<span class="text-white/55">°C</span>
					</span>
				</div>

				<div class="flex items-center gap-2 ml-[70px]">
					<i class="pi pi-sun" style="font-size: 1.5rem; color: #ffffff"></i>
					<span class="text-white text-[17px]">
						11<span class="text-white/55">°C</span>
					</span>
				</div>
			</div>

			<div class="ml-[850px] mt-[-40px] flex items-center gap-2">
				<i class="pi pi-moon" style="font-size: 1.1rem; color: #ffffff"></i>
				<span class="text-white font-semibold text-[18px]">20:31</span>
			</div>
		</div>
	</div>
</template>
<script setup>
import 'element-plus/dist/index.css'
import 'primeicons/primeicons.css'
import Avatar from 'primevue/avatar'
</script>
