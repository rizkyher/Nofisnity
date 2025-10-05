<script lang="ts">
	import * as Button from '$lib/components/ui/button';
	import { fly, fade, scale } from 'svelte/transition';
	import { onMount } from 'svelte';
	import { cubicOut, backOut } from 'svelte/easing';

	let mouseX = 0;
	let mouseY = 0;
	let isHoveringLogo = false;
	let scrollY = 0;
	let currentFactIndex = 0;
	let isMobile = false;

	let particles: Array<{
		x: number;
		y: number;
		size: number;
		opacity: number;
		vx: number;
		vy: number;
	}> = [];

	let canvas: HTMLCanvasElement;
	let ctx: CanvasRenderingContext2D | null;
	let animationFrame: number;
	let time = 0;

	const facts = [
		{ icon: '🎓', text: 'Berdiri sejak 2017', color: 'from-blue-400 to-cyan-400' },
		{ icon: '👥', text: 'Sgenofis & Mitersnity', color: 'from-purple-400 to-pink-400' },
		{ icon: '💪', text: 'Satu Dekade Tak Terganti', color: 'from-cyan-400 to-blue-400' },
		{ icon: '🔥', text: 'Semangat Yang Tak Pernah Padam', color: 'from-orange-400 to-red-400' }
	];

	onMount(() => {
		checkMobile();
		initParticles();
		setupCanvas();
		animate();

		const handleMouseMove = (e: MouseEvent) => {
			mouseX = e.clientX;
			mouseY = e.clientY;
		};

		const handleResize = () => {
			checkMobile();
			if (canvas) {
				canvas.width = window.innerWidth;
				canvas.height = window.innerHeight;
			}
			initParticles();
		};

		const handleScroll = () => {
			scrollY = window.scrollY;
		};

		window.addEventListener('mousemove', handleMouseMove);
		window.addEventListener('resize', handleResize);
		window.addEventListener('scroll', handleScroll);

		const factInterval = setInterval(() => {
			currentFactIndex = (currentFactIndex + 1) % facts.length;
		}, 4000);

		return () => {
			window.removeEventListener('mousemove', handleMouseMove);
			window.removeEventListener('resize', handleResize);
			window.removeEventListener('scroll', handleScroll);
			if (animationFrame) cancelAnimationFrame(animationFrame);
			clearInterval(factInterval);
		};
	});

	function checkMobile() {
		isMobile = window.innerWidth < 768;
	}

	function initParticles() {
		particles = [];
		const particleCount = isMobile ? 25 : 50;
		for (let i = 0; i < particleCount; i++) {
			particles.push({
				x: Math.random() * window.innerWidth,
				y: Math.random() * window.innerHeight,
				size: Math.random() * 2 + 1,
				opacity: Math.random() * 0.5 + 0.1,
				vx: (Math.random() - 0.5) * 0.3,
				vy: (Math.random() - 0.5) * 0.3
			});
		}
	}

	function setupCanvas() {
		if (canvas) {
			ctx = canvas.getContext('2d');
			canvas.width = window.innerWidth;
			canvas.height = window.innerHeight;
		}
	}

	function animate() {
		time += 0.01;

		if (!ctx || !canvas) {
			animationFrame = requestAnimationFrame(animate);
			return;
		}

		ctx.clearRect(0, 0, canvas.width, canvas.height);

		particles.forEach((particle, i) => {
			particle.x += particle.vx;
			particle.y += particle.vy;

			if (particle.x > canvas.width) particle.x = 0;
			if (particle.x < 0) particle.x = canvas.width;
			if (particle.y > canvas.height) particle.y = 0;
			if (particle.y < 0) particle.y = canvas.height;

			const breathe = Math.sin(time + i * 0.5) * 0.3 + 0.7;

			ctx.beginPath();
			ctx.arc(particle.x, particle.y, particle.size * breathe, 0, Math.PI * 2);
			ctx.fillStyle = `rgba(255, 255, 255, ${particle.opacity * breathe})`;
			ctx.fill();
		});

		const connectionDistance = isMobile ? 100 : 120;
		particles.forEach((p1, i) => {
			particles.slice(i + 1).forEach((p2) => {
				const distance = Math.hypot(p1.x - p2.x, p1.y - p2.y);
				if (distance < connectionDistance) {
					ctx.beginPath();
					ctx.moveTo(p1.x, p1.y);
					ctx.lineTo(p2.x, p2.y);
					ctx.strokeStyle = `rgba(255, 255, 255, ${0.15 * (1 - distance / connectionDistance)})`;
					ctx.lineWidth = 0.5;
					ctx.stroke();
				}
			});
		});

		animationFrame = requestAnimationFrame(animate);
	}
