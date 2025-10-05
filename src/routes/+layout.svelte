<script lang="ts">
	// Impor CSS global
	import '../app.css';

	// Impor komponen global
	import Navbar from '$lib/components/Navbar.svelte';
	import Footer from '$lib/components/Footer.svelte';
	import { fade } from 'svelte/transition';
	import { onMount } from 'svelte';

	let mounted = false;

	onMount(() => {
		mounted = true;
	});
</script>

<svelte:head>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
</svelte:head>

<div class="relative flex min-h-screen flex-col bg-black text-white antialiased">
	<!-- Background gradient overlay -->
	<div
		class="pointer-events-none fixed inset-0 bg-gradient-to-br from-slate-950 via-gray-950 to-black opacity-50"
	></div>

	<!-- Animated background elements -->
	<div class="pointer-events-none fixed inset-0 overflow-hidden opacity-20">
		<div
			class="animate-blob absolute left-0 top-0 h-[500px] w-[500px] rounded-full bg-blue-500/20 blur-[120px]"
		></div>
		<div
			class="animate-blob animation-delay-2000 absolute right-0 top-1/3 h-[400px] w-[400px] rounded-full bg-purple-500/20 blur-[120px]"
		></div>
		<div
			class="animate-blob animation-delay-4000 absolute bottom-0 left-1/3 h-[450px] w-[450px] rounded-full bg-cyan-500/20 blur-[120px]"
		></div>
	</div>

	<!-- Main content wrapper -->
	<div class="relative z-10 flex min-h-screen flex-col">
		<Navbar />

		{#if mounted}
			<main class="w-full flex-1 pb-20 pt-20" in:fade={{ duration: 300 }}>
				<slot />
			</main>
		{:else}
			<main class="w-full flex-1 pb-20 pt-20">
				<slot />
			</main>
		{/if}

		<Footer />
	</div>
</div>

<style>
	:global(body) {
		overflow-x: hidden;
	}

	@keyframes blob {
		0%,
		100% {
			transform: translate(0, 0) scale(1);
		}
		33% {
			transform: translate(30px, -50px) scale(1.1);
		}
		66% {
			transform: translate(-20px, 20px) scale(0.9);
		}
	}

	:global(.animate-blob) {
		animation: blob 20s infinite;
	}

	:global(.animation-delay-2000) {
		animation-delay: 2s;
	}

	:global(.animation-delay-4000) {
		animation-delay: 4s;
	}

	/* Smooth scrolling */
	:global(html) {
		scroll-behavior: smooth;
	}

	/* Custom scrollbar */
	:global(::-webkit-scrollbar) {
		width: 10px;
	}

	:global(::-webkit-scrollbar-track) {
		background: #0a0a0a;
	}

	:global(::-webkit-scrollbar-thumb) {
		background: linear-gradient(to bottom, #3b82f6, #06b6d4);
		border-radius: 5px;
	}

	:global(::-webkit-scrollbar-thumb:hover) {
		background: linear-gradient(to bottom, #2563eb, #0891b2);
	}

	/* Selection styling */
	:global(::selection) {
		background: rgba(59, 130, 246, 0.3);
		color: white;
	}
</style>
