<script lang="ts">
	import { fly, fade, scale } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';
	import { onMount } from 'svelte';
	import { page } from '$app/stores';

	// Data events (sama seperti di halaman galeri utama)
	const eventsData: Record<string, any> = {
		'reuni-2024': {
			title: 'Reuni Akbar 2024',
			description:
				'Pertemuan kembali setelah sekian lama berpisah. Moment spesial yang mempertemukan kembali keluarga besar Nofisnity.',
			date: '15 Agustus 2024',
			location: 'Hotel Grand Hyatt, Jakarta',
			color: 'from-blue-400 to-cyan-400',
			images: [
				{ src: '/images/galeri/1.png', caption: 'Foto bersama seluruh anggota', views: '1527' },
				{ src: '/images/galeri/2.png', caption: 'Moment kebersamaan', views: '1348' },
				{ src: '/images/galeri/3.png', caption: 'Sesi foto grup', views: '1175' },
				{ src: '/images/galeri/4.png', caption: 'Acara pembukaan', views: '982' },
				{ src: '/images/galeri/5.png', caption: 'Dinner bersama', views: '1654' },
				{ src: '/images/galeri/6.png', caption: 'Games seru', views: '774' },
				{ src: '/images/galeri/1.png', caption: 'Penampilan music', views: '1423' },
				{ src: '/images/galeri/2.png', caption: 'Closing ceremony', views: '1891' },
				{ src: '/images/galeri/3.png', caption: 'After party', views: '1256' }
			]
		},
		'gathering-2023': {
			title: 'Gathering Tahunan 2023',
			description: 'Kebersamaan yang tak terlupakan di akhir tahun 2023.',
			date: '20 Desember 2023',
			location: 'Villa Puncak, Bogor',
			color: 'from-purple-400 to-pink-400',
			images: [
				{ src: '/images/galeri/2.png', caption: 'Welcome gathering', views: '1234' },
				{ src: '/images/galeri/3.png', caption: 'BBQ night', views: '987' },
				{ src: '/images/galeri/4.png', caption: 'Campfire songs', views: '1456' },
				{ src: '/images/galeri/5.png', caption: 'Morning yoga', views: '876' }
			]
		}
	};

	let eventId = '';
	let event: any = null;
	let selectedImage: any = null;
	let mounted = false;

	onMount(() => {
		mounted = true;
		eventId = window.location.pathname.split('/').pop() || '';
		event = eventsData[eventId];
	});

	function openModal(img: any) {
		selectedImage = img;
		document.body.style.overflow = 'hidden';
	}

	function closeModal() {
		selectedImage = null;
		document.body.style.overflow = 'auto';
	}

	function handleKeydown(e: KeyboardEvent) {
		if (e.key === 'Escape' && selectedImage) {
			closeModal();
		}
	}
</script>

<svelte:head>
	<title>{event?.title || 'Event'} - Nofisnity</title>
	<meta name="description" content={event?.description || 'Galeri foto event Nofisnity'} />
</svelte:head>

<svelte:window on:keydown={handleKeydown} />

