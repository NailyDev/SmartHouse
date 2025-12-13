<template>
	<div class="absolute mt-[-750px] ml-[500px]">
		<img ref="houseImg" :src="HouseIcon" alt="house" />
	</div>
</template>

<script setup>
import HouseIcon from '@/assets/HouseIcon.png'
import { onMounted, onUnmounted, ref } from 'vue'

const houseImg = ref(null)

const handleMouseMove = event => {
	if (!houseImg.value) return

	const rect = houseImg.value.getBoundingClientRect()
	const centerX = rect.left + rect.width / 2
	const centerY = rect.top + rect.height / 2

	const mouseX = event.clientX
	const mouseY = event.clientY

	const deltaX = mouseX - centerX
	const deltaY = mouseY - centerY

	const maxRotation = 1
	const sensitivity = 0.05

	const rotationY =
		(deltaX / window.innerWidth) * maxRotation * sensitivity * 100
	const rotationX =
		-(deltaY / window.innerHeight) * maxRotation * sensitivity * 100

	houseImg.value.style.transform = `perspective(1000px) rotateY(${rotationY}deg) rotateX(${rotationX}deg)`
	houseImg.value.style.transition = 'transform 0.1s ease-out'
}

onMounted(() => {
	window.addEventListener('mousemove', handleMouseMove)
})

onUnmounted(() => {
	window.removeEventListener('mousemove', handleMouseMove)
})
</script>
