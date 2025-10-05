<script lang="ts">
	import { fly, fade, scale } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';
	import { onMount } from 'svelte';

	// Data events dengan koleksi foto masing-masing
	const events = [
		{
			id: 'reuni-2024',
			title: 'Reuni Akbar 2024',
			description: 'Pertemuan kembali setelah sekian lama',
			date: '15 Agustus 2024',
			thumbnail: '/images/galeri/1.png',
			photoCount: 12,
			color: 'from-blue-400 to-cyan-400'
		},
		{
			id: 'gathering-2023',
			title: 'Gathering Tahunan 2023',
			description: 'Kebersamaan yang tak terlupakan',
			date: '20 Desember 2023',
			thumbnail: '/images/galeri/2.png',
			photoCount: 18,
			color: 'from-purple-400 to-pink-400'
		},
		{
			id: 'anniversary-7th',
			title: 'Anniversary ke-7',
			description: 'Merayakan 7 tahun persaudaraan',
			date: '10 Oktober 2023',
			thumbnail: '/images/galeri/3.png',
			photoCount: 15,
			color: 'from-orange-400 to-red-400'
		},
		{
			id: 'outbound-2023',
			title: 'Outbound Adventure',
			description: 'Petualangan seru bersama keluarga',
			date: '5 Mei 2023',
			thumbnail: '/images/galeri/4.png',
			photoCount: 20,
			color: 'from-green-400 to-emerald-400'
		},
		{
			id: 'charity-event',
			title: 'Charity Event 2022',
			description: 'Berbagi kebahagiaan dengan sesama',
			date: '17 November 2022',
			thumbnail: '/images/galeri/5.png',
			photoCount: 10,
			color: 'from-yellow-400 to-orange-400'
		},
		{
			id: 'anniversary-5th',
			title: 'Anniversary ke-5',
			description: 'Lustrum Nofisnity yang berkesan',
			date: '10 Oktober 2021',
			thumbnail: '/images/galeri/6.png',
			photoCount: 25,
			color: 'from-cyan-400 to-blue-400'
		}
	];

	let mounted = false;

	onMount(() => {
		mounted = true;
	});
</script>

<svelte:head>
	<title>Galeri - Nofisnity</title>
	<meta name="description" content="Galeri foto kenangan Nofisnity." />
</svelte:head>

<section
	class="relative min-h-screen overflow-hidden bg-black px-4 py-12 text-white sm:px-6 sm:py-16 md:px-12 lg:px-16"
