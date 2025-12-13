<template>
	<div>
		<LivingRoom />
		<Header />
		<Lighting />
		<House />
		<LeftIcon />
	</div>
</template>

<script setup>
import Header from './components/header/Header.vue'
import House from './components/house/House.vue'
import LeftIcon from './components/leftSection/leftIcon.vue'
import Lighting from './components/rightSection/lighting/Lighting.vue'
import LivingRoom from './components/rightSection/LivingRoom/LivingRoom.vue'
</script>
