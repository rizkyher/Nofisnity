<script lang="ts">
	import {
		NavigationMenuRoot,
		NavigationMenuList,
		NavigationMenuItem,
		NavigationMenuLink
	} from '$lib/components/ui/navigation-menu/index.js';
	import { Button } from '$lib/components/ui/button/index.js';
	import { onMount } from 'svelte';
	import { page } from '$app/stores';

	let scrollY = 0;
	let isMenuOpen = false;
	let activeSection = '';
	let isScrollingUp = false;
	let lastScrollY = 0;
	let mouseX = 0;
	let mouseY = 0;

	onMount(() => {
		const handleScroll = () => {
			const currentScrollY = window.scrollY;
			isScrollingUp = currentScrollY < lastScrollY;
			lastScrollY = currentScrollY;
			scrollY = currentScrollY;

			const sections = ['about', 'galeri', 'anggota', 'kenangan'];
			const sectionElements = sections.map((id) => document.getElementById(id));

			for (let i = sections.length - 1; i >= 0; i--) {
				const element = sectionElements[i];
				if (element && element.getBoundingClientRect().top <= 150) {
					activeSection = sections[i];
					break;
				}
			}
		};

		let ticking = false;
		const optimizedScroll = () => {
			if (!ticking) {
				requestAnimationFrame(() => {
					handleScroll();
					ticking = false;
				});
				ticking = true;
			}
		};

		const handleMouseMove = (e: MouseEvent) => {
			mouseX = e.clientX;
			mouseY = e.clientY;
		};

		window.addEventListener('scroll', optimizedScroll, { passive: true });
		window.addEventListener('mousemove', handleMouseMove, { passive: true });

		return () => {
			window.removeEventListener('scroll', optimizedScroll);
			window.removeEventListener('mousemove', handleMouseMove);
		};
	});

	function toggleMenu() {
		isMenuOpen = !isMenuOpen;
		if (typeof document !== 'undefined') {
			document.body.style.overflow = isMenuOpen ? 'hidden' : '';
		}
	}

	function closeMenu() {
		isMenuOpen = false;
		if (typeof document !== 'undefined') {
			document.body.style.overflow = '';
		}
	}

	const navItems = [
		{
			href: '/about',
			label: 'Tentang',
			icon: 'info',
			description: 'Pelajari lebih lanjut tentang kami',
			gradient: 'from-blue-500 to-cyan-500'
		},
		{
			href: '/galeri',
			label: 'Galeri',
			icon: 'gallery',
			description: 'Lihat koleksi foto terbaik kami',
			gradient: 'from-purple-500 to-pink-500'
		},
		{
			href: '/anggota',
			label: 'Anggota',
			icon: 'users',
			description: 'Kenali tim dan anggota kami',
			gradient: 'from-orange-500 to-red-500'
		},
		{
			href: '/kenangan',
			label: 'Kenangan',
			icon: 'heart',
			description: 'Momen-momen berharga kami',
			gradient: 'from-green-500 to-emerald-500'
		}
	];

	function getIcon(iconName: string) {
		const icons: Record<string, string> = {
			info: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />`,
			gallery: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />`,
			users: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197m13.5-9a2.5 2.5 0 11-5 0 2.5 2.5 0 015 0z" />`,
			heart: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />`
		};
		return icons[iconName] || icons.info;
	}

	$: currentPath = $page.url.pathname;
	$: isRouteActive = (href: string) => currentPath === href;
	$: shouldHideNavbar = scrollY > 100 && !isScrollingUp && !isMenuOpen;
</script>

<svelte:window bind:scrollY />

<!-- Mobile Menu Backdrop -->
{#if isMenuOpen}
	<button
		class="fixed inset-0 z-40 bg-black/80 backdrop-blur-xl transition-all duration-500 lg:hidden"
		on:click={closeMenu}
		on:keydown={(e) => e.key === 'Escape' && closeMenu()}
		aria-label="Close mobile menu"
		tabindex="0"
	>
		<div
			class="absolute inset-0 bg-gradient-to-br from-purple-500/10 via-transparent to-blue-500/10"
		></div>
	</button>
{/if}

<header
	class="fixed top-0 z-50 w-full transition-all duration-700 ease-out {shouldHideNavbar
		? '-translate-y-full'
		: 'translate-y-0'}"
>
	<!-- Animated Background Gradient -->
	<div class="absolute inset-0 overflow-hidden">
		{#if scrollY > 20}
			<div class="absolute inset-0 bg-black/95 backdrop-blur-2xl"></div>
			<div
				class="absolute inset-0 bg-gradient-to-r from-purple-500/5 via-blue-500/5 to-pink-500/5 opacity-50"
			></div>
		{:else}
			<div
				class="absolute inset-0 bg-gradient-to-b from-black/80 via-black/40 to-transparent backdrop-blur-xl"
			></div>
		{/if}

		<!-- Animated Glow Lines -->
		<div
			class="absolute left-0 right-0 top-0 h-[2px] animate-pulse bg-gradient-to-r from-transparent via-white/30 to-transparent"
		></div>
		<div
			class="absolute bottom-0 left-0 right-0 h-[1px] bg-gradient-to-r from-transparent via-purple-500/20 to-transparent"
		></div>
	</div>

	<div class="container relative mx-auto flex h-20 max-w-7xl items-center justify-between px-6">
		<!-- Ultra Enhanced Logo -->
		<a
			href="/"
			class="group relative flex items-center gap-4 text-xl font-bold transition-all duration-700 hover:scale-105 active:scale-95"
		>
			<!-- Logo Glow Effect -->
			<div
				class="absolute -inset-4 rounded-full bg-gradient-to-r from-purple-500/20 via-blue-500/20 to-pink-500/20 opacity-0 blur-2xl transition-all duration-700 group-hover:animate-pulse group-hover:opacity-100"
			></div>

			<div class="relative">
				<div
					class="absolute inset-0 rounded-2xl bg-gradient-to-br from-purple-500/30 to-blue-500/30 opacity-0 blur-xl transition-all duration-700 group-hover:opacity-100"
				></div>

				<div
					class="relative overflow-hidden rounded-2xl bg-gradient-to-br from-gray-900 to-black p-[2px] shadow-2xl ring-2 ring-white/10 transition-all duration-700 group-hover:shadow-[0_0_30px_rgba(168,85,247,0.4)] group-hover:ring-white/30"
				>
					<div class="rounded-2xl bg-black p-2">
						<img
							src="/images/logo-nofisnity.png"
							alt="Logo Nofisnity"
							class="h-12 w-12 transition-all duration-700 group-hover:rotate-12 group-hover:scale-110"
						/>
					</div>
				</div>

				<!-- Rotating Ring -->
				<div
					class="absolute inset-0 rounded-2xl border-2 border-transparent bg-gradient-to-r from-purple-500 via-blue-500 to-pink-500 opacity-0 transition-all duration-700 group-hover:animate-spin group-hover:opacity-100"
					style="animation-duration: 3s; -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0); mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0); -webkit-mask-composite: xor; mask-composite: exclude; padding: 2px;"
				></div>
			</div>

			<div class="hidden sm:block">
				<div class="flex flex-col">
					<span
						class="relative text-2xl font-black tracking-tight text-white transition-all duration-700 group-hover:tracking-wider"
					>
						<span
							class="absolute inset-0 bg-gradient-to-r from-purple-400 via-blue-400 to-pink-400 bg-clip-text text-transparent opacity-0 blur-sm transition-all duration-700 group-hover:opacity-100"
							>Nofisnity</span
						>
						<span
							class="relative bg-gradient-to-r from-white via-gray-100 to-white bg-clip-text text-transparent"
							>Nofisnity</span
						>
					</span>
					<div
						class="mt-1 h-[2px] w-0 rounded-full bg-gradient-to-r from-purple-500 via-blue-500 to-pink-500 transition-all duration-700 group-hover:w-full"
					></div>
				</div>
			</div>
		</a>

		<!-- Ultra Enhanced Navigation Pills -->
		<NavigationMenuRoot
			class="absolute left-1/2 top-1/2 hidden -translate-x-1/2 -translate-y-1/2 lg:block"
		>
			<NavigationMenuList
				class="relative flex items-center gap-2 rounded-full border border-white/10 bg-black/60 p-2 shadow-2xl backdrop-blur-2xl"
			>
				<!-- Background Glow -->
				<div
					class="absolute inset-0 rounded-full bg-gradient-to-r from-purple-500/10 via-blue-500/10 to-pink-500/10 opacity-50"
				></div>

				{#each navItems as item, i}
					<NavigationMenuItem class="relative z-10">
						<NavigationMenuLink
							href={item.href}
							class="group relative flex items-center gap-3 rounded-full px-6 py-3 text-sm font-bold text-gray-300 transition-all duration-700 hover:scale-105 hover:text-white"
							data-active={isRouteActive(item.href) || activeSection === item.href.slice(1)}
						>
							<!-- Elegant Gradient Border on Hover -->
							<div
								class="absolute inset-0 rounded-full bg-gradient-to-r {item.gradient} p-[1px] opacity-0 transition-all duration-700 group-hover:opacity-100"
							>
								<div class="h-full w-full rounded-full bg-black"></div>
							</div>

							<!-- Sophisticated Background Layers -->
							<div
								class="absolute inset-0 rounded-full bg-gradient-to-br from-white/[0.08] to-transparent opacity-0 transition-all duration-700 group-hover:opacity-100 group-data-[active=true]:opacity-100"
							></div>
							<div
								class="absolute inset-0 rounded-full bg-gradient-to-r {item.gradient} opacity-0 blur-xl transition-all duration-700 group-hover:opacity-20 group-data-[active=true]:opacity-25"
							></div>

							<!-- Icon with Elegant Glow -->
							<div class="relative">
								<!-- Outer Glow Ring -->
								<div
									class="absolute -inset-2 rounded-full bg-gradient-to-r {item.gradient} opacity-0 blur-lg transition-all duration-700 group-hover:opacity-40 group-data-[active=true]:opacity-50"
								></div>

								<!-- Icon Background -->
								<div
									class="absolute inset-0 rounded-full bg-gradient-to-br from-white/10 to-transparent opacity-0 transition-all duration-700 group-hover:opacity-100"
								></div>

								<svg
									class="relative z-10 h-5 w-5 transition-all duration-700 group-hover:rotate-[360deg] group-hover:scale-110"
									fill="none"
									viewBox="0 0 24 24"
									stroke="currentColor"
									stroke-width="2"
								>
									{@html getIcon(item.icon)}
								</svg>
							</div>

							<span class="relative z-10 transition-all duration-700 group-hover:tracking-wide"
								>{item.label}</span
							>

							<!-- Elegant Multi-Layer Active Indicator -->
							<div
								class="absolute -bottom-2 left-1/2 h-[2px] w-0 -translate-x-1/2 rounded-full bg-gradient-to-r {item.gradient} shadow-current/50 shadow-lg transition-all duration-700 group-hover:w-4/5 group-data-[active=true]:w-4/5"
							></div>
							<div
								class="absolute -bottom-2 left-1/2 h-[6px] w-0 -translate-x-1/2 rounded-full bg-gradient-to-r {item.gradient} opacity-30 blur-sm transition-all duration-700 group-hover:w-3/4 group-data-[active=true]:w-3/4"
							></div>
						</NavigationMenuLink>
					</NavigationMenuItem>
				{/each}
			</NavigationMenuList>
		</NavigationMenuRoot>

		<!-- Action Buttons -->
		<div class="flex items-center gap-3">
			<!-- Social Button -->
			<div class="group relative hidden sm:block">
				<Button
					variant="ghost"
					size="icon"
					onclick={() => window.open('https://www.instagram.com/nofisnity.ceria', '_blank')}
					class="relative h-12 w-12 overflow-hidden rounded-full border border-white/10 bg-black/60 shadow-lg backdrop-blur-xl transition-all duration-500 hover:scale-110 hover:border-pink-400/40 hover:shadow-[0_0_25px_rgba(236,72,153,0.4)] active:scale-95"
					aria-label="Instagram Profiles"
				>
					<!-- Gradient glow layer -->
					<div
						class="absolute inset-0 bg-gradient-to-br from-pink-500/20 via-purple-500/20 to-yellow-400/20 opacity-0 transition-all duration-500 group-hover:opacity-100"
					></div>

					<!-- Instagram icon -->
					<svg
						xmlns="http://www.w3.org/2000/svg"
						class="relative z-10 h-6 w-6 text-gray-300 transition-all duration-500 group-hover:scale-110 group-hover:text-white"
						fill="none"
						viewBox="0 0 24 24"
						stroke="currentColor"
						stroke-width="1.5"
					>
						<rect x="2" y="2" width="20" height="20" rx="5" ry="5" stroke="currentColor" />
						<path
							stroke-linecap="round"
							stroke-linejoin="round"
							d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"
						/>
						<circle cx="17.5" cy="6.5" r="0.5" fill="currentColor" />
					</svg>
				</Button>

				<!-- Tooltip daftar akun -->
				<div
					class="absolute left-1/2 top-full mt-3 -translate-x-1/2 rounded-xl border border-white/10 bg-black/90 px-4 py-3 text-sm font-medium text-white opacity-0 shadow-2xl backdrop-blur-xl transition-all duration-300 group-hover:translate-y-1 group-hover:opacity-100"
				>
					<p class="mb-2 text-xs uppercase tracking-wider text-pink-400">Instagram</p>
					<ul class="space-y-1 text-gray-300">
						<li>
							<a
								href="https://www.instagram.com/nofisnity.ceria"
								target="_blank"
								class="hover:text-white hover:underline">@nofisnity.ceria</a
							>
						</li>
						<li>
							<a
								href="https://www.instagram.com/of.nofisnity"
								target="_blank"
								class="hover:text-white hover:underline">@of.nofisnity</a
							>
						</li>
						<li>
							<a
								href="https://www.instagram.com/sgenofis_bazzoka"
								target="_blank"
								class="hover:text-white hover:underline">@sgenofis_bazzoka</a
							>
						</li>
						<li>
							<a
								href="https://www.instagram.com/mitersnity.infinity"
								target="_blank"
								class="hover:text-white hover:underline">@mitersnity.infinity</a
							>
						</li>
					</ul>

					<!-- Segitiga kecil -->
					<div
						class="absolute -top-1 left-1/2 h-2 w-2 -translate-x-1/2 rotate-45 border-l border-t border-white/10 bg-black/90"
					></div>
				</div>
			</div>

			<!-- CTA Button -->
			<Button
				class="group relative hidden h-12 items-center gap-3 overflow-hidden rounded-full border border-white/20 bg-gradient-to-r from-purple-600 to-blue-600 px-8 py-3 font-bold text-white shadow-xl transition-all duration-500 hover:scale-105 hover:border-white/40 hover:shadow-[0_0_30px_rgba(168,85,247,0.5)] active:scale-95 sm:flex"
				onclick={() => {
					const message = encodeURIComponent('Halo, saya ingin bertanya tentang Nofisnity ✨');
					window.open(`https://wa.me/6282126053981?text=${message}`, '_blank');
				}}
			>
				<!-- Shine Effect -->
				<div
					class="absolute inset-0 -translate-x-full bg-gradient-to-r from-transparent via-white/30 to-transparent transition-all duration-700 group-hover:translate-x-full"
				></div>

				<svg
					class="relative z-10 h-5 w-5 transition-all duration-500 group-hover:rotate-12"
					fill="none"
					viewBox="0 0 24 24"
					stroke="currentColor"
					stroke-width="2"
				>
					<path
						stroke-linecap="round"
						stroke-linejoin="round"
						d="M3 8l7.89 4.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
					/>
				</svg>
				<span class="relative z-10">Kontak</span>
			</Button>

			<!-- Mobile Menu Button -->
			<Button
				variant="ghost"
				size="icon"
				class="relative h-12 w-12 overflow-hidden rounded-full border bg-black/60 shadow-lg backdrop-blur-xl transition-all duration-500 hover:scale-105 lg:hidden {isMenuOpen
					? 'scale-95 border-white/30 bg-white/10 shadow-[0_0_20px_rgba(168,85,247,0.3)]'
					: 'border-white/10 hover:border-white/30'}"
				onclick={toggleMenu}
				aria-label="Toggle menu"
			>
				<div
					class="absolute inset-0 bg-gradient-to-br from-purple-500/20 to-blue-500/20 opacity-0 transition-all duration-500 {isMenuOpen
						? 'opacity-100'
						: ''}"
				></div>
				<svg
					xmlns="http://www.w3.org/2000/svg"
					class="relative z-10 h-6 w-6 text-gray-300 transition-all duration-700 {isMenuOpen
						? 'rotate-180 scale-90 text-white'
						: ''}"
					fill="none"
					viewBox="0 0 24 24"
					stroke="currentColor"
					stroke-width="2"
				>
					{#if isMenuOpen}
						<path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
					{:else}
						<path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h8m-8 6h16" />
					{/if}
				</svg>
			</Button>
		</div>
	</div>

	<!-- Mobile Menu -->
	<div
		class="overflow-hidden transition-all duration-700 ease-out lg:hidden {isMenuOpen
			? 'max-h-screen opacity-100'
			: 'max-h-0 opacity-0'}"
	>
		<div class="relative border-t border-white/10 bg-black/95 backdrop-blur-2xl">
			<!-- Background Effects -->
			<div
				class="absolute inset-0 bg-gradient-to-br from-purple-500/5 via-transparent to-blue-500/5"
			></div>

			<nav class="container relative z-10 mx-auto max-w-7xl px-6 py-8">
				<div class="space-y-2">
					{#each navItems as item, i}
						<a
							href={item.href}
							class="group relative flex items-center justify-between overflow-hidden rounded-2xl border border-white/5 bg-white/[0.02] px-6 py-5 transition-all duration-700 hover:scale-[0.98] hover:border-white/20 hover:shadow-2xl active:scale-95"
							on:click={closeMenu}
							style="animation: slideInRight 0.5s ease-out {i * 80}ms both;"
						>
							<!-- Elegant Gradient Border -->
							<div
								class="absolute inset-0 rounded-2xl bg-gradient-to-r {item.gradient} p-[1px] opacity-0 transition-all duration-700 group-hover:opacity-100"
							>
								<div class="h-full w-full rounded-2xl bg-black"></div>
							</div>

							<!-- Multi-Layer Background Effects -->
							<div
								class="absolute inset-0 rounded-2xl bg-gradient-to-br from-white/[0.06] via-transparent to-white/[0.03] opacity-0 transition-all duration-700 group-hover:opacity-100"
							></div>
							<div
								class="absolute inset-0 rounded-2xl bg-gradient-to-r {item.gradient} opacity-0 blur-2xl transition-all duration-700 group-hover:opacity-15"
							></div>

							<!-- Shine Effect -->
							<div
								class="absolute inset-0 -translate-x-full bg-gradient-to-r from-transparent via-white/10 to-transparent transition-all duration-1000 group-hover:translate-x-full"
							></div>

							<div class="relative z-10 flex items-center gap-5">
								<!-- Elegant Icon Container -->
								<div
									class="relative overflow-hidden rounded-xl bg-gradient-to-br from-white/[0.08] to-white/[0.03] p-3 transition-all duration-700 group-hover:scale-110 group-hover:shadow-lg"
								>
									<!-- Icon Glow -->
									<div
										class="absolute -inset-1 rounded-xl bg-gradient-to-r {item.gradient} opacity-0 blur-lg transition-all duration-700 group-hover:opacity-60"
									></div>
									<div
										class="absolute inset-0 rounded-xl bg-gradient-to-br from-white/10 to-transparent opacity-0 transition-all duration-700 group-hover:opacity-100"
									></div>

									<svg
										class="relative z-10 h-6 w-6 text-gray-400 transition-all duration-700 group-hover:rotate-[360deg] group-hover:scale-110 group-hover:text-white"
										fill="none"
										viewBox="0 0 24 24"
										stroke="currentColor"
										stroke-width="2"
									>
										{@html getIcon(item.icon)}
									</svg>
								</div>

								<div class="flex flex-col">
									<span
										class="text-lg font-bold text-white transition-all duration-700 group-hover:tracking-wide"
										>{item.label}</span
									>
									<span
										class="text-sm text-gray-400 transition-all duration-700 group-hover:text-gray-300"
										>{item.description}</span
									>
								</div>
							</div>

							<!-- Elegant Arrow -->
							<div class="relative z-10">
								<div
									class="absolute inset-0 rounded-full bg-gradient-to-r {item.gradient} opacity-0 blur-md transition-all duration-700 group-hover:opacity-40"
								></div>
								<svg
									class="relative h-5 w-5 text-gray-600 transition-all duration-700 group-hover:translate-x-2 group-hover:scale-110 group-hover:text-white"
									fill="none"
									viewBox="0 0 24 24"
									stroke="currentColor"
									stroke-width="2"
								>
									<path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
								</svg>
							</div>
						</a>
					{/each}

					<div class="mt-8 space-y-4 border-t border-white/10 pt-6">
						<!-- Social Links -->
						<div class="flex justify-center gap-3 sm:gap-4">
							<div class="relative">
								<Button
									variant="ghost"
									size="icon"
									onclick={() => window.open('https://www.instagram.com/nofisnity.ceria', '_blank')}
									class="relative h-12 w-12 overflow-hidden rounded-full border border-white/10 bg-black/70 shadow-md backdrop-blur-md transition-all duration-500 hover:scale-105 hover:border-pink-400/40 hover:shadow-[0_0_20px_rgba(236,72,153,0.4)] active:scale-95"
									aria-label="Instagram Profiles"
								>
									<!-- Gradient glow -->
									<div
										class="absolute inset-0 bg-gradient-to-br from-pink-500/20 via-purple-500/20 to-yellow-400/20 opacity-0 transition-all duration-500 group-hover:opacity-100"
									></div>

									<!-- Instagram Icon -->
									<svg
										xmlns="http://www.w3.org/2000/svg"
										class="relative z-10 h-6 w-6 text-gray-300 transition-all duration-300 group-hover:scale-110 group-hover:text-white"
										fill="none"
										viewBox="0 0 24 24"
										stroke="currentColor"
										stroke-width="1.5"
									>
										<rect x="2" y="2" width="20" height="20" rx="5" ry="5" stroke="currentColor" />
										<path
											stroke-linecap="round"
											stroke-linejoin="round"
											d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"
										/>
										<circle cx="17.5" cy="6.5" r="0.5" fill="currentColor" />
									</svg>
								</Button>

								<!-- Tooltip / Dropdown untuk Mobile -->
								<div
									class="absolute left-1/2 top-full mt-2 w-56 -translate-x-1/2 rounded-2xl border border-white/10 bg-black/95 px-4 py-3 text-sm font-medium text-white opacity-0 shadow-2xl backdrop-blur-xl transition-all duration-300 group-hover:translate-y-1 group-hover:opacity-100"
								>
									<p class="mb-1 text-center text-xs uppercase tracking-wider text-pink-400">
										Instagram
									</p>
									<div class="flex flex-col items-center space-y-1 text-gray-300">
										<a
											href="https://www.instagram.com/nofisnity.ceria"
											target="_blank"
											class="hover:text-white hover:underline">@nofisnity.ceria</a
										>
										<a
											href="https://www.instagram.com/of.nofisnity"
											target="_blank"
											class="hover:text-white hover:underline">@of.nofisnity</a
										>
										<a
											href="https://www.instagram.com/sgenofis_bazzoka"
											target="_blank"
											class="hover:text-white hover:underline">@sgenofis_bazzoka</a
										>
										<a
											href="https://www.instagram.com/mitersnity.infinity"
											target="_blank"
											class="hover:text-white hover:underline">@mitersnity.infinity</a
										>
									</div>

									<!-- Segitiga kecil -->
									<div
										class="absolute -top-1 left-1/2 h-2 w-2 -translate-x-1/2 rotate-45 border-l border-t border-white/10 bg-black/95"
									></div>
								</div>
							</div>
						</div>

						<!-- CTA Button -->
						<Button
							class="group relative w-full overflow-hidden rounded-2xl border border-white/20 bg-gradient-to-r from-purple-600 to-blue-600 py-6 text-lg font-bold text-white shadow-2xl transition-all duration-500 hover:scale-[0.98] hover:shadow-[0_0_30px_rgba(168,85,247,0.5)] active:scale-95"
							onclick={() => {
								const message = encodeURIComponent(
									'Halo, saya ingin bertanya tentang Nofisnity ✨'
								);
								window.open(`https://wa.me/6282126053981?text=${message}`, '_blank');
							}}
						>
							<div
								class="absolute inset-0 -translate-x-full bg-gradient-to-r from-transparent via-white/20 to-transparent transition-all duration-1000 group-hover:translate-x-full"
							></div>

							<div class="relative z-10 flex items-center justify-center gap-4">
								<svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
									<path
										stroke-linecap="round"
										stroke-linejoin="round"
										stroke-width="2"
										d="M3 8l7.89 4.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
									/>
								</svg>
								Kontak Kami
							</div>
						</Button>
					</div>
				</div>
			</nav>
		</div>
	</div>
</header>

<style>
	@keyframes slideInRight {
		from {
			opacity: 0;
			transform: translateX(30px);
		}
		to {
			opacity: 1;
			transform: translateX(0);
		}
	}
</style>
