<script lang="ts">
	import { fade } from 'svelte/transition';

	const currentYear = new Date().getFullYear();

	const socialLinks = [
		{
			name: 'Instagram',
			url: '#',
			icon: 'M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z'
		},
		{
			name: 'Facebook',
			url: '#',
			icon: 'M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z'
		},
		{
			name: 'YouTube',
			url: '#',
			icon: 'M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z'
		},
		{
			name: 'Twitter',
			url: '#',
			icon: 'M23.953 4.57a10 10 0 01-2.825.775 4.958 4.958 0 002.163-2.723c-.951.555-2.005.959-3.127 1.184a4.92 4.92 0 00-8.384 4.482C7.69 8.095 4.067 6.13 1.64 3.162a4.822 4.822 0 00-.666 2.475c0 1.71.87 3.213 2.188 4.096a4.904 4.904 0 01-2.228-.616v.06a4.923 4.923 0 003.946 4.827 4.996 4.996 0 01-2.212.085 4.936 4.936 0 004.604 3.417 9.867 9.867 0 01-6.102 2.105c-.39 0-.779-.023-1.17-.067a13.995 13.995 0 007.557 2.209c9.053 0 13.998-7.496 13.998-13.985 0-.21 0-.42-.015-.63A9.935 9.935 0 0024 4.59z'
		}
	];

	const quickLinks = [
		{ name: 'Beranda', url: '/' },
		{ name: 'Galeri', url: '/galeri' },
		{ name: 'Anggota', url: '/anggota' },
		{ name: 'Tentang', url: '/tentang' }
	];

	const legalLinks = [
		{ name: 'Kebijakan Privasi', url: '/privacy' },
		{ name: 'Syarat & Ketentuan', url: '/terms' }
	];
</script>

<footer
	class="relative overflow-hidden border-t border-white/10 bg-gradient-to-br from-slate-950 via-gray-950 to-black text-white"
	in:fade={{ duration: 600 }}