>
	<!-- Background Elements -->
	<div class="absolute inset-0 overflow-hidden opacity-20">
		<div
			class="absolute left-10 top-10 h-64 w-64 rounded-full bg-gradient-to-r from-blue-500/20 to-purple-500/20 blur-3xl sm:left-20 sm:top-20 sm:h-96 sm:w-96"
			style="animation: float 10s ease-in-out infinite;"
		></div>
		<div
			class="absolute bottom-20 right-10 h-56 w-56 rounded-full bg-gradient-to-r from-purple-500/20 to-cyan-500/20 blur-3xl sm:bottom-40 sm:right-20 sm:h-80 sm:w-80"
			style="animation: float 12s ease-in-out infinite 2s;"
		></div>
	</div>

	<!-- Header Section -->
	<div class="relative z-10 mx-auto mb-12 max-w-5xl text-center sm:mb-16 md:mb-20">
		{#if mounted}
			<div in:fly={{ y: -30, duration: 800, easing: cubicOut }}>
				<!-- Badge -->
				<div
					class="mb-4 inline-flex items-center gap-2 rounded-full border border-white/10 bg-white/5 px-4 py-1.5 backdrop-blur-xl sm:mb-6 sm:px-5 sm:py-2"
				>
					<svg
						class="h-3.5 w-3.5 text-cyan-400 sm:h-4 sm:w-4"
						fill="currentColor"
						viewBox="0 0 20 20"
					>
						<path d="M4 3a2 2 0 100 4h12a2 2 0 100-4H4z" />
						<path
							fill-rule="evenodd"
							d="M3 8h14v7a2 2 0 01-2 2H5a2 2 0 01-2-2V8zm5 3a1 1 0 011-1h2a1 1 0 110 2H9a1 1 0 01-1-1z"
							clip-rule="evenodd"
						/>
					</svg>
					<span class="text-xs font-semibold text-gray-300 sm:text-sm">Koleksi Foto Kenangan</span>
				</div>

				<!-- Title -->
				<h1
					class="mb-4 text-4xl font-black leading-tight tracking-tight sm:mb-6 sm:text-5xl md:text-7xl lg:text-8xl"
				>
					<span class="block">
						<span
							class="bg-gradient-to-r from-white via-blue-100 to-white bg-clip-text text-transparent"
						>
							Galeri
						</span>
					</span>
					<span class="block">
						<span
							class="bg-gradient-to-r from-blue-400 via-purple-400 to-cyan-400 bg-clip-text text-transparent"
						>
							Nofisnity
						</span>
					</span>
				</h1>

				<!-- Description -->
				<p class="mx-auto max-w-2xl text-base leading-relaxed text-gray-300 sm:text-lg md:text-2xl">
					Kumpulan momen terbaik sejak
					<span class="font-bold text-white">2017</span>. Setiap foto adalah cerita, setiap cerita
					adalah kenangan yang tak terlupakan.
				</p>

				<!-- Divider -->
				<div class="mx-auto mt-6 flex items-center justify-center gap-2 sm:mt-8 sm:gap-3">
					<div
						class="h-px w-12 bg-gradient-to-r from-transparent via-blue-400 to-transparent sm:w-16"
					></div>
					<div
						class="h-1.5 w-1.5 rounded-full bg-gradient-to-r from-blue-400 to-cyan-400 sm:h-2 sm:w-2"
					></div>
					<div
						class="h-px w-12 bg-gradient-to-r from-transparent via-cyan-400 to-transparent sm:w-16"
					></div>
				</div>
			</div>
		{/if}
	</div>

	<!-- Events Grid - TikTok Style -->
	<div class="relative z-10 mx-auto max-w-7xl">
		<div class="grid grid-cols-2 gap-1">
			{#each events as event, i}
				{#if mounted}
					<a
						href="/galeri/{event.id}"
						in:scale={{ duration: 600, delay: i * 100, easing: cubicOut, start: 0.8 }}
						class="group relative aspect-[3/4] overflow-hidden bg-gray-900 focus:outline-none"
					>
						<!-- Background Image -->
						<img
							src={event.thumbnail}
							alt={event.title}
							class="absolute inset-0 h-full w-full object-cover transition-all duration-700 group-hover:scale-110"
						/>

						<!-- Gradient Overlay -->
						<div
							class="absolute inset-0 bg-gradient-to-t from-black via-black/40 to-transparent"
						></div>

						<!-- Overlay on hover -->
						<div
							class="absolute inset-0 bg-black/40 opacity-0 transition-opacity duration-300 group-hover:opacity-100"
						></div>

						<!-- Photo Count Badge -->
						<div
							class="absolute right-2 top-2 flex items-center gap-1 rounded-full border border-white/20 bg-black/50 px-2 py-1 backdrop-blur-xl"
						>
							<svg class="h-3 w-3 text-cyan-400" fill="currentColor" viewBox="0 0 20 20">
								<path
									fill-rule="evenodd"
									d="M4 3a2 2 0 00-2 2v10a2 2 0 002 2h12a2 2 0 002-2V5a2 2 0 00-2-2H4zm12 12H4l4-8 3 6 2-4 3 6z"
									clip-rule="evenodd"
								/>
							</svg>
							<span class="text-xs font-bold text-white">{event.photoCount}</span>
						</div>

						<!-- Content -->
						<div class="absolute bottom-0 left-0 right-0 p-3">
							<!-- Title -->
							<h3
								class="mb-1 text-sm font-black leading-tight text-white transition-all duration-300 group-hover:text-cyan-400"
							>
								{event.title}
							</h3>

							<!-- Date -->
							<div class="flex items-center gap-1 text-xs text-gray-300">
								<svg class="h-3 w-3" fill="currentColor" viewBox="0 0 20 20">
									<path
										fill-rule="evenodd"
										d="M6 2a1 1 0 00-1 1v1H4a2 2 0 00-2 2v10a2 2 0 002 2h12a2 2 0 002-2V6a2 2 0 00-2-2h-1V3a1 1 0 10-2 0v1H7V3a1 1 0 00-1-1zm0 5a1 1 0 000 2h8a1 1 0 100-2H6z"
										clip-rule="evenodd"
									/>
								</svg>
								<span>{event.date}</span>
							</div>
						</div>

						<!-- Play icon overlay -->
						<div
							class="absolute inset-0 flex items-center justify-center opacity-0 transition-opacity duration-300 group-hover:opacity-100"
						>
							<div
								class="flex h-12 w-12 items-center justify-center rounded-full bg-white/20 backdrop-blur-sm"
							>
								<svg
									class="h-6 w-6 text-white"
									fill="none"
									viewBox="0 0 24 24"
									stroke="currentColor"
									stroke-width="2"
								>
									<path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
								</svg>
							</div>
						</div>

						<!-- Border Glow -->
						<div
							class="absolute inset-0 border-2 border-transparent bg-gradient-to-r {event.color} opacity-0 transition-all duration-500 group-hover:opacity-40"
							style="mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0); mask-composite: exclude; padding: 2px;"
						></div>
					</a>
				{/if}
			{/each}
		</div>
	</div>

	<!-- Stats Section -->
	{#if mounted}
		<div
			in:fly={{ y: 30, duration: 800, delay: 600, easing: cubicOut }}
			class="relative z-10 mx-auto mt-12 max-w-4xl sm:mt-16 md:mt-20"
		>
			<div
				class="rounded-2xl border border-white/10 bg-white/5 p-6 backdrop-blur-xl sm:rounded-3xl sm:p-8 md:p-12"
			>
				<div class="grid grid-cols-2 gap-6 sm:gap-8 md:grid-cols-4">
					<div class="text-center">
						<div class="mb-1 text-3xl font-black text-blue-400 sm:mb-2 sm:text-4xl md:text-5xl">
							{events.length}
						</div>
						<div class="text-xs text-gray-400 sm:text-sm md:text-base">Event Album</div>
					</div>
					<div class="text-center">
						<div class="mb-1 text-3xl font-black text-purple-400 sm:mb-2 sm:text-4xl md:text-5xl">
							{events.reduce((sum, e) => sum + e.photoCount, 0)}+
						</div>
						<div class="text-xs text-gray-400 sm:text-sm md:text-base">Total Foto</div>
					</div>
					<div class="text-center">
						<div class="mb-1 text-3xl font-black text-cyan-400 sm:mb-2 sm:text-4xl md:text-5xl">
							8+
						</div>
						<div class="text-xs text-gray-400 sm:text-sm md:text-base">Tahun Bersama</div>
					</div>
					<div class="text-center">
						<div class="mb-1 text-3xl font-black text-orange-400 sm:mb-2 sm:text-4xl md:text-5xl">
							∞
						</div>
						<div class="text-xs text-gray-400 sm:text-sm md:text-base">Kenangan</div>
					</div>
				</div>
			</div>
		</div>
	{/if}
</section>

<style>
	@keyframes float {
		0%,
		100% {
			transform: translateY(0px) rotate(0deg);
		}
		50% {
			transform: translateY(-30px) rotate(180deg);
		}
	}
</style>
