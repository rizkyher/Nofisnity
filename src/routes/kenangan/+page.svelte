<script lang="ts">
	import { onMount } from 'svelte';

	let scrollY = 0;
	let activeMemory = null;
	let mouseX = 0;
	let mouseY = 0;

	const memories = [
		{
			id: 1,
			tahun: '2017',
			bulan: 'Juli',
			judul: 'Awal Yang Penuh Harap',
			deskripsi:
				'Langkah pertama kami memasuki gerbang baru. Wajah-wajah asing yang kini menjadi keluarga. Hari itu, takdir mempertemukan kita dalam satu ikatan yang bernama Nofisnity.',
			quote: 'Setiap pertemuan pertama adalah awal dari cerita yang tak terduga',
			icon: 'start',
			gradient: 'from-purple-500/30 via-blue-500/20 to-transparent',
			stats: { anggota: '50+', moment: 'Masa Orientasi' }
		},
		{
			id: 2,
			tahun: '2018',
			bulan: 'Sepanjang Tahun',
			judul: 'Menenun Persahabatan',
			deskripsi:
				'Dari diskusi kelompok hingga larut malam, dari project bersama hingga tertawa tanpa alasan. Kami belajar bahwa persahabatan dibangun dari momen-momen kecil yang konsisten.',
			quote: 'Kebersamaan sejati lahir dari ribuan momen sederhana',
			icon: 'together',
			gradient: 'from-blue-500/30 via-cyan-500/20 to-transparent',
			stats: { anggota: '48', moment: 'Bonding & Growth' }
		},
		{
			id: 3,
			tahun: '2019',
			bulan: 'Semester Ganjil',
			judul: 'Badai Yang Menguatkan',
			deskripsi:
				'Semester tersulit yang pernah kami hadapi. Tugas menumpuk, deadline mengejar, tapi kami saling menopang. Di saat paling sulit, kami menemukan kekuatan sejati persaudaraan.',
			quote: 'Dalam badai terberat, kita temukan siapa yang benar-benar setia',
			icon: 'struggle',
			gradient: 'from-indigo-500/30 via-purple-500/20 to-transparent',
			stats: { anggota: '47', moment: 'Ujian Kebersamaan' }
		},
		{
			id: 4,
			tahun: '2020',
			bulan: 'Maret - Desember',
			judul: 'Terpisah Tapi Tetap Terhubung',
			deskripsi:
				'Pandemi memaksa kami terpisah secara fisik. Layar laptop menjadi jendela tatap muka. Tapi jarak tidak pernah memutus ikatan. Kami prove bahwa persahabatan sejati melampaui ruang dan waktu.',
			quote: 'Jarak adalah ujian, dan kami lulus dengan hati yang tetap bersatu',
			icon: 'adapt',
			gradient: 'from-cyan-500/30 via-teal-500/20 to-transparent',
			stats: { anggota: '47', moment: 'Virtual Solidarity' }
		},
		{
			id: 5,
			tahun: '2021',
			bulan: 'Juni',
			judul: 'Reuni Yang Mengharukan',
			deskripsi:
				'Pertemuan pertama setelah setahun lebih terpisah. Pelukan yang tulus, air mata bahagia, dan tawa lepas. Momen ini mengingatkan kami betapa berharganya kehadiran fisik satu sama lain.',
			quote: 'Bertemu kembali adalah hadiah yang tidak ternilai harganya',
			icon: 'reunion',
			gradient: 'from-pink-500/30 via-rose-500/20 to-transparent',
			stats: { anggota: '46', moment: 'Emotional Reunion' }
		},
		{
			id: 6,
			tahun: '2022',
			bulan: 'Januari - Desember',
			judul: 'Mengejar Mimpi Bersama',
			deskripsi:
				'Tahun dimana kami mulai fokus pada masa depan. Skripsi, magang, job hunting. Setiap challenge kami hadapi dengan saling support. Kami bukan hanya teman, tapi tim yang solid.',
			quote: 'Mimpi yang dikejar bersama terasa lebih mudah diraih',
			icon: 'dream',
			gradient: 'from-violet-500/30 via-purple-500/20 to-transparent',
			stats: { anggota: '46', moment: 'Final Push' }
		},
		{
			id: 7,
			tahun: '2023',
			bulan: 'April',
			judul: 'Wisuda: Puncak Perjuangan',
			deskripsi:
				'Hari yang kami nanti selama bertahun-tahun akhirnya tiba. Toga hitam, senyum bangga, air mata haru. Kami bukan lagi mahasiswa, tapi sarjana yang siap menghadapi dunia. Bersama, kami berhasil.',
			quote: 'Kesuksesan terasa sempurna ketika dirayakan bersama keluarga',
			icon: 'achieve',
			gradient: 'from-amber-500/30 via-yellow-500/20 to-transparent',
			stats: { anggota: '45', moment: 'Graduation Day' },
			highlight: true
		},
		{
			id: 8,
			tahun: '2023',
			bulan: 'Mei - Desember',
			judul: 'Transisi Ke Dunia Nyata',
			deskripsi:
				'Dari mahasiswa menjadi profesional. Setiap orang mulai menjalani jalan hidupnya. Tapi kami tetap terhubung, saling berbagi cerita, saling mendukung di chapter baru kehidupan.',
			quote: 'Jalan kita mungkin berbeda, tapi tujuannya sama: kesuksesan bersama',
			icon: 'path',
			gradient: 'from-emerald-500/30 via-green-500/20 to-transparent',
			stats: { anggota: '45', moment: 'New Beginnings' }
		},
		{
			id: 9,
			tahun: '2024',
			bulan: 'Sepanjang Tahun',
			judul: 'Membangun Legacy',
			deskripsi:
				'Setahun setelah wisuda, kami sudah di berbagai tempat. Ada yang jadi karyawan, entrepreneur, melanjutkan S2. Tapi kami masih rutin kumpul, masih saling peduli. Nofisnity bukan hanya kenangan, tapi legacy.',
			quote: 'Legacy bukan tentang apa yang kita tinggalkan, tapi siapa yang tetap bersama',
			icon: 'legacy',
			gradient: 'from-blue-500/30 via-indigo-500/20 to-transparent',
			stats: { anggota: '45', moment: 'Growing Together' }
		},
		{
			id: 10,
			tahun: '2025',
			bulan: 'Dan Seterusnya',
			judul: 'Kisah Yang Terus Berjalan',
			deskripsi:
				'Ini bukan akhir, tapi chapter baru. Kami masih menulis cerita, masih menciptakan kenangan. 5 tahun, 10 tahun, 20 tahun ke depan, Nofisnity akan tetap jadi rumah bagi kami semua.',
			quote: 'Masa depan adalah kanvas kosong, dan kita akan melukisnya bersama',
			icon: 'future',
			gradient: 'from-purple-500/30 via-pink-500/20 to-transparent',
			stats: { anggota: '45', moment: 'Forever & Always' }
		}
	];

	const milestones = [
		{ tahun: '2017', label: 'Awal', count: '1' },
		{ tahun: '2023', label: 'Wisuda', count: '45' },
		{ tahun: '∞', label: 'Selamanya', count: '∞' }
	];

	const values = [
		{
			title: 'Loyalitas',
			desc: 'Setia dalam suka dan duka',
			icon: 'shield'
		},
		{
			title: 'Solidaritas',
			desc: 'Bersatu dalam perbedaan',
			icon: 'hands'
		},
		{
			title: 'Integritas',
			desc: 'Jujur dalam setiap tindakan',
			icon: 'star'
		}
	];

	function getIcon(iconName: string): string {
		const icons: Record<string, string> = {
			start: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.915c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.197-1.538-1.118l1.518-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.784-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z" />`,
			together: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z" />`,
			struggle: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M13 10V3L4 14h7v7l9-11h-7z" />`,
			adapt: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />`,
			reunion: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />`,
			dream: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z" />`,
			achieve: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z" />`,
			path: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7" />`,
			legacy: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4" />`,
			future: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6" />`,
			shield: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />`,
			hands: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11" />`,
			star: `<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.915c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.197-1.538-1.118l1.518-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.784-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z" />`
		};
		return icons[iconName] || icons.start;
	}

	onMount(() => {
		const observer = new IntersectionObserver(
			(entries) => {
				entries.forEach((entry) => {
					if (entry.isIntersecting) {
						entry.target.classList.add('visible');
					}
				});
			},
			{ threshold: 0.1 }
		);

		document.querySelectorAll('.fade-in-observe').forEach((el) => {
			observer.observe(el);
		});

		const handleMouseMove = (e: MouseEvent) => {
			mouseX = e.clientX;
			mouseY = e.clientY;
		};

		window.addEventListener('mousemove', handleMouseMove);

		return () => {
			observer.disconnect();
			window.removeEventListener('mousemove', handleMouseMove);
		};
	});