{#if event}
	<section
		class="relative min-h-screen overflow-hidden bg-black px-4 py-6 text-white sm:px-6 sm:py-8 md:px-12 lg:px-16"
	>
		<!-- Background Elements -->
		<div class="absolute inset-0 overflow-hidden opacity-20">
			<div
				class="absolute left-10 top-10 h-64 w-64 rounded-full bg-gradient-to-r {event.color} opacity-20 blur-3xl sm:left-20 sm:top-20 sm:h-96 sm:w-96"
				style="animation: float 10s ease-in-out infinite;"
			></div>
			<div
				class="absolute bottom-20 right-10 h-56 w-56 rounded-full bg-gradient-to-r {event.color} opacity-15 blur-3xl sm:bottom-40 sm:right-20 sm:h-80 sm:w-80"
				style="animation: float 12s ease-in-out infinite 2s;"
			></div>
		</div>

		<!-- Back Button -->
		{#if mounted}
			<div in:fade={{ duration: 400 }} class="relative z-10 mx-auto mb-6 max-w-7xl sm:mb-8">
				<a
					href="/galeri"
					class="group inline-flex items-center gap-2 rounded-full border border-white/10 bg-white/5 px-4 py-2 backdrop-blur-xl transition-all duration-300 hover:border-white/20 hover:bg-white/10 sm:px-5 sm:py-2.5"
				>
					<svg
						class="h-4 w-4 transition-transform duration-300 group-hover:-translate-x-1 sm:h-5 sm:w-5"
						fill="none"
						viewBox="0 0 24 24"
						stroke="currentColor"
						stroke-width="2"
					>
						<path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
					</svg>
					<span class="text-xs font-semibold sm:text-sm">Kembali ke Galeri</span>
				</a>
			</div>
		{/if}

		<!-- Header Section -->
		<div class="relative z-10 mx-auto mb-8 max-w-7xl sm:mb-12">
			{#if mounted}
				<div in:fly={{ y: -30, duration: 800, easing: cubicOut }}>
					<div class="mb-6">
						<h1
							class="mb-3 text-3xl font-black leading-tight sm:mb-4 sm:text-4xl md:text-5xl lg:text-6xl"
						>
							<span class="bg-gradient-to-r {event.color} bg-clip-text text-transparent">
								{event.title}
							</span>
						</h1>

						<div class="flex flex-wrap items-center gap-4 text-sm text-gray-400">
							<div class="flex items-center gap-2">
								<svg class="h-4 w-4" fill="currentColor" viewBox="0 0 20 20">
									<path
										fill-rule="evenodd"
										d="M6 2a1 1 0 00-1 1v1H4a2 2 0 00-2 2v10a2 2 0 002 2h12a2 2 0 002-2V6a2 2 0 00-2-2h-1V3a1 1 0 10-2 0v1H7V3a1 1 0 00-1-1zm0 5a1 1 0 000 2h8a1 1 0 100-2H6z"
										clip-rule="evenodd"
									/>
								</svg>
								<span>{event.date}</span>
							</div>
							<div class="flex items-center gap-2">
								<svg class="h-4 w-4" fill="currentColor" viewBox="0 0 20 20">
									<path
										fill-rule="evenodd"
										d="M5.05 4.05a7 7 0 119.9 9.9L10 18.9l-4.95-4.95a7 7 0 010-9.9zM10 11a2 2 0 100-4 2 2 0 000 4z"
										clip-rule="evenodd"
									/>
								</svg>
								<span>{event.location}</span>
							</div>
							<div class="flex items-center gap-2">
								<svg class="h-4 w-4" fill="currentColor" viewBox="0 0 20 20">
									<path
										fill-rule="evenodd"
										d="M4 3a2 2 0 00-2 2v10a2 2 0 002 2h12a2 2 0 002-2V5a2 2 0 00-2-2H4zm12 12H4l4-8 3 6 2-4 3 6z"
										clip-rule="evenodd"
									/>
								</svg>
								<span>{event.images.length} Foto</span>
							</div>
						</div>
					</div>
				</div>
			{/if}
		</div>

		<!-- Gallery Grid - TikTok Style -->
		<div class="relative z-10 mx-auto max-w-7xl">
			<div class="grid grid-cols-3 gap-1">
				{#each event.images as img, i}
					{#if mounted}
						<button
							in:scale={{ duration: 400, delay: i * 50, easing: cubicOut, start: 0.8 }}
							on:click={() => openModal(img)}
							class="group relative aspect-[3/4] overflow-hidden bg-gray-900 focus:outline-none"
						>
							<img
								src={img.src}
								alt={img.caption}
								class="h-full w-full object-cover transition-all duration-500 group-hover:scale-105"
							/>

							<!-- Overlay on hover -->
							<div
								class="absolute inset-0 bg-black/40 opacity-0 transition-opacity duration-300 group-hover:opacity-100"
							></div>

							<!-- View count -->
							<div class="absolute bottom-2 left-2 flex items-center gap-1">
								<svg
									class="h-3 w-3 text-white drop-shadow-lg"
									fill="currentColor"
									viewBox="0 0 20 20"
								>
									<path d="M10 12a2 2 0 100-4 2 2 0 000 4z" />
									<path
										fill-rule="evenodd"
										d="M.458 10C1.732 5.943 5.522 3 10 3s8.268 2.943 9.542 7c-1.274 4.057-5.064 7-9.542 7S1.732 14.057.458 10zM14 10a4 4 0 11-8 0 4 4 0 018 0z"
										clip-rule="evenodd"
									/>
								</svg>
								<span class="text-xs font-bold text-white drop-shadow-lg">{img.views}</span>
							</div>

							<!-- Play icon overlay (untuk menunjukkan bisa diklik) -->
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
										<path
											stroke-linecap="round"
											stroke-linejoin="round"
											d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0zM10 7v6m3-3H7"
										/>
									</svg>
								</div>
							</div>
						</button>
					{/if}
				{/each}
			</div>
		</div>

		<!-- Share Section -->
		{#if mounted}
			<div
				in:fly={{ y: 30, duration: 800, delay: 400 }}
				class="relative z-10 mx-auto mt-12 max-w-3xl sm:mt-16"
			>
				<div class="rounded-2xl border border-white/10 bg-white/5 p-6 backdrop-blur-xl sm:p-8">
					<h3 class="mb-3 text-xl font-black text-white sm:mb-4 sm:text-2xl">
						Bagikan Kenangan Ini
					</h3>
					<p class="mb-4 text-sm text-gray-400 sm:mb-6">
						Ceritakan moment spesial ini kepada teman-teman
					</p>
					<div class="flex flex-wrap items-center justify-center gap-3">
						<button
							class="group flex items-center gap-2 rounded-xl border border-white/20 bg-white/5 px-5 py-2.5 backdrop-blur-xl transition-all duration-300 hover:scale-105 hover:border-white/40 hover:bg-white/10"
						>
							<svg class="h-5 w-5 text-blue-400" fill="currentColor" viewBox="0 0 24 24">
								<path
									d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"
								/>
							</svg>
							<span class="text-sm font-bold text-white">Share</span>
						</button>

						<button
							class="group flex items-center gap-2 rounded-xl border border-white/20 bg-white/5 px-5 py-2.5 backdrop-blur-xl transition-all duration-300 hover:scale-105 hover:border-white/40 hover:bg-white/10"
						>
							<svg class="h-5 w-5 text-pink-400" fill="currentColor" viewBox="0 0 24 24">
								<path
									d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"
								/>
							</svg>
							<span class="text-sm font-bold text-white">Instagram</span>
						</button>

						<button
							class="group flex items-center gap-2 rounded-xl border border-white/20 bg-white/5 px-5 py-2.5 backdrop-blur-xl transition-all duration-300 hover:scale-105 hover:border-white/40 hover:bg-white/10"
						>
							<svg class="h-5 w-5 text-green-400" fill="currentColor" viewBox="0 0 24 24">
								<path
									d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"
								/>
							</svg>
							<span class="text-sm font-bold text-white">WhatsApp</span>
						</button>
					</div>
				</div>
			</div>
		{/if}
	</section>

	<!-- Modal Lightbox -->
	{#if selectedImage}
		<div
			in:fade={{ duration: 200 }}
			out:fade={{ duration: 200 }}
			class="fixed inset-0 z-50 flex items-center justify-center bg-black/95 p-4 backdrop-blur-sm"
			on:click={closeModal}
			on:keydown={(e) => e.key === 'Enter' && closeModal()}
			role="button"
			tabindex="0"
		>
			<button
				on:click={closeModal}
				class="absolute right-4 top-4 z-10 flex h-10 w-10 items-center justify-center rounded-full border border-white/20 bg-black/50 backdrop-blur-xl transition-all duration-300 hover:scale-110 hover:bg-white/10 sm:right-6 sm:top-6 sm:h-12 sm:w-12"
				aria-label="Tutup modal"
			>
				<svg
					class="h-5 w-5 text-white sm:h-6 sm:w-6"
					fill="none"
					viewBox="0 0 24 24"
					stroke="currentColor"
					stroke-width="2"
				>
					<path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
				</svg>
			</button>

			<div
				in:scale={{ duration: 300, easing: cubicOut, start: 0.9 }}
				out:scale={{ duration: 200, easing: cubicOut, start: 1 }}
				class="relative max-h-[90vh] w-full max-w-4xl"
				on:click|stopPropagation
				on:keydown|stopPropagation
				role="button"
				tabindex="0"
			>
				<img
					src={selectedImage.src}
					alt={selectedImage.caption}
					class="mx-auto max-h-[75vh] w-auto rounded-xl shadow-2xl sm:max-h-[80vh]"
				/>

				<div class="mt-4 text-center sm:mt-6">
					<p class="mb-2 text-base font-semibold text-white sm:text-lg">{selectedImage.caption}</p>
					<div class="flex items-center justify-center gap-2 text-gray-400">
						<svg class="h-4 w-4" fill="currentColor" viewBox="0 0 20 20">
							<path d="M10 12a2 2 0 100-4 2 2 0 000 4z" />
							<path
								fill-rule="evenodd"
								d="M.458 10C1.732 5.943 5.522 3 10 3s8.268 2.943 9.542 7c-1.274 4.057-5.064 7-9.542 7S1.732 14.057.458 10zM14 10a4 4 0 11-8 0 4 4 0 018 0z"
								clip-rule="evenodd"
							/>
						</svg>
						<span class="text-sm">{selectedImage.views} views</span>
					</div>
				</div>
			</div>
		</div>
	{/if}
{:else}
	<section class="flex min-h-screen items-center justify-center bg-black px-4 text-white sm:px-6">
		<div class="text-center">
			<h1 class="mb-3 text-3xl font-black sm:mb-4 sm:text-4xl">Event Tidak Ditemukan</h1>
			<p class="mb-6 text-sm text-gray-400 sm:mb-8 sm:text-base">
				Maaf, event yang Anda cari tidak tersedia.
			</p>
			<a
				href="/galeri"
				class="inline-flex items-center gap-2 rounded-xl border border-white/20 bg-white/5 px-5 py-2.5 backdrop-blur-xl transition-all duration-300 hover:bg-white/10 sm:px-6 sm:py-3"
			>
				<svg
					class="h-4 w-4 sm:h-5 sm:w-5"
					fill="none"
					viewBox="0 0 24 24"
					stroke="currentColor"
					stroke-width="2"
				>
					<path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
				</svg>
				<span class="text-xs font-semibold sm:text-sm">Kembali ke Galeri</span>
			</a>
		</div>
	</section>
{/if}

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
