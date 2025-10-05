<script>
	const angkatan = {
		nama: 'Nofisnity',
		tahun: 2017,
		deskripsi: `
      Nofisnity berdiri sejak tahun 2017 dengan semangat kebersamaan,
      persaudaraan, dan perjuangan untuk terus tumbuh bersama.
      Kami percaya bahwa setiap langkah kecil yang diambil bersama
      akan menjadi pondasi besar untuk masa depan.
    `,
		slogan: 'Tak mengeluh ketika jatuh, tetap tangguh ketika rapuh'
	};
</script>

<svelte:head>
	<title>About - {angkatan.nama}</title>
	<meta
		name="description"
		content="Tentang angkatan {angkatan.nama}, berdiri sejak {angkatan.tahun}"
	/>
</svelte:head>

<div class="noise-bg flex min-h-screen flex-col items-center justify-center bg-black px-6 py-20">
	<div class="max-w-4xl">
		<!-- Header Section -->
		<div class="fade-in-up delay-1 mb-16 text-center">
			<div class="mb-6 inline-block">
				<h1 class="mb-2 text-7xl font-black tracking-tighter">
					<span class="text-white">About</span>
					<span class="text-gradient mt-2 block">{angkatan.nama}</span>
				</h1>
				<div class="divider-line mx-auto w-32"></div>
			</div>

			<div class="flex items-center justify-center gap-3 text-lg text-gray-400">
				<span class="h-px w-12 bg-gray-600"></span>
				<p class="font-light tracking-widest">
					EST. <span class="font-bold text-white">{angkatan.tahun}</span>
				</p>
				<span class="h-px w-12 bg-gray-600"></span>
			</div>
		</div>

		<!-- Description Card -->
		<div class="fade-in-up delay-2 mb-16">
			<div
				class="hover-lift rounded-2xl border border-gray-800 bg-gradient-to-br from-gray-900/50 to-black/50 p-10 backdrop-blur-sm"
			>
				<p class="text-justify text-lg leading-relaxed text-gray-300">
					{angkatan.deskripsi}
				</p>
			</div>
		</div>

		<!-- Slogan Section -->
		<div class="fade-in-up delay-3 mb-16">
			<div class="relative">
				<div class="absolute -left-4 top-0 font-serif text-6xl text-gray-800">"</div>
				<blockquote class="border-l-4 border-white py-4 pl-8">
					<p class="text-2xl font-light italic leading-relaxed text-white">
						{angkatan.slogan}
					</p>
				</blockquote>
				<div class="absolute -right-4 bottom-0 font-serif text-6xl text-gray-800">"</div>
			</div>
		</div>

		<!-- Image Section -->
		<div class="fade-in-up delay-4">
			<div class="group relative">
				<div
					class="absolute inset-0 rounded-2xl bg-gradient-to-r from-white/20 to-gray-500/20 opacity-0 blur-xl transition-opacity duration-500 group-hover:opacity-100"
				></div>
				<img
					src="/images/galeri/1.png"
					alt="Angkatan {angkatan.nama}"
					class="relative h-96 w-full rounded-2xl border-2 border-gray-800 object-cover shadow-2xl grayscale transition-all duration-700 hover:border-white/30 hover:grayscale-0"
				/>
			</div>
		</div>

		<!-- Stats Section (Optional Enhancement) -->
		<div class="fade-in-up delay-4 mt-16 grid grid-cols-3 gap-6">
			<div
				class="rounded-xl border border-gray-800 bg-black/50 p-6 text-center transition-all duration-300 hover:border-white/30"
			>
				<p class="mb-2 text-4xl font-bold text-white">
					{new Date().getFullYear() - angkatan.tahun}
				</p>
				<p class="text-sm uppercase tracking-wider text-gray-500">Tahun Berdiri</p>
			</div>
			<div
				class="rounded-xl border border-gray-800 bg-black/50 p-6 text-center transition-all duration-300 hover:border-white/30"
			>
				<p class="mb-2 text-4xl font-bold text-white">∞</p>
				<p class="text-sm uppercase tracking-wider text-gray-500">Persaudaraan</p>
			</div>
			<div
				class="rounded-xl border border-gray-800 bg-black/50 p-6 text-center transition-all duration-300 hover:border-white/30"
			>
				<p class="mb-2 text-4xl font-bold text-white">1</p>
				<p class="text-sm uppercase tracking-wider text-gray-500">Keluarga</p>
			</div>
		</div>
	</div>

	<!-- Footer -->
	<footer class="mt-20 text-center">
		<div class="divider-line mx-auto mb-6 w-64"></div>
		<p class="text-sm tracking-wider text-gray-600">
			&copy; {new Date().getFullYear()} ANGKATAN {angkatan.nama.toUpperCase()}
		</p>
		<p class="mt-2 text-xs text-gray-700">ALL RIGHTS RESERVED</p>
	</footer>
</div>

<style>
	@keyframes fadeInUp {
		from {
			opacity: 0;
			transform: translateY(30px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	@keyframes glowPulse {
		0%,
		100% {
			box-shadow: 0 0 20px rgba(255, 255, 255, 0.1);
		}
		50% {
			box-shadow: 0 0 40px rgba(255, 255, 255, 0.2);
		}
	}

	.fade-in-up {
		animation: fadeInUp 0.8s ease-out forwards;
	}

	.delay-1 {
		animation-delay: 0.1s;
		opacity: 0;
	}
	.delay-2 {
		animation-delay: 0.2s;
		opacity: 0;
	}
	.delay-3 {
		animation-delay: 0.3s;
		opacity: 0;
	}
	.delay-4 {
		animation-delay: 0.4s;
		opacity: 0;
	}

	.text-gradient {
		background: linear-gradient(135deg, #ffffff 0%, #a0a0a0 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.border-gradient {
		border-image: linear-gradient(135deg, #ffffff 0%, #666666 100%);
		border-image-slice: 1;
	}

	.hover-lift {
		transition:
			transform 0.4s ease,
			box-shadow 0.4s ease;
	}

	.hover-lift:hover {
		transform: translateY(-10px) scale(1.02);
		animation: glowPulse 2s infinite;
	}

	.divider-line {
		height: 2px;
		background: linear-gradient(90deg, transparent, white, transparent);
		margin: 2rem 0;
	}

	.noise-bg {
		background-image:
			radial-gradient(circle at 20% 50%, rgba(255, 255, 255, 0.03) 0%, transparent 50%),
			radial-gradient(circle at 80% 80%, rgba(255, 255, 255, 0.03) 0%, transparent 50%);
	}
</style>