</script>

<svelte:window bind:scrollY />

<svelte:head>
	<title>Kenangan - Nofisnity</title>
	<meta name="description" content="Perjalanan kenangan Nofisnity dari 2017 hingga selamanya" />
</svelte:head>

<div class="min-h-screen overflow-hidden bg-black text-white">
	<!-- Ultra Hero Section -->
	<section
		class="relative flex min-h-screen items-center justify-center px-4 py-20 sm:px-6 sm:py-32"
	>
		<!-- Animated Complex Background -->
		<div class="absolute inset-0">
			<div class="absolute inset-0 bg-gradient-to-b from-black via-gray-900/30 to-black"></div>
			<div
				class="absolute inset-0 bg-[radial-gradient(ellipse_at_top,rgba(255,255,255,0.05),transparent_50%)]"
			></div>
			<div
				class="absolute inset-0 bg-[radial-gradient(ellipse_at_bottom,rgba(255,255,255,0.03),transparent_50%)]"
			></div>

			<!-- Grid Pattern -->
			<div
				class="absolute inset-0 bg-[linear-gradient(rgba(255,255,255,0.02)_1px,transparent_1px),linear-gradient(90deg,rgba(255,255,255,0.02)_1px,transparent_1px)] bg-[size:50px_50px] [mask-image:radial-gradient(ellipse_at_center,black,transparent_70%)] sm:bg-[size:100px_100px]"
			></div>
		</div>

		<!-- Floating Orbs -->
		<div class="pointer-events-none absolute inset-0 overflow-hidden">
			<div
				class="absolute left-[5%] top-[15%] h-[200px] w-[200px] rounded-full bg-white/5 blur-[80px] sm:h-[400px] sm:w-[400px] sm:blur-[100px]"
				style="animation: float-rotate 15s ease-in-out infinite;"
			></div>
			<div
				class="absolute right-[10%] top-[50%] h-[250px] w-[250px] rounded-full bg-white/5 blur-[100px] sm:h-[500px] sm:w-[500px] sm:blur-[120px]"
				style="animation: float-rotate 20s ease-in-out infinite 5s;"
			></div>
			<div
				class="absolute bottom-[10%] left-[20%] h-[180px] w-[180px] rounded-full bg-white/5 blur-[80px] sm:h-[350px] sm:w-[350px] sm:blur-[100px]"
				style="animation: float-rotate 18s ease-in-out infinite 10s;"
			></div>
		</div>

		<div class="relative z-10 max-w-6xl text-center">
			<!-- Premium Badge -->
			<div class="fade-in-observe mb-6 inline-block sm:mb-10">
				<div
					class="group relative overflow-hidden rounded-full border border-white/30 bg-gradient-to-r from-white/10 to-white/5 px-4 py-2 backdrop-blur-2xl transition-all duration-700 hover:border-white/50 hover:shadow-[0_0_30px_rgba(255,255,255,0.2)] sm:px-8 sm:py-3"
				>
					<div class="shimmer-effect absolute inset-0"></div>
					<div class="relative flex items-center gap-2 sm:gap-3">
						<div class="h-1.5 w-1.5 animate-pulse rounded-full bg-white sm:h-2 sm:w-2"></div>
						<span
							class="text-[0.6rem] font-bold tracking-[0.2em] text-white sm:text-sm sm:tracking-[0.3em]"
							>NOFISNITY CHRONICLES</span
						>
						<div class="h-1.5 w-1.5 animate-pulse rounded-full bg-white sm:h-2 sm:w-2"></div>
					</div>
				</div>
			</div>

			<!-- Epic Title -->
			<h1 class="fade-in-observe mb-6 leading-[0.9] sm:mb-8">
				<span class="block text-4xl font-black text-white/30 sm:text-7xl md:text-8xl">MEMORIES</span
				>
				<span class="text-gradient glow-text block text-5xl font-black sm:text-8xl md:text-[10rem]"
					>KENANGAN</span
				>
				<span class="block text-3xl font-black text-white sm:text-6xl md:text-7xl">YANG ABADI</span>
			</h1>

			<p
				class="fade-in-observe mx-auto mb-10 max-w-3xl px-4 text-base leading-relaxed text-gray-300 sm:mb-16 sm:text-xl md:text-2xl"
			>
				Dari awal perjalanan hingga puncak keberhasilan, setiap detik adalah bagian dari cerita yang
				tak akan pernah terlupakan.
				<span class="font-bold text-white">Ini adalah legacy kami.</span>
			</p>

			<!-- Stats Cards -->
			<div
				class="fade-in-observe mx-auto mb-10 grid max-w-3xl grid-cols-3 gap-3 px-4 sm:mb-16 sm:gap-6"
			>
				{#each milestones as milestone}
					<div
						class="group relative overflow-hidden rounded-xl border border-white/10 bg-gradient-to-br from-white/5 to-transparent p-3 backdrop-blur-xl transition-all duration-700 hover:scale-105 hover:border-white/30 sm:rounded-2xl sm:p-6"
					>
						<div
							class="shimmer-effect absolute inset-0 opacity-0 transition-opacity duration-700 group-hover:opacity-100"
						></div>
						<div class="relative">
							<p class="mb-1 text-2xl font-black text-white sm:mb-2 sm:text-4xl">
								{milestone.count}
							</p>
							<p class="text-[0.6rem] uppercase tracking-wider text-gray-400 sm:text-xs">
								{milestone.label}
							</p>
							<p class="text-sm font-bold text-white/50 sm:text-lg">{milestone.tahun}</p>
						</div>
					</div>
				{/each}
			</div>

			<!-- Scroll Indicator -->
			<div class="fade-in-observe hidden sm:block">
				<div class="inline-flex flex-col items-center gap-4">
					<span class="text-xs font-bold tracking-[0.3em] text-gray-500">SCROLL TO JOURNEY</span>
					<div class="relative h-20 w-[2px]">
						<div
							class="absolute inset-0 animate-pulse bg-gradient-to-b from-transparent via-white to-transparent"
						></div>
						<div class="absolute top-0 h-4 w-[2px] animate-bounce bg-white"></div>
					</div>
				</div>
			</div>
		</div>
	</section>

	<!-- Values Section -->
	<section class="relative px-4 py-16 sm:px-6 sm:py-24">
		<div class="container mx-auto max-w-6xl">
			<div class="fade-in-observe mb-10 text-center sm:mb-16">
				<h2 class="mb-3 text-3xl font-black text-white sm:mb-4 sm:text-5xl">
					Nilai Yang Kami Junjung
				</h2>
				<div
					class="mx-auto h-1 w-20 rounded-full bg-gradient-to-r from-transparent via-white to-transparent sm:w-32"
				></div>
			</div>

			<div class="grid grid-cols-1 gap-4 sm:gap-8 md:grid-cols-3">
				{#each values as value, i}
					<div
						class="fade-in-observe group relative overflow-hidden rounded-2xl border border-white/10 bg-gradient-to-br from-white/5 to-transparent p-6 backdrop-blur-xl transition-all duration-700 hover:scale-105 hover:border-white/30 hover:shadow-2xl sm:rounded-3xl sm:p-10"
						style="animation-delay: {i * 200}ms;"
					>
						<div
							class="shimmer-effect absolute inset-0 opacity-0 transition-opacity duration-700 group-hover:opacity-100"
						></div>

						<div class="relative z-20 text-center">
							<div
								class="mb-4 inline-flex h-16 w-16 items-center justify-center rounded-xl bg-white/10 transition-all duration-700 group-hover:scale-110 group-hover:bg-white/20 sm:mb-6 sm:h-20 sm:w-20 sm:rounded-2xl"
							>
								<svg
									class="h-8 w-8 text-white sm:h-10 sm:w-10"
									fill="none"
									viewBox="0 0 24 24"
									stroke="currentColor"
									stroke-width="1.5"
								>
									{@html getIcon(value.icon)}
								</svg>
							</div>
							<h3 class="mb-2 text-xl font-black text-white sm:mb-3 sm:text-2xl">{value.title}</h3>
							<p class="text-sm text-gray-400 sm:text-base">{value.desc}</p>
						</div>
					</div>
				{/each}
			</div>
		</div>
	</section>

	<!-- Epic Timeline Section -->
	<section class="relative px-4 py-16 sm:px-6 sm:py-32">
		<div class="container mx-auto max-w-7xl">
			<!-- Section Header -->
			<div class="fade-in-observe mb-16 text-center sm:mb-32">
				<h2 class="glow-text mb-4 text-4xl font-black text-white sm:mb-6 sm:text-6xl md:text-7xl">
					Timeline Perjalanan
				</h2>
				<p class="mx-auto max-w-2xl px-4 text-base text-gray-400 sm:text-xl">
					Dari 2017 hingga selamanya, setiap tahun adalah chapter berharga dalam buku kehidupan kami
				</p>
				<div
					class="mx-auto mt-4 h-1 w-32 rounded-full bg-gradient-to-r from-transparent via-white to-transparent sm:mt-8 sm:w-48"
				></div>
			</div>

			<!-- Timeline -->
			<div class="relative">
				<!-- Vertical Line - Desktop Only -->
				<div
					class="absolute bottom-0 left-1/2 top-0 hidden w-[3px] -translate-x-1/2 bg-gradient-to-b from-transparent via-white/50 to-transparent lg:block"
				></div>

				{#each memories as memory, i}
					<div
						class="fade-in-observe relative mb-12 last:mb-0 sm:mb-32"
						style="animation-delay: {i * 100}ms;"
					>
						<div class="grid grid-cols-1 items-center gap-6 sm:gap-12 lg:grid-cols-2">
							{#if i % 2 === 0}
								<!-- Left Content -->
								<div class="order-2 lg:order-1 lg:text-right">
									<div class="inline-block w-full lg:w-auto">
										<div
											class="card-3d group relative overflow-hidden rounded-2xl border bg-gradient-to-br from-white/10 to-transparent p-5 backdrop-blur-2xl transition-all duration-700 sm:rounded-3xl sm:p-8 {memory.highlight
												? 'highlight-card border-white/50'
												: 'border-white/10 hover:border-white/30'}"
										>
											<!-- Shimmer Effect -->
											<div
												class="shimmer-effect absolute inset-0 opacity-0 transition-opacity duration-700 group-hover:opacity-100"
											></div>

											<!-- Gradient Overlay -->
											<div
												class="absolute inset-0 rounded-2xl bg-gradient-to-br sm:rounded-3xl {memory.gradient} pointer-events-none opacity-0 transition-all duration-700 group-hover:opacity-100"
											></div>

											<div class="relative z-20">
												<!-- Date Badge -->
												<div
													class="mb-4 inline-flex items-center gap-2 rounded-xl border border-white/20 bg-white/10 px-4 py-2 backdrop-blur-xl sm:mb-6 sm:gap-4 sm:rounded-2xl sm:px-6 sm:py-3"
												>
													<svg
														class="h-5 w-5 text-white transition-all duration-700 group-hover:rotate-[360deg] sm:h-6 sm:w-6"
														fill="none"
														viewBox="0 0 24 24"
														stroke="currentColor"
														stroke-width="2"
													>
														{@html getIcon(memory.icon)}
													</svg>
													<div class="text-left">
														<p class="text-xs font-bold tracking-wider text-gray-300 sm:text-sm">
															{memory.bulan}
														</p>
														<p class="text-xl font-black text-white sm:text-2xl">{memory.tahun}</p>
													</div>
												</div>

												<h3
													class="mb-3 text-2xl font-black text-white transition-all duration-700 group-hover:tracking-wide sm:mb-5 sm:text-4xl"
												>
													{memory.judul}
												</h3>
												<p class="mb-4 text-sm leading-relaxed text-gray-300 sm:mb-6 sm:text-lg">
													{memory.deskripsi}
												</p>

												<!-- Quote -->
												<blockquote
													class="relative border-l-4 border-white/50 pl-4 text-sm italic text-gray-400 sm:pl-6 sm:text-base"
												>
													<span class="absolute -left-2 -top-2 text-2xl text-white/20 sm:text-4xl"
														>"</span
													>
													{memory.quote}
													<span
														class="absolute -bottom-4 -right-2 text-2xl text-white/20 sm:-bottom-6 sm:text-4xl"
														>"</span
													>
												</blockquote>

												<!-- Stats -->
												<div class="mt-6 flex gap-3 text-xs sm:mt-8 sm:gap-6 sm:text-sm">
													<div
														class="rounded-lg bg-white/5 px-3 py-1.5 sm:rounded-xl sm:px-4 sm:py-2"
													>
														<span class="block text-xs text-gray-500">Anggota</span>
														<span class="block font-bold text-white">{memory.stats.anggota}</span>
													</div>
													<div
														class="rounded-lg bg-white/5 px-3 py-1.5 sm:rounded-xl sm:px-4 sm:py-2"
													>
														<span class="block text-xs text-gray-500">Momen</span>
														<span class="block font-bold text-white">{memory.stats.moment}</span>
													</div>
												</div>
											</div>
										</div>
									</div>
								</div>

								<!-- Center Dot -->
								<div
									class="absolute left-1/2 top-1/2 order-1 hidden -translate-x-1/2 -translate-y-1/2 lg:order-2 lg:block"
								>
									<div class="relative">
										<div
											class="timeline-dot h-6 w-6 rounded-full border-4 border-white bg-black shadow-[0_0_20px_rgba(255,255,255,0.5)] sm:h-8 sm:w-8"
										></div>
										<div
											class="absolute inset-0 animate-ping rounded-full bg-white opacity-20"
										></div>
										{#if memory.highlight}
											<div
												class="absolute -inset-4 animate-pulse rounded-full border-2 border-white/30"
											></div>
										{/if}
									</div>
								</div>

								<!-- Right Empty -->
								<div class="order-1 lg:order-3"></div>
							{:else}
								<!-- Left Empty -->
								<div class="order-2 lg:order-1"></div>

								<!-- Center Dot -->
								<div
									class="absolute left-1/2 top-1/2 order-1 hidden -translate-x-1/2 -translate-y-1/2 lg:order-2 lg:block"
								>
									<div class="relative">
										<div
											class="timeline-dot h-6 w-6 rounded-full border-4 border-white bg-black shadow-[0_0_20px_rgba(255,255,255,0.5)] sm:h-8 sm:w-8"
										></div>
										<div
											class="absolute inset-0 animate-ping rounded-full bg-white opacity-20"
										></div>
										{#if memory.highlight}
											<div
												class="absolute -inset-4 animate-pulse rounded-full border-2 border-white/30"
											></div>
										{/if}
									</div>
								</div>

								<!-- Right Content -->
								<div class="order-2 lg:order-3 lg:text-left">
									<div class="inline-block w-full lg:w-auto">
										<div
											class="card-3d group relative overflow-hidden rounded-2xl border bg-gradient-to-br from-white/10 to-transparent p-5 backdrop-blur-2xl transition-all duration-700 sm:rounded-3xl sm:p-8 {memory.highlight
												? 'highlight-card border-white/50'
												: 'border-white/10 hover:border-white/30'}"
										>
											<!-- Shimmer Effect -->
											<div
												class="shimmer-effect absolute inset-0 opacity-0 transition-opacity duration-700 group-hover:opacity-100"
											></div>

											<!-- Gradient Overlay -->
											<div
												class="absolute inset-0 rounded-2xl bg-gradient-to-br sm:rounded-3xl {memory.gradient} pointer-events-none opacity-0 transition-all duration-700 group-hover:opacity-100"
											></div>

											<div class="relative z-20">
												<!-- Date Badge -->
												<div
													class="mb-4 inline-flex items-center gap-2 rounded-xl border border-white/20 bg-white/10 px-4 py-2 backdrop-blur-xl sm:mb-6 sm:gap-4 sm:rounded-2xl sm:px-6 sm:py-3"
												>
													<svg
														class="h-5 w-5 text-white transition-all duration-700 group-hover:rotate-[360deg] sm:h-6 sm:w-6"
														fill="none"
														viewBox="0 0 24 24"
														stroke="currentColor"
														stroke-width="2"
													>
														{@html getIcon(memory.icon)}
													</svg>
													<div class="text-left">
														<p class="text-xs font-bold tracking-wider text-gray-300 sm:text-sm">
															{memory.bulan}
														</p>
														<p class="text-xl font-black text-white sm:text-2xl">{memory.tahun}</p>
													</div>
												</div>

												<h3
													class="mb-3 text-2xl font-black text-white transition-all duration-700 group-hover:tracking-wide sm:mb-5 sm:text-4xl"
												>
													{memory.judul}
												</h3>
												<p class="mb-4 text-sm leading-relaxed text-gray-300 sm:mb-6 sm:text-lg">
													{memory.deskripsi}
												</p>

												<!-- Quote -->
												<blockquote
													class="relative border-l-4 border-white/50 pl-4 text-sm italic text-gray-400 sm:pl-6 sm:text-base"
												>
													<span class="absolute -left-2 -top-2 text-2xl text-white/20 sm:text-4xl"
														>"</span
													>
													{memory.quote}
													<span
														class="absolute -bottom-4 -right-2 text-2xl text-white/20 sm:-bottom-6 sm:text-4xl"
														>"</span
													>
												</blockquote>

												<!-- Stats -->
												<div class="mt-6 flex gap-3 text-xs sm:mt-8 sm:gap-6 sm:text-sm">
													<div
														class="rounded-lg bg-white/5 px-3 py-1.5 sm:rounded-xl sm:px-4 sm:py-2"
													>
														<span class="block text-xs text-gray-500">Anggota</span>
														<span class="block font-bold text-white">{memory.stats.anggota}</span>
													</div>
													<div
														class="rounded-lg bg-white/5 px-3 py-1.5 sm:rounded-xl sm:px-4 sm:py-2"
													>
														<span class="block text-xs text-gray-500">Momen</span>
														<span class="block font-bold text-white">{memory.stats.moment}</span>
													</div>
												</div>
											</div>
										</div>
									</div>
								</div>
							{/if}
						</div>
					</div>
				{/each}
			</div>
		</div>
	</section>

	<!-- Epic Closing Section -->
	<section class="relative px-4 py-16 sm:px-6 sm:py-32">
		<div class="container mx-auto max-w-5xl">
			<div
				class="fade-in-observe relative overflow-hidden rounded-2xl border border-white/20 bg-gradient-to-br from-white/10 via-white/5 to-transparent p-8 backdrop-blur-2xl sm:rounded-[3rem] sm:p-16 md:p-24"
			>
				<!-- Shimmer Effect -->
				<div class="shimmer-effect absolute inset-0"></div>

				<!-- Floating Particles -->
				<div class="pointer-events-none absolute inset-0 overflow-hidden">
					<div
						class="absolute left-[10%] top-[20%] h-20 w-20 animate-pulse rounded-full bg-white/5 blur-2xl sm:h-32 sm:w-32"
					></div>
					<div
						class="absolute right-[15%] top-[60%] h-24 w-24 animate-pulse rounded-full bg-white/5 blur-3xl sm:h-40 sm:w-40"
						style="animation-delay: 1s;"
					></div>
				</div>

				<div class="relative z-20 text-center">
					<!-- Icon -->
					<div
						class="mb-6 inline-flex h-16 w-16 items-center justify-center rounded-2xl bg-gradient-to-br from-white/20 to-white/5 backdrop-blur-xl sm:mb-10 sm:h-24 sm:w-24 sm:rounded-3xl"
					>
						<svg
							class="h-8 w-8 text-white sm:h-12 sm:w-12"
							fill="none"
							viewBox="0 0 24 24"
							stroke="currentColor"
							stroke-width="1.5"
						>
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"
							/>
						</svg>
					</div>

					<h2 class="glow-text mb-6 text-3xl font-black text-white sm:mb-8 sm:text-5xl md:text-6xl">
						Kisah Yang Tak Akan Berakhir
					</h2>

					<p class="mb-4 px-4 text-lg leading-relaxed text-gray-300 sm:mb-6 sm:text-2xl">
						Setiap kenangan adalah <span class="font-bold text-white">bukti nyata</span> dari ikatan
						yang kuat.
					</p>

					<p class="mb-8 px-4 text-base leading-relaxed text-gray-400 sm:mb-12 sm:text-xl">
						Dari ruang kelas hingga panggung wisuda, dari tangis hingga tawa, dari mimpi hingga
						kenyataan.
						<span class="mt-4 block font-bold text-white"
							>Ini adalah legacy Nofisnity yang akan terus hidup.</span
						>
					</p>

					<!-- Stats -->
					<div class="mb-8 grid grid-cols-3 gap-3 sm:mb-12 sm:gap-6">
						<div
							class="rounded-xl border border-white/10 bg-white/5 p-4 backdrop-blur-xl sm:rounded-2xl sm:p-6"
						>
							<p class="text-2xl font-black text-white sm:text-4xl">8+</p>
							<p class="text-xs text-gray-400 sm:text-sm">Tahun Perjalanan</p>
						</div>
						<div
							class="rounded-xl border border-white/10 bg-white/5 p-4 backdrop-blur-xl sm:rounded-2xl sm:p-6"
						>
							<p class="text-2xl font-black text-white sm:text-4xl">∞</p>
							<p class="text-xs text-gray-400 sm:text-sm">Kenangan Tercipta</p>
						</div>
						<div
							class="rounded-xl border border-white/10 bg-white/5 p-4 backdrop-blur-xl sm:rounded-2xl sm:p-6"
						>
							<p class="text-2xl font-black text-white sm:text-4xl">1</p>
							<p class="text-xs text-gray-400 sm:text-sm">Keluarga Selamanya</p>
						</div>
					</div>

					<!-- Final Message -->
					<div
						class="inline-flex items-center gap-2 rounded-full border border-white/30 bg-white/10 px-4 py-2 backdrop-blur-xl sm:gap-3 sm:px-8 sm:py-4"
					>
						<div class="h-2 w-2 animate-pulse rounded-full bg-white sm:h-3 sm:w-3"></div>
						<span
							class="text-[0.6rem] font-bold tracking-[0.2em] text-white sm:text-sm sm:tracking-[0.3em]"
							>NOFISNITY 2017 - FOREVER</span
						>
						<div class="h-2 w-2 animate-pulse rounded-full bg-white sm:h-3 sm:w-3"></div>
					</div>
				</div>
			</div>
		</div>
	</section>

	<!-- Footer Quote -->
	<section class="relative px-4 py-12 text-center sm:px-6 sm:py-16">
		<div class="fade-in-observe">
			<p class="text-base italic text-gray-500 sm:text-xl">
				"Tak mengeluh ketika jatuh, tetap tangguh ketika rapuh"
			</p>
			<p class="mt-3 text-xs tracking-wider text-gray-700 sm:mt-4 sm:text-sm">— Nofisnity</p>
		</div>
	</section>
</div>

<style>
	@keyframes fadeInUp {
		from {
			opacity: 0;
			transform: translateY(60px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	@keyframes fadeInScale {
		from {
			opacity: 0;
			transform: scale(0.8) rotateY(20deg);
		}
		to {
			opacity: 1;
			transform: scale(1) rotateY(0deg);
		}
	}

	@keyframes floatSlow {
		0%,
		100% {
			transform: translateY(0px) rotate(0deg);
		}
		50% {
			transform: translateY(-30px) rotate(5deg);
		}
	}

	@keyframes pulse-glow {
		0%,
		100% {
			box-shadow:
				0 0 20px rgba(255, 255, 255, 0.1),
				0 0 40px rgba(255, 255, 255, 0.05);
		}
		50% {
			box-shadow:
				0 0 40px rgba(255, 255, 255, 0.2),
				0 0 80px rgba(255, 255, 255, 0.1);
		}
	}

	@keyframes shimmer {
		0% {
			transform: translateX(-100%) translateY(-100%) rotate(45deg);
		}
		100% {
			transform: translateX(100%) translateY(100%) rotate(45deg);
		}
	}

	.fade-in-observe {
		opacity: 0;
	}

	.fade-in-observe.visible {
		animation: fadeInUp 1.2s cubic-bezier(0.16, 1, 0.3, 1) forwards;
	}

	.text-gradient {
		background: linear-gradient(135deg, #ffffff 0%, #666666 50%, #ffffff 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
		background-size: 200% 200%;
		animation: gradient-shift 4s ease infinite;
	}

	@keyframes gradient-shift {
		0%,
		100% {
			background-position: 0% 50%;
		}
		50% {
			background-position: 100% 50%;
		}
	}

	.glow-text {
		text-shadow:
			0 0 30px rgba(255, 255, 255, 0.4),
			0 0 60px rgba(255, 255, 255, 0.2);
	}

	.card-3d {
		transform-style: preserve-3d;
		transition: transform 0.8s cubic-bezier(0.16, 1, 0.3, 1);
	}

	@media (hover: hover) {
		.card-3d:hover {
			transform: translateY(-10px) rotateX(5deg) rotateY(5deg) scale(1.02);
			animation: pulse-glow 2s ease-in-out infinite;
		}
	}

	.shimmer-effect::before {
		content: '';
		position: absolute;
		inset: 0;
		background: linear-gradient(
			135deg,
			transparent 30%,
			rgba(255, 255, 255, 0.1) 50%,
			transparent 70%
		);
		animation: shimmer 3s infinite;
		pointer-events: none;
		z-index: 1;
	}

	.timeline-dot {
		animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
	}

	@keyframes pulse {
		0%,
		100% {
			opacity: 1;
		}
		50% {
			opacity: 0.5;
		}
	}

	.parallax-layer {
		transition: transform 0.3s ease-out;
	}

	@keyframes float-rotate {
		0%,
		100% {
			transform: translateY(0) rotate(0deg);
		}
		33% {
			transform: translateY(-20px) rotate(5deg);
		}
		66% {
			transform: translateY(-10px) rotate(-5deg);
		}
	}

	.highlight-card {
		position: relative;
		box-shadow:
			0 0 60px rgba(255, 255, 255, 0.3),
			0 0 100px rgba(255, 255, 255, 0.1);
	}

	.highlight-card::after {
		content: '';
		position: absolute;
		inset: -3px;
		background: linear-gradient(45deg, #ffffff, #666666, #ffffff);
		border-radius: inherit;
		z-index: -1;
		opacity: 0.3;
		animation: rotate-border 4s linear infinite;
		pointer-events: none;
	}

	@keyframes rotate-border {
		0% {
			transform: rotate(0deg);
		}
		100% {
			transform: rotate(360deg);
		}
	}
</style>
