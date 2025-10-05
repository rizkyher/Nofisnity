<script lang="ts">
	import { fly, fade, scale } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';
	import { onMount } from 'svelte';

	// Data anggota - nanti bisa diganti dengan API call
	const anggota = [
		{
			id: 'Hendri-Irshan',
			nama: 'Hendri Irshan',
			peran: 'Ketua Angkatan',
			foto: '/images/anggota/1.jpeg',
			status: 'active',
			angkatan: 'Sgenofis'
		},
		{
			id: 'dzikri-nahrul',
			nama: 'Dzikri Nahrul',
			peran: 'Wakil Ketua',
			foto: '/images/anggota/1.jpeg',
			status: 'active',
			angkatan: 'Sgenofis'
		},
		{
			id: 'Amelia-Zahra',
			nama: 'Amelia Zahra',
			peran: 'Sekretaris',
			foto: '/images/anggota/1.jpeg',
			status: 'active',
			angkatan: 'Mitersnity'
		},
		{
			id: 'Rhaja-Salman',
			nama: 'Rhaja Salman',
			peran: 'Bendahara',
			foto: '/images/anggota/1.jpeg',
			status: 'active',
			angkatan: 'Sgenofis'
		}
	];

	let mounted = false;
	let searchQuery = '';
	let selectedFilter = 'all';

	onMount(() => {
		mounted = true;
	});

	$: filteredAnggota = anggota.filter((a) => {
		const matchSearch =
			a.nama.toLowerCase().includes(searchQuery.toLowerCase()) ||
			a.peran.toLowerCase().includes(searchQuery.toLowerCase());
		const matchFilter =
			selectedFilter === 'all' || a.angkatan.toLowerCase() === selectedFilter.toLowerCase();
		return matchSearch && matchFilter;
	});
</script>

<svelte:head>
	<title>Anggota - Nofisnity</title>
	<meta name="description" content="Daftar anggota Nofisnity." />
</svelte:head>

<section
	class="relative min-h-screen overflow-hidden px-4 py-12 text-white sm:px-6 sm:py-16 md:px-12 lg:px-16"