</script>

<svelte:head>
	<title>Nofisnity - Beranda</title>
	<meta name="description" content="Website resmi Nofisnity." />
</svelte:head>

<section
	class="relative flex min-h-screen w-full flex-col items-center justify-center overflow-hidden px-4 py-16 text-center text-white sm:px-6 md:px-12 md:py-20 lg:px-16"
>
	<!-- Animated Canvas Background -->
	<canvas bind:this={canvas} class="pointer-events-none absolute inset-0 opacity-40"></canvas>

	<!-- Background Effects -->
	<div class="absolute inset-0 overflow-hidden">
		<div
			class="absolute left-5 top-10 h-48 w-48 rounded-full bg-gradient-to-r from-blue-500/15 to-purple-500/15 blur-3xl sm:left-10 sm:top-20 sm:h-72 sm:w-72"
			style="animation: float 8s ease-in-out infinite;"
		></div>
		<div
			class="absolute right-10 top-20 h-40 w-40 rounded-full bg-gradient-to-r from-purple-500/10 to-pink-500/10 blur-3xl sm:right-20 sm:top-40 sm:h-60 sm:w-60"
			style="animation: float 10s ease-in-out infinite 2s;"
		></div>
		<div
			class="absolute bottom-20 left-1/4 h-48 w-48 rounded-full bg-gradient-to-r from-cyan-500/10 to-blue-500/10 blur-3xl sm:h-64 sm:w-64"
			style="animation: float 12s ease-in-out infinite 4s;"
		></div>

		<div
			class="absolute inset-0 opacity-10 transition-all duration-500"
			style={`background: radial-gradient(${isMobile ? '400px' : '600px'} circle at ${mouseX}px ${mouseY}px, rgba(59,130,246,0.2) 0%, rgba(147,51,234,0.15) 25%, transparent 50%)`}
		></div>

		<div
			class="absolute inset-0 opacity-[0.02]"
			style="background-image: linear-gradient(rgba(255,255,255,0.1) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,0.1) 1px, transparent 1px); background-size: 100px 100px;"
		></div>
	</div>

	<!-- Main Content -->
	<div
		class="relative z-10 mx-auto w-full max-w-[1400px]"
		style="transform: translateY({scrollY * 0.03}px)"
	>
		<!-- Mobile Floating Facts Badge -->
		<!-- <div
			in:scale={{ duration: 800, delay: 300, easing: backOut }}
			class="mb-6 flex justify-center md:hidden"
		>
			<div
				class="group/fact relative overflow-hidden rounded-2xl border border-white/10 bg-gradient-to-br from-white/5 to-white/10 p-3 backdrop-blur-2xl transition-all duration-500"
			>
				{#key currentFactIndex}
					<div
						in:fly={{ y: 15, duration: 500 }}
						out:fly={{ y: -15, duration: 300 }}
						class="relative flex items-center gap-2"
					>
						<div
							class="flex h-10 w-10 items-center justify-center rounded-xl bg-gradient-to-br {facts[
								currentFactIndex
							].color} shadow-lg shadow-white/10"
						>
							<span class="text-xl">{facts[currentFactIndex].icon}</span>
						</div>

						<div class="flex flex-col items-start">
							<p
								class="bg-gradient-to-r {facts[currentFactIndex]
									.color} bg-clip-text text-xs font-bold text-transparent"
							>
								{facts[currentFactIndex].text}
							</p>
							<div
								class="mt-0.5 h-[2px] w-12 bg-gradient-to-r {facts[currentFactIndex]
									.color} rounded-full opacity-70"
							></div>
						</div>
					</div>
				{/key}
			</div>
		</div> -->

		<!-- Desktop Floating Facts Badge -->
		<div
			in:scale={{ duration: 800, delay: 300, easing: backOut }}
			class="absolute right-4 top-4 hidden md:block"
		>
			<div
				class="group/fact relative overflow-hidden rounded-3xl border border-white/10 bg-gradient-to-br from-white/5 to-white/10 p-5 backdrop-blur-2xl transition-all duration-500 hover:scale-105 hover:border-white/20 hover:shadow-[0_0_25px_rgba(255,255,255,0.15)]"
			>
				{#key currentFactIndex}
					<div
						in:fly={{ y: 20, duration: 500 }}
						out:fly={{ y: -20, duration: 300 }}
						class="relative flex items-center gap-3"
					>
						<div
							class="flex h-12 w-12 items-center justify-center rounded-2xl bg-gradient-to-br {facts[
								currentFactIndex
							]
								.color} shadow-lg shadow-white/10 transition-all duration-500 group-hover/fact:scale-110"
						>
							<span class="text-2xl">{facts[currentFactIndex].icon}</span>
						</div>

						<div class="flex flex-col">
							<p
								class="bg-gradient-to-r {facts[currentFactIndex]
									.color} bg-clip-text text-sm font-bold text-transparent"
							>
								{facts[currentFactIndex].text}
							</p>
							<div
								class="mt-1 h-[2px] w-16 bg-gradient-to-r {facts[currentFactIndex]
									.color} rounded-full opacity-70"
							></div>
						</div>
					</div>
				{/key}

				<div
					class="absolute -inset-4 rounded-3xl bg-gradient-to-r {facts[currentFactIndex]
						.color} opacity-0 blur-3xl transition-all duration-700 group-hover/fact:opacity-25"
				></div>

				<div
					class="absolute inset-0 rounded-3xl border border-transparent bg-gradient-to-r from-white/5 via-white/20 to-white/5 bg-[length:200%_200%] opacity-0 transition-all duration-[2000ms] group-hover/fact:animate-[shimmer_2s_infinite] group-hover/fact:opacity-50"
				></div>
			</div>
		</div>

		<!-- Logo Section -->
		<button
			in:scale={{ duration: 1200, delay: 200, easing: backOut, start: 0.3 }}
			class="group mb-8 focus:outline-none md:mb-12"
			on:mouseenter={() => (isHoveringLogo = true)}
			on:mouseleave={() => (isHoveringLogo = false)}
		>
			<div class="relative">
				<div
					class="absolute inset-0 rounded-full bg-gradient-to-r from-blue-400/30 via-purple-400/30 to-cyan-400/30 opacity-0 blur-3xl transition-all duration-700 group-hover:scale-150 group-hover:opacity-100"
				></div>

				<div class="relative overflow-hidden rounded-full p-2 backdrop-blur-sm sm:p-3">
					<img
						src="/images/logo-nofisnity.png"
						alt="Logo Nofisnity"
						class="relative mx-auto h-24 w-24 object-contain transition-all duration-1000 group-hover:rotate-6 group-hover:scale-110 sm:h-32 sm:w-32 md:h-40 md:w-40 lg:h-44 lg:w-44 {isHoveringLogo
							? 'brightness-110 drop-shadow-2xl'
							: 'brightness-90'}"
					/>

					<div
						class="absolute inset-0 rounded-full border-2 border-white/5"
						style="animation: rotate 20s linear infinite;"
					></div>
					<div
						class="absolute inset-2 rounded-full border border-white/10 sm:inset-3"
						style="animation: rotate 15s linear infinite reverse;"
					></div>
				</div>
			</div>
		</button>

		<!-- Hero Text -->
		<div in:fly={{ y: 40, duration: 1200, delay: 400, easing: cubicOut }} class="mx-auto max-w-5xl">
			<h1
				class="relative mb-4 text-3xl font-black leading-tight tracking-tight sm:mb-6 sm:text-4xl md:text-6xl lg:text-7xl xl:text-8xl"
			>
				<span class="group block">
					<span
						class="inline-block bg-gradient-to-r from-white via-blue-100 to-white bg-clip-text text-transparent transition-all duration-700 ease-out group-hover:from-cyan-300 group-hover:via-blue-400 group-hover:to-cyan-300 group-hover:drop-shadow-[0_0_20px_rgba(6,182,212,0.8)]"
						style="animation: shimmer 3s ease-in-out infinite;"
					>
						Satu Dekade,
					</span>
				</span>
				<span class="group block">
					<span
						class="inline-block bg-gradient-to-r from-gray-200 via-white to-gray-200 bg-clip-text text-transparent transition-all duration-700 ease-out group-hover:from-purple-300 group-hover:via-cyan-300 group-hover:to-purple-300 group-hover:drop-shadow-[0_0_20px_rgba(168,85,247,0.8)]"
						style="animation: shimmer 3s ease-in-out infinite 1.5s;"
					>
						Tak Terganti.
					</span>
				</span>
			</h1>

			<div in:fade={{ duration: 1000, delay: 800 }} class="mx-auto max-w-3xl">
				<p class="text-base leading-relaxed text-gray-300 sm:text-lg md:text-2xl lg:text-3xl">
					Selamat datang di rumah digital
					<span class="group relative mx-1 inline-block font-bold">
						<span
							class="relative z-10 bg-gradient-to-r from-blue-400 to-cyan-400 bg-clip-text text-transparent transition-all duration-500 ease-out group-hover:from-cyan-300 group-hover:to-blue-400 group-hover:drop-shadow-[0_0_15px_rgba(6,182,212,0.7)]"
						>
							Nofisnity
						</span>
						<span
							class="absolute bottom-0 left-0 right-0 h-1 bg-gradient-to-r from-transparent via-cyan-400 to-transparent opacity-0 transition-all duration-500 group-hover:opacity-100 group-hover:blur-sm"
						></span>
					</span>
					tempat di mana setiap cerita, tawa, dan kenangan kita abadi.
				</p>
			</div>
		</div>

		<!-- Story Section -->
		<div
			in:fly={{ y: 30, duration: 1000, delay: 1000, easing: cubicOut }}
			class="mx-auto mt-12 max-w-5xl sm:mt-16 md:mt-24"
		>
			<div class="group relative">
				<div
					class="absolute inset-0 rounded-2xl bg-gradient-to-br from-blue-500/10 via-purple-500/10 to-cyan-500/10 opacity-0 transition-all duration-700 group-hover:opacity-100 md:rounded-3xl"
				></div>
				<div
					class="absolute inset-0 rounded-2xl bg-gradient-to-br from-blue-500/20 via-purple-500/20 to-cyan-500/20 opacity-0 blur-2xl transition-all duration-700 group-hover:opacity-40 md:rounded-3xl"
				></div>

				<div
					class="relative rounded-2xl border border-white/10 bg-white/5 p-6 backdrop-blur-xl sm:p-8 md:rounded-3xl md:p-12 lg:p-16"
				>
					<div class="mb-6 flex justify-center sm:mb-8 md:mb-12">
						<div
							class="inline-flex items-center gap-2 rounded-full border border-white/20 bg-white/10 px-4 py-2 backdrop-blur-sm transition-all duration-500 hover:border-white/40 hover:bg-white/15 hover:shadow-2xl sm:gap-3 sm:px-6 sm:py-3 md:px-8 md:py-3.5"
						>
							<div
								class="h-2 w-2 animate-pulse rounded-full bg-gradient-to-r from-blue-400 to-cyan-400 shadow-lg shadow-cyan-500/50 sm:h-3 sm:w-3"
							></div>
							<span class="text-lg font-black text-white sm:text-xl md:text-3xl">Est. 2017</span>
						</div>
					</div>

					<div class="space-y-6 text-center sm:space-y-8 md:space-y-10">
						<h2 class="text-2xl font-black text-white sm:text-3xl md:text-5xl lg:text-6xl">
							Kisah di Balik <span
								class="bg-gradient-to-r from-blue-400 via-purple-400 to-cyan-400 bg-clip-text text-transparent"
								>Nofisnity</span
							>
						</h2>
						<div
							class="mx-auto h-1 w-20 rounded-full bg-gradient-to-r from-blue-400 to-cyan-400 shadow-lg shadow-cyan-500/50 sm:h-1.5 sm:w-28 md:w-36"
						></div>

						<p class="mx-auto max-w-3xl text-sm text-gray-200 sm:text-base md:text-2xl">
							Pada tahun <span class="font-bold text-white">2017</span>, dua keluarga besar
							<span class="font-bold text-blue-400 transition hover:text-blue-300">Sgenofis</span>
							dan
							<span class="font-bold text-purple-400 transition hover:text-purple-300"
								>Mitersnity</span
							>
							bersatu membentuk identitas baru bernama
							<span class="font-bold text-cyan-400">Nofisnity</span>.
						</p>

						<div
							class="flex flex-wrap items-center justify-center gap-3 py-6 sm:gap-4 sm:py-8 md:gap-5 md:py-12"
						>
							<div
								class="flex h-14 w-14 items-center justify-center rounded-xl bg-blue-500/20 backdrop-blur-sm transition hover:scale-110 sm:h-16 sm:w-16 md:h-20 md:w-20 md:rounded-2xl"
							>
								<span class="text-2xl font-black text-blue-400 sm:text-3xl md:text-4xl">S</span>
							</div>
							<svg
								class="h-6 w-6 animate-pulse text-white sm:h-7 sm:w-7 md:h-8 md:w-8"
								fill="currentColor"
								viewBox="0 0 20 20"
								><path
									d="M3.172 5.172a4 4 0 015.656 0L10 6.343l1.172-1.171a4 4 0 115.656 5.656L10 17.657l-6.828-6.829a4 4 0 010-5.656z"
								/></svg
							>
							<div
								class="flex h-14 w-14 items-center justify-center rounded-xl bg-purple-500/20 backdrop-blur-sm transition hover:scale-110 sm:h-16 sm:w-16 md:h-20 md:w-20 md:rounded-2xl"
							>
								<span class="text-2xl font-black text-purple-400 sm:text-3xl md:text-4xl">M</span>
							</div>
							<svg
								class="h-6 w-6 animate-spin text-cyan-400 sm:h-7 sm:w-7 md:h-8 md:w-8"
								fill="none"
								stroke="currentColor"
								viewBox="0 0 24 24"
								><path
									stroke-linecap="round"
									stroke-linejoin="round"
									stroke-width="2"
									d="M13 10V3L4 14h7v7l9-11h-7z"
								/></svg
							>
							<div
								class="flex h-16 w-16 items-center justify-center rounded-xl bg-cyan-500/30 shadow-cyan-500/30 backdrop-blur-sm transition hover:scale-110 sm:h-20 sm:w-20 md:h-24 md:w-24 md:rounded-2xl"
							>
								<span class="text-3xl font-black text-cyan-400 sm:text-4xl md:text-5xl">N</span>
							</div>
						</div>

						<p class="mx-auto max-w-2xl text-xs text-gray-300 sm:text-sm md:text-xl">
							<span class="font-bold text-cyan-400">Nofisnity</span> adalah simbol persatuan, kekuatan,
							dan ikatan yang tak akan pudar.
						</p>

						<div class="mt-8 grid grid-cols-2 gap-3 sm:gap-4 md:mt-12 md:grid-cols-4 md:gap-8">
							{#each [{ n: '8+', c: 'text-blue-400', t: 'Tahun Bersama' }, { n: '∞', c: 'text-purple-400', t: 'Kenangan' }, { n: '1', c: 'text-cyan-400', t: 'Keluarga' }, { n: '100%', c: 'text-orange-400', t: 'Solid' }] as item}
								<div
									class="rounded-xl border border-white/10 bg-white/5 p-4 backdrop-blur-sm transition hover:scale-105 sm:p-6 md:rounded-2xl md:p-8"
								>
									<div class="text-3xl font-black {item.c} sm:text-4xl md:text-5xl">{item.n}</div>
									<div class="mt-1 text-xs text-gray-300 sm:mt-2 sm:text-sm">{item.t}</div>
								</div>
							{/each}
						</div>
					</div>
				</div>
			</div>
		</div>

		<!-- Inspirational Quote -->
		<div
			in:fly={{ y: 30, duration: 1000, delay: 1200, easing: cubicOut }}
			class="mx-auto mt-12 max-w-4xl sm:mt-16 md:mt-24"
		>
			<div class="group relative">
				<div
					class="absolute inset-0 rounded-2xl bg-gradient-to-r from-blue-500/5 via-purple-500/5 to-cyan-500/5 opacity-0 transition-all duration-700 group-hover:opacity-100 md:rounded-3xl"
				></div>

				<blockquote
					class="relative border-l-2 border-cyan-400 py-6 pl-6 pr-4 shadow-lg shadow-cyan-500/10 sm:border-l-4 sm:py-8 sm:pl-8 md:py-10 md:pl-12"
				>
					<p
						class="text-lg font-light italic leading-relaxed text-gray-100 sm:text-xl md:text-4xl lg:text-5xl"
					>
						"Tak mengeluh ketika jatuh, tetap tangguh ketika rapuh"
					</p>
					<div class="mt-6 flex items-center justify-center sm:mt-8 md:mt-10">
						<div
							class="h-px w-12 bg-gradient-to-r from-transparent via-blue-400 to-transparent sm:w-16 md:w-20"
						></div>
						<div
							class="mx-4 h-3 w-3 rounded-full bg-gradient-to-r from-blue-400 to-cyan-400 shadow-lg shadow-cyan-500/50 sm:mx-6 sm:h-4 sm:w-4 md:mx-8"
						></div>
						<div
							class="h-px w-12 bg-gradient-to-l from-transparent via-cyan-400 to-transparent sm:w-16 md:w-20"
						></div>
					</div>
				</blockquote>
			</div>
		</div>

		<!-- Call to Action Buttons -->
		<div
			in:fly={{ y: 40, duration: 1000, delay: 1400, easing: cubicOut }}
			class="mt-12 flex flex-col items-center justify-center gap-4 sm:mt-16 sm:flex-row sm:gap-5 md:mt-24 md:gap-6"
		>
			<Button.Root
				href="/galeri"
				size="lg"
				class="group relative w-full overflow-hidden rounded-xl bg-gradient-to-r from-white to-gray-100 px-6 py-4 text-base font-black text-black shadow-2xl transition-all duration-500 hover:scale-105 hover:shadow-white/40 active:scale-95 sm:w-auto sm:rounded-2xl sm:px-8 sm:py-5 sm:text-lg md:px-12 md:py-6 md:text-2xl"
			>
				<span class="relative z-10 flex items-center justify-center gap-2 sm:gap-3">
					Jelajahi Galeri
					<svg
						class="h-5 w-5 transition-all duration-300 group-hover:translate-x-2 sm:h-6 sm:w-6 md:h-7 md:w-7"
						fill="none"
						viewBox="0 0 24 24"
						stroke="currentColor"
						stroke-width="2.5"
					>
						<path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6" />
					</svg>
				</span>
				<div
					class="absolute inset-0 -z-10 bg-gradient-to-r from-blue-500 to-cyan-500 opacity-0 transition-opacity duration-500 group-hover:opacity-20"
				></div>
			</Button.Root>

			<Button.Root
				href="/anggota"
				variant="outline"
				size="lg"
				class="group relative w-full overflow-hidden rounded-xl border-2 border-white/20 bg-white/5 px-6 py-4 text-base font-black text-white backdrop-blur-xl transition-all duration-500 hover:scale-105 hover:border-white/40 hover:bg-white/10 hover:shadow-2xl active:scale-95 sm:w-auto sm:rounded-2xl sm:px-8 sm:py-5 sm:text-lg md:px-12 md:py-6 md:text-2xl"
			>
				<span class="relative z-10 flex items-center justify-center gap-2 sm:gap-3">
					Lihat Anggota
					<svg
						class="h-5 w-5 transition-all duration-300 group-hover:translate-x-2 sm:h-6 sm:w-6 md:h-7 md:w-7"
						fill="none"
						viewBox="0 0 24 24"
						stroke="currentColor"
						stroke-width="2.5"
					>
						<path
							stroke-linecap="round"
							stroke-linejoin="round"
							d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197m13.5-9a2.5 2.5 0 11-5 0 2.5 2.5 0 015 0z"
						/>
					</svg>
				</span>
				<div
					class="absolute inset-0 -z-10 bg-gradient-to-r from-purple-500 to-blue-500 opacity-0 transition-opacity duration-500 group-hover:opacity-20"
				></div>
			</Button.Root>
		</div>
	</div>
</section>

<style>
	@keyframes float {
		0%,
		100% {
			transform: translateY(0px) rotate(0deg);
		}
		50% {
			transform: translateY(-20px) rotate(180deg);
		}
	}

	@keyframes rotate {
		from {
			transform: rotate(0deg);
		}
		to {
			transform: rotate(360deg);
		}
	}

	@keyframes shimmer {
		0% {
			background-position: 200% 0;
		}
		100% {
			background-position: -200% 0;
		}
	}

	@keyframes scrollDot {
		0% {
			transform: translateX(-50%) translateY(0);
			opacity: 0;
		}
		50% {
			opacity: 1;
		}
		100% {
			transform: translateX(-50%) translateY(56px);
			opacity: 0;
		}
	}

	@keyframes bounce {
		0%,
		100% {
			transform: translateY(0);
		}
		50% {
			transform: translateY(-10px);
		}
	}

	@keyframes pulse {
		0%,
		100% {
			opacity: 1;
			transform: scale(1);
		}
		50% {
			opacity: 0.5;
			transform: scale(1.15);
		}
	}
</style>