>
	<!-- Animated Background -->
	<div class="absolute inset-0 overflow-hidden">
		<div
			class="absolute -left-20 top-0 h-64 w-64 rounded-full bg-gradient-to-r from-blue-500/5 to-purple-500/5 blur-3xl"
		></div>
		<div
			class="absolute -right-20 bottom-0 h-64 w-64 rounded-full bg-gradient-to-r from-cyan-500/5 to-blue-500/5 blur-3xl"
		></div>
	</div>

	<!-- Main Footer Content -->
	<div class="relative z-10 mx-auto max-w-7xl px-6 py-12 md:px-12 lg:px-16 lg:py-16">
		<div class="grid gap-10 md:grid-cols-2 lg:grid-cols-4 lg:gap-12">
			<!-- Brand Section -->
			<div class="space-y-4 md:col-span-2 lg:col-span-1">
				<div class="flex items-center gap-3">
					<div class="rounded-lg bg-gradient-to-br from-blue-500/20 to-cyan-500/20 p-2">
						<img
							src="/images/logo-nofisnity.png"
							alt="Logo Nofisnity"
							class="h-10 w-10 object-contain"
						/>
					</div>
					<span
						class="bg-gradient-to-r from-blue-400 to-cyan-400 bg-clip-text text-2xl font-bold text-transparent"
					>
						Nofisnity
					</span>
				</div>
				<p class="text-sm leading-relaxed text-gray-400">
					Satu Dekade, Tak Terganti. Persatuan Sgenofis & Mitersnity sejak 2017.
				</p>
				<div class="flex items-center gap-2 text-sm text-gray-400">
					<div
						class="h-2 w-2 rounded-full bg-gradient-to-r from-blue-400 to-cyan-400"
						style="animation: pulse 2s ease-in-out infinite;"
					></div>
					<span>Est. 2017</span>
				</div>
			</div>

			<!-- Quick Links -->
			<div class="space-y-4">
				<h3 class="text-lg font-bold text-white">Navigasi</h3>
				<ul class="space-y-2.5">
					{#each quickLinks as link}
						<li>
							<a
								href={link.url}
								class="group inline-flex items-center text-sm text-gray-400 transition-colors duration-300 hover:text-cyan-400"
							>
								<svg
									class="mr-2 h-4 w-4 opacity-0 transition-all duration-300 group-hover:translate-x-0 group-hover:opacity-100"
									fill="none"
									viewBox="0 0 24 24"
									stroke="currentColor"
									stroke-width="2"
								>
									<path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
								</svg>
								<span class="transition-transform duration-300 group-hover:translate-x-1">
									{link.name}
								</span>
							</a>
						</li>
					{/each}
				</ul>
			</div>

			<!-- Contact Info -->
			<div class="space-y-4">
				<h3 class="text-lg font-bold text-white">Kontak</h3>
				<ul class="space-y-3">
					<li class="flex items-start gap-3 text-sm text-gray-400">
						<svg
							class="mt-0.5 h-5 w-5 flex-shrink-0 text-cyan-400"
							fill="none"
							viewBox="0 0 24 24"
							stroke="currentColor"
							stroke-width="2"
						>
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
							/>
						</svg>
						<a
							href="mailto:nofisnity@example.com"
							class="transition-colors duration-300 hover:text-cyan-400"
						>
							nofisnity@example.com
						</a>
					</li>
					<li class="flex items-start gap-3 text-sm text-gray-400">
						<svg
							class="mt-0.5 h-5 w-5 flex-shrink-0 text-cyan-400"
							fill="none"
							viewBox="0 0 24 24"
							stroke="currentColor"
							stroke-width="2"
						>
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"
							/>
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"
							/>
						</svg>
						<span>Bogor, West Java, Indonesia</span>
					</li>
				</ul>
			</div>

			<!-- Social Media -->
			<div class="space-y-4">
				<h3 class="text-lg font-bold text-white">Ikuti Kami</h3>
				<div class="flex flex-wrap gap-3">
					{#each socialLinks as social}
						<a
							href={social.url}
							aria-label={social.name}
							class="group relative flex h-10 w-10 items-center justify-center overflow-hidden rounded-lg border border-white/10 bg-white/5 backdrop-blur-sm transition-all duration-300 hover:scale-110 hover:border-cyan-400/50 hover:bg-cyan-400/10"
						>
							<svg
								class="h-5 w-5 text-gray-400 transition-colors duration-300 group-hover:text-cyan-400"
								fill="currentColor"
								viewBox="0 0 24 24"
							>
								<path d={social.icon} />
							</svg>
							<div
								class="absolute inset-0 rounded-lg bg-gradient-to-r from-blue-400 to-cyan-400 opacity-0 blur-lg transition-opacity duration-300 group-hover:opacity-30"
							></div>
						</a>
					{/each}
				</div>
				<p class="text-xs text-gray-500">Tetap terhubung dengan keluarga besar Nofisnity</p>
			</div>
		</div>

		<!-- Divider -->
		<div
			class="my-8 h-px w-full bg-gradient-to-r from-transparent via-white/10 to-transparent"
		></div>

		<!-- Bottom Bar -->
		<div class="flex flex-col items-center justify-between gap-4 md:flex-row">
			<!-- Copyright -->
			<p class="text-center text-sm text-gray-400">
				© {currentYear}
				<span class="font-semibold text-white">Nofisnity</span>. All rights reserved.
			</p>

			<!-- Legal Links -->
			<div class="flex flex-wrap items-center justify-center gap-4 text-sm text-gray-400">
				{#each legalLinks as link, index}
					<a href={link.url} class="transition-colors duration-300 hover:text-cyan-400">
						{link.name}
					</a>
					{#if index < legalLinks.length - 1}
						<span class="text-gray-600">•</span>
					{/if}
				{/each}
			</div>

			<!-- Made with Love -->
			<div class="flex items-center gap-2 text-sm text-gray-400">
				<span>Made with</span>
				<svg
					class="h-4 w-4 text-red-500"
					fill="currentColor"
					viewBox="0 0 20 20"
					style="animation: pulse 2s ease-in-out infinite;"
				>
					<path
						d="M3.172 5.172a4 4 0 015.656 0L10 6.343l1.172-1.171a4 4 0 115.656 5.656L10 17.657l-6.828-6.829a4 4 0 010-5.656z"
					/>
				</svg>
				<span>by Nofisnity</span>
			</div>
		</div>
	</div>

	<!-- Scroll to Top Button -->
	<button
		on:click={() => window.scrollTo({ top: 0, behavior: 'smooth' })}
		class="group absolute bottom-6 right-6 flex h-12 w-12 items-center justify-center rounded-full border border-white/10 bg-white/5 backdrop-blur-sm transition-all duration-300 hover:scale-110 hover:border-cyan-400/50 hover:bg-cyan-400/10"
		aria-label="Scroll to top"
	>
		<svg
			class="h-5 w-5 text-gray-400 transition-colors duration-300 group-hover:text-cyan-400"
			fill="none"
			viewBox="0 0 24 24"
			stroke="currentColor"
			stroke-width="2"
		>
			<path stroke-linecap="round" stroke-linejoin="round" d="M5 10l7-7m0 0l7 7m-7-7v18" />
		</svg>
	</button>
</footer>

<style>
	@keyframes pulse {
		0%,
		100% {
			opacity: 1;
			transform: scale(1);
		}
		50% {
			opacity: 0.5;
			transform: scale(1.1);
		}
	}
</style>