>
	<!-- Background Elements -->
	<div class="absolute inset-0 overflow-hidden opacity-30">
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
	<div class="relative z-10 mx-auto mb-8 max-w-7xl text-center sm:mb-12 md:mb-16">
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
						<path
							d="M9 6a3 3 0 11-6 0 3 3 0 016 0zM17 6a3 3 0 11-6 0 3 3 0 016 0zM12.93 17c.046-.327.07-.66.07-1a6.97 6.97 0 00-1.5-4.33A5 5 0 0119 16v1h-6.07zM6 11a5 5 0 015 5v1H1v-1a5 5 0 015-5z"
						/>
					</svg>
					<span class="text-xs font-semibold text-gray-300 sm:text-sm">Keluarga Besar</span>
				</div>

				<!-- Title -->
				<h1
					class="mb-4 text-4xl font-black leading-tight tracking-tight sm:mb-6 sm:text-5xl md:text-7xl lg:text-8xl"
				>
					<span class="block">
						<span
							class="bg-gradient-to-r from-white via-blue-100 to-white bg-clip-text text-transparent"
						>
							Anggota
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
					Daftar keluarga besar angkatan
					<span class="font-bold text-white">2017</span>. Satu keluarga, satu tujuan, satu dekade
					tak terganti.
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

	<!-- Search & Filter -->
	{#if mounted}
		<div
			in:fly={{ y: 20, duration: 600, delay: 200 }}
			class="relative z-10 mx-auto mb-8 max-w-4xl sm:mb-12"
		>
			<div class="flex flex-col gap-3 sm:gap-4">
				<!-- Search Bar -->
				<div class="relative flex-1">
					<input
						type="text"
						bind:value={searchQuery}
						placeholder="Cari nama atau peran..."
						class="w-full rounded-xl border border-white/10 bg-white/5 px-4 py-3 pl-11 text-sm text-white placeholder-gray-400 backdrop-blur-xl transition-all duration-300 focus:border-cyan-400/50 focus:bg-white/10 focus:outline-none sm:rounded-2xl sm:px-5 sm:py-4 sm:pl-12 sm:text-base"
					/>
					<svg
						class="absolute left-3.5 top-1/2 h-4 w-4 -translate-y-1/2 text-gray-400 sm:left-4 sm:h-5 sm:w-5"
						fill="none"
						viewBox="0 0 24 24"
						stroke="currentColor"
						stroke-width="2"
					>
						<path
							stroke-linecap="round"
							stroke-linejoin="round"
							d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"
						/>
					</svg>
				</div>

				<!-- Filter Buttons -->
				<div class="flex gap-2">
					<button
						on:click={() => (selectedFilter = 'all')}
						class="flex-1 rounded-xl border px-4 py-3 text-xs font-bold transition-all duration-300 sm:flex-none sm:rounded-2xl sm:px-6 sm:py-4 sm:text-sm {selectedFilter ===
						'all'
							? 'border-cyan-400 bg-cyan-400/20 text-cyan-400'
							: 'border-white/10 bg-white/5 text-gray-400 hover:border-white/20 hover:bg-white/10'}"
					>
						Semua
					</button>
					<button
						on:click={() => (selectedFilter = 'sgenofis')}
						class="flex-1 rounded-xl border px-4 py-3 text-xs font-bold transition-all duration-300 sm:flex-none sm:rounded-2xl sm:px-6 sm:py-4 sm:text-sm {selectedFilter ===
						'sgenofis'
							? 'border-blue-400 bg-blue-400/20 text-blue-400'
							: 'border-white/10 bg-white/5 text-gray-400 hover:border-white/20 hover:bg-white/10'}"
					>
						Sgenofis
					</button>
					<button
						on:click={() => (selectedFilter = 'mitersnity')}
						class="flex-1 rounded-xl border px-4 py-3 text-xs font-bold transition-all duration-300 sm:flex-none sm:rounded-2xl sm:px-6 sm:py-4 sm:text-sm {selectedFilter ===
						'mitersnity'
							? 'border-purple-400 bg-purple-400/20 text-purple-400'
							: 'border-white/10 bg-white/5 text-gray-400 hover:border-white/20 hover:bg-white/10'}"
					>
						Mitersnity
					</button>
				</div>
			</div>
		</div>
	{/if}

	<!-- Members Grid -->
	<div class="relative z-10 mx-auto max-w-7xl">
		{#if filteredAnggota.length > 0}
			<div class="grid grid-cols-2 gap-4 sm:gap-6 md:grid-cols-3 lg:grid-cols-4">
				{#each filteredAnggota as member, i}
					{#if mounted}
						<a
							href="/anggota/{member.id}"
							in:scale={{ duration: 600, delay: i * 80, easing: cubicOut, start: 0.8 }}
							class="group relative overflow-hidden rounded-xl focus:outline-none focus:ring-2 focus:ring-cyan-400 focus:ring-offset-2 focus:ring-offset-black sm:rounded-2xl"
						>
							<!-- Card Container -->
							<div class="relative overflow-hidden bg-gray-900">
								<!-- Photo -->
								<div class="relative aspect-[3/4] overflow-hidden">
									<img
										src={member.foto}
										alt={member.nama}
										class="h-full w-full object-cover transition-all duration-700 group-hover:scale-110 group-hover:brightness-110"
									/>

									<!-- Gradient Overlay -->
									<div
										class="absolute inset-0 bg-gradient-to-t from-black via-black/50 to-transparent"
									></div>

									<!-- Status Badge -->
									<div
										class="absolute right-2 top-2 flex items-center gap-1.5 rounded-full border border-white/20 bg-black/50 px-2.5 py-1 backdrop-blur-xl sm:right-3 sm:top-3 sm:gap-2 sm:px-3"
									>
										<div class="h-1.5 w-1.5 rounded-full bg-green-400 sm:h-2 sm:w-2"></div>
										<span class="text-xs font-semibold text-white">Active</span>
									</div>

									<!-- Angkatan Badge -->
									<div
										class="absolute left-2 top-2 rounded-full border border-white/20 bg-black/50 px-2.5 py-1 backdrop-blur-xl sm:left-3 sm:top-3 sm:px-3"
									>
										<span
											class="text-xs font-semibold {member.angkatan === 'Sgenofis'
												? 'text-blue-400'
												: 'text-purple-400'}"
										>
											{member.angkatan}
										</span>
									</div>
								</div>

								<!-- Info -->
								<div class="p-4 sm:p-5">
									<h2
										class="mb-1 text-lg font-black text-white transition-colors duration-300 group-hover:text-cyan-400 sm:text-xl"
									>
										{member.nama}
									</h2>
									<p class="mb-3 text-xs text-gray-400 sm:text-sm">{member.peran}</p>

									<!-- View Profile Button -->
									<div
										class="flex items-center gap-2 text-cyan-400 transition-all duration-300 group-hover:gap-3"
									>
										<span class="text-xs font-bold sm:text-sm">Lihat Profil</span>
										<svg
											class="h-3.5 w-3.5 transition-transform duration-300 group-hover:translate-x-1 sm:h-4 sm:w-4"
											fill="none"
											viewBox="0 0 24 24"
											stroke="currentColor"
											stroke-width="2.5"
										>
											<path
												stroke-linecap="round"
												stroke-linejoin="round"
												d="M13 7l5 5m0 0l-5 5m5-5H6"
											/>
										</svg>
									</div>
								</div>

								<!-- Hover Border Glow -->
								<div
									class="absolute inset-0 rounded-xl border-2 border-transparent bg-gradient-to-r from-blue-400 to-cyan-400 opacity-0 transition-all duration-500 group-hover:opacity-20 sm:rounded-2xl"
									style="mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0); mask-composite: exclude; padding: 2px;"
								></div>
							</div>
						</a>
					{/if}
				{/each}
			</div>
		{:else}
			<div
				class="rounded-2xl border border-white/10 bg-white/5 p-8 text-center backdrop-blur-xl sm:rounded-3xl sm:p-12"
			>
				<svg
					class="mx-auto mb-4 h-12 w-12 text-gray-400 sm:h-16 sm:w-16"
					fill="none"
					viewBox="0 0 24 24"
					stroke="currentColor"
				>
					<path
						stroke-linecap="round"
						stroke-linejoin="round"
						stroke-width="2"
						d="M9.172 16.172a4 4 0 015.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"
					/>
				</svg>
				<h3 class="mb-2 text-lg font-bold text-white sm:text-xl">Tidak ada hasil</h3>
				<p class="text-sm text-gray-400 sm:text-base">Coba ubah kata kunci pencarian atau filter</p>
			</div>
		{/if}
	</div>

	<!-- Stats Section -->
	{#if mounted}
		<div
			in:fly={{ y: 30, duration: 800, delay: 400 }}
			class="relative z-10 mx-auto mt-12 max-w-4xl sm:mt-16 md:mt-20"
		>
			<div
				class="rounded-2xl border border-white/10 bg-white/5 p-6 backdrop-blur-xl sm:rounded-3xl sm:p-8 md:p-12"
			>
				<div class="grid grid-cols-3 gap-4 sm:gap-8">
					<div class="text-center">
						<div class="mb-1 text-3xl font-black text-blue-400 sm:mb-2 sm:text-4xl md:text-5xl">
							{anggota.length}
						</div>
						<div class="text-xs text-gray-400 sm:text-sm md:text-base">Total Anggota</div>
					</div>
					<div class="text-center">
						<div class="mb-1 text-3xl font-black text-cyan-400 sm:mb-2 sm:text-4xl md:text-5xl">
							{anggota.filter((a) => a.angkatan === 'Sgenofis').length}
						</div>
						<div class="text-xs text-gray-400 sm:text-sm md:text-base">Sgenofis</div>
					</div>
					<div class="text-center">
						<div class="mb-1 text-3xl font-black text-purple-400 sm:mb-2 sm:text-4xl md:text-5xl">
							{anggota.filter((a) => a.angkatan === 'Mitersnity').length}
						</div>
						<div class="text-xs text-gray-400 sm:text-sm md:text-base">Mitersnity</div>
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
