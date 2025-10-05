<script lang="ts">
	import { fly, fade, scale } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';
	import { onMount } from 'svelte';

	// Data anggota lengkap - nanti bisa dari API
	const membersData: Record<string, any> = {
		'Hendri-Irshan': {
			nama: 'Hendri Irshan',
			peran: 'Ketua Angkatan',
			foto: '/images/anggota/1.jpeg',
			angkatan: 'Sgenofis',
			status: 'Active',
			bio: 'Pemimpin yang visioner dengan dedikasi tinggi untuk kemajuan Nofisnity',
			email: 'hendri@nofisnity.com',
			phone: '+62 812-3456-7890',
			instagram: '@hendri_irshan',
			lokasi: 'Jakarta, Indonesia',
			bergabung: '10 Oktober 2017',
			hobi: ['Fotografi', 'Traveling', 'Coding'],
			quotes: '"Bersama kita kuat, bersama kita abadi"',
			progressTimeline: [
				{
					id: '1',
					tanggal: '2024-10-01',
					judul: 'Mengembangkan Website Nofisnity',
					deskripsi:
						'Sedang fokus membangun platform digital untuk menghubungkan semua anggota dengan fitur-fitur modern',
					foto: 'https://images.unsplash.com/photo-1498050108023-c5249f4df085?w=800',
					status: 'ongoing',
					tags: ['Development', 'Web']
				},
				{
					id: '2',
					tanggal: '2024-08-15',
					judul: 'Menyelesaikan Studi S1 Informatika',
					deskripsi: 'Lulus dengan predikat cum laude dari Universitas Indonesia',
					foto: 'https://images.unsplash.com/photo-1523050854058-8df90110c9f1?w=800',
					status: 'completed',
					tags: ['Education', 'Achievement']
				},
				{
					id: '3',
					tanggal: '2024-06-20',
					judul: 'Memimpin Event Reuni Tahunan',
					deskripsi: 'Mengorganisir acara reuni yang dihadiri 150+ anggota Nofisnity',
					foto: 'https://images.unsplash.com/photo-1511578314322-379afb476865?w=800',
					status: 'completed',
					tags: ['Event', 'Leadership']
				}
			]
		},
		'dzikri-nahrul': {
			nama: 'Dzikri Nahrul',
			peran: 'Wakil Ketua',
			foto: '/images/anggota/1.jpeg',
			angkatan: 'Sgenofis',
			status: 'Active',
			bio: 'Kolaborator handal yang selalu siap membantu',
			email: 'dzikri@nofisnity.com',
			phone: '+62 813-4567-8901',
			instagram: '@dzikrihayat',
			lokasi: 'Bandung, Indonesia',
			bergabung: '10 Oktober 2017',
			hobi: ['Music', 'Gaming', 'Sports'],
			quotes: '"Persaudaraan adalah harta yang tak ternilai"',
			progressTimeline: []
		}
	};

	let memberId = '';
	let member: any = null;
	let mounted = false;
	let isEditing = false;
	let isOwner = true;
	let showAddProgress = false;
	let editingProgressId: string | null = null;

	let editData = {
		bio: '',
		email: '',
		phone: '',
		instagram: '',
		lokasi: '',
		hobi: [] as string[],
		quotes: ''
	};

	let progressForm = {
		id: '',
		tanggal: '',
		judul: '',
		deskripsi: '',
		foto: '',
		status: 'ongoing',
		tags: [] as string[]
	};

	let newTag = '';

	onMount(() => {
		mounted = true;
		memberId = window.location.pathname.split('/').pop() || '';
		member = membersData[memberId];

		if (member) {
			editData = {
				bio: member.bio,
				email: member.email,
				phone: member.phone,
				instagram: member.instagram,
				lokasi: member.lokasi,
				hobi: [...member.hobi],
				quotes: member.quotes
			};
		}
	});

	function toggleEdit() {
		isEditing = !isEditing;
	}

	function saveProfile() {
		member = {
			...member,
			...editData
		};
		isEditing = false;
		alert('Profil berhasil diperbarui!');
	}

	function cancelEdit() {
		editData = {
			bio: member.bio,
			email: member.email,
			phone: member.phone,
			instagram: member.instagram,
			lokasi: member.lokasi,
			hobi: [...member.hobi],
			quotes: member.quotes
		};
		isEditing = false;
	}

	function toggleAddProgress() {
		showAddProgress = !showAddProgress;
		if (showAddProgress) {
			resetProgressForm();
		}
	}

	function resetProgressForm() {
		progressForm = {
			id: Date.now().toString(),
			tanggal: new Date().toISOString().split('T')[0],
			judul: '',
			deskripsi: '',
			foto: '',
			status: 'ongoing',
			tags: []
		};
		newTag = '';
		editingProgressId = null;
	}

	function editProgress(progress: any) {
		progressForm = {
			id: progress.id,
			tanggal: progress.tanggal,
			judul: progress.judul,
			deskripsi: progress.deskripsi,
			foto: progress.foto,
			status: progress.status,
			tags: [...progress.tags]
		};
		editingProgressId = progress.id;
		showAddProgress = true;
	}

	function saveProgress() {
		if (!progressForm.judul || !progressForm.deskripsi) {
			alert('Judul dan deskripsi harus diisi!');
			return;
		}

		if (!member.progressTimeline) {
			member.progressTimeline = [];
		}

		if (editingProgressId) {
			const index = member.progressTimeline.findIndex((p: any) => p.id === editingProgressId);
			if (index !== -1) {
				member.progressTimeline[index] = { ...progressForm };
			}
		} else {
			member.progressTimeline = [{ ...progressForm }, ...member.progressTimeline];
		}

		member.progressTimeline.sort(
			(a: any, b: any) => new Date(b.tanggal).getTime() - new Date(a.tanggal).getTime()
		);

		showAddProgress = false;
		resetProgressForm();
		alert(editingProgressId ? 'Progress berhasil diperbarui!' : 'Progress berhasil ditambahkan!');
	}

	function deleteProgress(id: string) {
		if (confirm('Yakin ingin menghapus progress ini?')) {
			member.progressTimeline = member.progressTimeline.filter((p: any) => p.id !== id);
			alert('Progress berhasil dihapus!');
		}
	}

	function addTag() {
		if (newTag && !progressForm.tags.includes(newTag)) {
			progressForm.tags = [...progressForm.tags, newTag];
			newTag = '';
		}
	}

	function removeTag(tag: string) {
		progressForm.tags = progressForm.tags.filter((t) => t !== tag);
	}

	function handleImageUpload(event: Event) {
		const input = event.target as HTMLInputElement;
		const file = input.files?.[0];
		if (file) {
			const reader = new FileReader();
			reader.onload = (e) => {
				progressForm.foto = e.target?.result as string;
			};
			reader.readAsDataURL(file);
		}
	}

	function formatDate(dateStr: string) {
		const date = new Date(dateStr);
		const options: Intl.DateTimeFormatOptions = {
			year: 'numeric',
			month: 'long',
			day: 'numeric'
		};
		return date.toLocaleDateString('id-ID', options);
	}
</script>

<svelte:head>
	<title>{member?.nama || 'Anggota'} - Nofisnity</title>
	<meta name="description" content="Profil {member?.nama || 'anggota'} Nofisnity" />
</svelte:head>

{#if member}
	<section
		class="relative min-h-screen overflow-hidden px-4 py-6 text-white sm:px-6 md:px-12 md:py-8 lg:px-16"
	>
		<!-- Background Elements -->
		<div class="absolute inset-0 overflow-hidden opacity-30">
			<div
				class="absolute left-10 top-10 h-64 w-64 rounded-full bg-gradient-to-r sm:left-20 sm:top-20 sm:h-96 sm:w-96 {member.angkatan ===
				'Sgenofis'
					? 'from-blue-500/20 to-cyan-500/20'
					: 'from-purple-500/20 to-pink-500/20'} blur-3xl"
				style="animation: float 10s ease-in-out infinite;"
			></div>
			<div
				class="absolute bottom-20 right-10 h-56 w-56 rounded-full bg-gradient-to-r sm:bottom-40 sm:right-20 sm:h-80 sm:w-80 {member.angkatan ===
				'Sgenofis'
					? 'from-cyan-500/20 to-blue-500/20'
					: 'from-pink-500/20 to-purple-500/20'} blur-3xl"
				style="animation: float 12s ease-in-out infinite 2s;"
			></div>
		</div>

		<!-- Back Button -->
		{#if mounted}
			<div in:fade={{ duration: 400 }} class="relative z-10 mx-auto mb-6 max-w-6xl md:mb-8">
				<a
					href="/anggota"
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
					<span class="text-xs font-semibold sm:text-sm">Kembali ke Anggota</span>
				</a>
			</div>
		{/if}

		<!-- Profile Content -->
		<div class="relative z-10 mx-auto max-w-6xl">
			{#if mounted}
				<div in:fly={{ y: 30, duration: 800, easing: cubicOut }}>
					<div class="grid gap-6 md:gap-8 lg:grid-cols-3">
						<!-- Left Column - Profile Card -->
						<div class="lg:col-span-1">
							<div
								class="overflow-hidden rounded-2xl border border-white/10 bg-white/5 backdrop-blur-xl md:rounded-3xl lg:sticky lg:top-24"
							>
								<!-- Photo -->
								<div class="relative aspect-square overflow-hidden">
									<img src={member.foto} alt={member.nama} class="h-full w-full object-cover" />
									<div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>

									<!-- Angkatan Badge -->
									<div
										class="absolute left-3 top-3 rounded-full border border-white/20 bg-black/50 px-3 py-1.5 backdrop-blur-xl sm:left-4 sm:top-4 sm:px-4 sm:py-2"
									>
										<span
											class="text-xs font-bold sm:text-sm {member.angkatan === 'Sgenofis'
												? 'text-blue-400'
												: 'text-purple-400'}"
										>
											{member.angkatan}
										</span>
									</div>

									<!-- Status Badge -->
									<div
										class="absolute right-3 top-3 flex items-center gap-1.5 rounded-full border border-white/20 bg-black/50 px-2.5 py-1.5 backdrop-blur-xl sm:right-4 sm:top-4 sm:gap-2 sm:px-3 sm:py-2"
									>
										<div
											class="h-2 w-2 animate-pulse rounded-full bg-green-400 sm:h-2.5 sm:w-2.5"
										></div>
										<span class="text-xs font-semibold text-white sm:text-sm">{member.status}</span>
									</div>
								</div>

								<!-- Info -->
								<div class="p-4 sm:p-6">
									<h1 class="mb-2 text-2xl font-black text-white sm:text-3xl">{member.nama}</h1>
									<p class="mb-4 text-base font-semibold text-cyan-400 sm:text-lg">
										{member.peran}
									</p>

									<!-- Quick Stats -->
									<div class="mb-4 space-y-2 sm:mb-6 sm:space-y-3">
										<div class="flex items-center gap-2 text-xs sm:gap-3 sm:text-sm">
											<svg
												class="h-4 w-4 flex-shrink-0 text-gray-400 sm:h-5 sm:w-5"
												fill="currentColor"
												viewBox="0 0 20 20"
											>
												<path
													fill-rule="evenodd"
													d="M5.05 4.05a7 7 0 119.9 9.9L10 18.9l-4.95-4.95a7 7 0 010-9.9zM10 11a2 2 0 100-4 2 2 0 000 4z"
													clip-rule="evenodd"
												/>
											</svg>
											<span class="text-gray-300">{member.lokasi}</span>
										</div>
										<div class="flex items-center gap-2 text-xs sm:gap-3 sm:text-sm">
											<svg
												class="h-4 w-4 flex-shrink-0 text-gray-400 sm:h-5 sm:w-5"
												fill="currentColor"
												viewBox="0 0 20 20"
											>
												<path
													fill-rule="evenodd"
													d="M6 2a1 1 0 00-1 1v1H4a2 2 0 00-2 2v10a2 2 0 002 2h12a2 2 0 002-2V6a2 2 0 00-2-2h-1V3a1 1 0 10-2 0v1H7V3a1 1 0 00-1-1zm0 5a1 1 0 000 2h8a1 1 0 100-2H6z"
													clip-rule="evenodd"
												/>
											</svg>
											<span class="text-gray-300">Bergabung {member.bergabung}</span>
										</div>
									</div>

									<!-- Social Links -->
									<div class="space-y-2 sm:space-y-3">
										<a
											href="mailto:{member.email}"
											class="flex items-center gap-2 rounded-lg border border-white/10 bg-white/5 px-3 py-2 transition-all duration-300 hover:border-white/20 hover:bg-white/10 sm:gap-3 sm:rounded-xl sm:px-4 sm:py-3"
										>
											<svg
												class="h-4 w-4 flex-shrink-0 text-cyan-400 sm:h-5 sm:w-5"
												fill="currentColor"
												viewBox="0 0 20 20"
											>
												<path
													d="M2.003 5.884L10 9.882l7.997-3.998A2 2 0 0016 4H4a2 2 0 00-1.997 1.884z"
												/>
												<path d="M18 8.118l-8 4-8-4V14a2 2 0 002 2h12a2 2 0 002-2V8.118z" />
											</svg>
											<span class="truncate text-xs text-gray-300 sm:text-sm">{member.email}</span>
										</a>
										<a
											href="tel:{member.phone}"
											class="flex items-center gap-2 rounded-lg border border-white/10 bg-white/5 px-3 py-2 transition-all duration-300 hover:border-white/20 hover:bg-white/10 sm:gap-3 sm:rounded-xl sm:px-4 sm:py-3"
										>
											<svg
												class="h-4 w-4 flex-shrink-0 text-green-400 sm:h-5 sm:w-5"
												fill="currentColor"
												viewBox="0 0 20 20"
											>
												<path
													d="M2 3a1 1 0 011-1h2.153a1 1 0 01.986.836l.74 4.435a1 1 0 01-.54 1.06l-1.548.773a11.037 11.037 0 006.105 6.105l.774-1.548a1 1 0 011.059-.54l4.435.74a1 1 0 01.836.986V17a1 1 0 01-1 1h-2C7.82 18 2 12.18 2 5V3z"
												/>
											</svg>
											<span class="text-xs text-gray-300 sm:text-sm">{member.phone}</span>
										</a>
										<a
											href="https://instagram.com/{member.instagram.replace('@', '')}"
											target="_blank"
											class="flex items-center gap-2 rounded-lg border border-white/10 bg-white/5 px-3 py-2 transition-all duration-300 hover:border-white/20 hover:bg-white/10 sm:gap-3 sm:rounded-xl sm:px-4 sm:py-3"
										>
											<svg
												class="h-4 w-4 flex-shrink-0 text-pink-400 sm:h-5 sm:w-5"
												fill="currentColor"
												viewBox="0 0 24 24"
											>
												<path
													d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"
												/>
											</svg>
											<span class="text-xs text-gray-300 sm:text-sm">{member.instagram}</span>
										</a>
									</div>

									<!-- Edit Button -->
									{#if isOwner}
										<button
											on:click={toggleEdit}
											class="mt-4 flex w-full items-center justify-center gap-2 rounded-xl bg-gradient-to-r from-cyan-500 to-blue-500 px-4 py-2.5 text-sm font-bold text-white transition-all duration-300 hover:scale-105 hover:shadow-2xl hover:shadow-cyan-500/50 sm:mt-6 sm:px-6 sm:py-3 sm:text-base"
										>
											<svg
												class="h-4 w-4 sm:h-5 sm:w-5"
												fill="none"
												viewBox="0 0 24 24"
												stroke="currentColor"
												stroke-width="2"
											>
												<path
													stroke-linecap="round"
													stroke-linejoin="round"
													d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"
												/>
											</svg>
											Edit Profil
										</button>
									{/if}
								</div>
							</div>
						</div>

						<!-- Right Column -->
						<div class="lg:col-span-2">
							{#if !isEditing}
								<!-- View Mode -->
								<div class="space-y-4 sm:space-y-6">
									<!-- Bio -->
									<div
										class="rounded-2xl border border-white/10 bg-white/5 p-5 backdrop-blur-xl sm:p-8 md:rounded-3xl"
									>
										<h2 class="mb-3 text-xl font-black text-white sm:mb-4 sm:text-2xl">Tentang</h2>
										<p class="text-sm leading-relaxed text-gray-300 sm:text-base">{member.bio}</p>
									</div>

									<!-- Quote -->
									<div
										class="rounded-2xl border border-white/10 bg-gradient-to-r from-cyan-500/10 to-blue-500/10 p-5 backdrop-blur-xl sm:p-8 md:rounded-3xl"
									>
										<div class="flex items-start gap-3 sm:gap-4">
											<svg
												class="h-6 w-6 flex-shrink-0 text-cyan-400 sm:h-8 sm:w-8"
												fill="currentColor"
												viewBox="0 0 24 24"
											>
												<path d="M6 17h3l2-4V7H5v6h3zm8 0h3l2-4V7h-6v6h3z" />
											</svg>
											<p class="text-base font-light italic leading-relaxed text-white sm:text-xl">
												{member.quotes}
											</p>
										</div>
									</div>

									<!-- Hobi -->
									<div
										class="rounded-2xl border border-white/10 bg-white/5 p-5 backdrop-blur-xl sm:p-8 md:rounded-3xl"
									>
										<h2 class="mb-3 text-xl font-black text-white sm:mb-4 sm:text-2xl">
											Hobi & Minat
										</h2>
										<div class="flex flex-wrap gap-2 sm:gap-3">
											{#each member.hobi as hobi}
												<span
													class="rounded-full border border-white/20 bg-white/10 px-3 py-1.5 text-xs font-semibold text-white sm:px-4 sm:py-2 sm:text-sm"
												>
													{hobi}
												</span>
											{/each}
										</div>
									</div>

									<!-- Progress Timeline -->
									<div
										class="rounded-2xl border border-white/10 bg-white/5 p-5 backdrop-blur-xl sm:p-8 md:rounded-3xl"
									>
										<div
											class="mb-4 flex flex-col gap-3 sm:mb-6 sm:flex-row sm:items-center sm:justify-between"
										>
											<h2 class="text-xl font-black text-white sm:text-2xl">
												Progress & Aktivitas
											</h2>
											{#if isOwner}
												<button
													on:click={toggleAddProgress}
													class="flex items-center justify-center gap-2 rounded-xl bg-gradient-to-r from-cyan-500 to-blue-500 px-4 py-2 text-xs font-bold text-white transition-all duration-300 hover:scale-105 hover:shadow-xl hover:shadow-cyan-500/30 sm:justify-start sm:text-sm"
												>
													<svg
														class="h-4 w-4 sm:h-5 sm:w-5"
														fill="none"
														viewBox="0 0 24 24"
														stroke="currentColor"
														stroke-width="2"
													>
														<path
															stroke-linecap="round"
															stroke-linejoin="round"
															d="M12 4v16m8-8H4"
														/>
													</svg>
													Tambah
												</button>
											{/if}
										</div>

										{#if showAddProgress}
											<!-- Form Add/Edit Progress -->
											<div
												in:scale={{ duration: 300, easing: cubicOut }}
												class="mb-4 rounded-xl border border-cyan-400/30 bg-gradient-to-br from-cyan-500/10 to-blue-500/10 p-4 sm:mb-6 sm:rounded-2xl sm:p-6"
											>
												<h3 class="mb-4 text-lg font-bold text-white sm:text-xl">
													{editingProgressId ? 'Edit Progress' : 'Tambah Progress Baru'}
												</h3>

												<div class="space-y-3 sm:space-y-4">
													<div class="grid gap-3 sm:gap-4 md:grid-cols-2">
														<div>
															<label
																for="tanggal"
																class="mb-2 block text-xs font-bold text-gray-300 sm:text-sm"
																>Tanggal</label
															>
															<input
																type="date"
																bind:value={progressForm.tanggal}
																class="w-full rounded-lg border border-white/10 bg-white/5 px-3 py-2 text-sm text-white focus:border-cyan-400/50 focus:outline-none sm:rounded-xl sm:px-4 sm:py-2.5 sm:text-base"
															/>
														</div>
														<div>
															<label
																for="status"
																class="mb-2 block text-xs font-bold text-gray-300 sm:text-sm"
																>Status</label
															>
															<select
																bind:value={progressForm.status}
																class="w-full rounded-lg border border-white/10 bg-white/5 px-3 py-2 text-sm text-white focus:border-cyan-400/50 focus:outline-none sm:rounded-xl sm:px-4 sm:py-2.5 sm:text-base"
															>
																<option value="ongoing">Sedang Berlangsung</option>
																<option value="completed">Selesai</option>
															</select>
														</div>
													</div>

													<div>
														<label
															for="judul"
															class="mb-2 block text-xs font-bold text-gray-300 sm:text-sm"
															>Judul</label
														>
														<input
															type="text"
															bind:value={progressForm.judul}
															placeholder="Contoh: Mengembangkan Aplikasi Mobile"
															class="w-full rounded-lg border border-white/10 bg-white/5 px-3 py-2 text-sm text-white placeholder-gray-400 focus:border-cyan-400/50 focus:outline-none sm:rounded-xl sm:px-4 sm:py-2.5 sm:text-base"
														/>
													</div>

													<div>
														<label
															for="deskripsi"
															class="mb-2 block text-xs font-bold text-gray-300 sm:text-sm"
															>Deskripsi</label
														>
														<textarea
															bind:value={progressForm.deskripsi}
															rows="3"
															placeholder="Ceritakan detail progress atau pencapaian Anda..."
															class="w-full rounded-lg border border-white/10 bg-white/5 px-3 py-2 text-sm text-white placeholder-gray-400 focus:border-cyan-400/50 focus:outline-none sm:rounded-xl sm:px-4 sm:py-2.5 sm:text-base"
														></textarea>
													</div>

													<div>
														<label
															for="foto"
															class="mb-2 block text-xs font-bold text-gray-300 sm:text-sm"
															>Foto (Opsional)</label
														>
														<div class="space-y-3">
															<input
																type="file"
																accept="image/*"
																on:change={handleImageUpload}
																class="w-full rounded-lg border border-white/10 bg-white/5 px-3 py-2 text-xs text-white file:mr-3 file:cursor-pointer file:rounded-lg file:border-0 file:bg-cyan-500 file:px-3 file:py-1.5 file:text-xs file:font-semibold file:text-white hover:file:bg-cyan-600 sm:rounded-xl sm:px-4 sm:py-2.5 sm:text-sm"
															/>
															{#if progressForm.foto}
																<div class="relative overflow-hidden rounded-xl">
																	<img
																		src={progressForm.foto}
																		alt="Preview"
																		class="h-40 w-full object-cover sm:h-48"
																	/>
																	<button
																		type="button"
																		on:click={() => (progressForm.foto = '')}
																		aria-label="Hapus foto"
																		title="Hapus foto"
																		class="absolute right-2 top-2 rounded-lg bg-red-500 p-1.5 text-white hover:bg-red-600 sm:p-2"
																	>
																		<svg
																			class="h-4 w-4 sm:h-5 sm:w-5"
																			fill="none"
																			viewBox="0 0 24 24"
																			stroke="currentColor"
																		>
																			<path
																				stroke-linecap="round"
																				stroke-linejoin="round"
																				stroke-width="2"
																				d="M6 18L18 6M6 6l12 12"
																			/>
																		</svg>
																	</button>
																</div>
															{/if}
														</div>
													</div>

													<div>
														<label
															for="tags"
															class="mb-2 block text-xs font-bold text-gray-300 sm:text-sm"
															>Tags</label
														>
														<div class="flex gap-2">
															<input
																type="text"
																bind:value={newTag}
																on:keypress={(e) => e.key === 'Enter' && addTag()}
																placeholder="Tambah tag (tekan Enter)"
																class="flex-1 rounded-lg border border-white/10 bg-white/5 px-3 py-2 text-sm text-white placeholder-gray-400 focus:border-cyan-400/50 focus:outline-none sm:rounded-xl sm:px-4 sm:py-2.5 sm:text-base"
															/>
															<button
																type="button"
																on:click={addTag}
																class="rounded-lg bg-cyan-500 px-3 py-2 text-xs font-semibold text-white hover:bg-cyan-600 sm:rounded-xl sm:px-4 sm:py-2.5 sm:text-sm"
															>
																Tambah
															</button>
														</div>
														{#if progressForm.tags.length > 0}
															<div class="mt-3 flex flex-wrap gap-2">
																{#each progressForm.tags as tag}
																	<span
																		class="flex items-center gap-1.5 rounded-full border border-white/20 bg-white/10 px-2.5 py-1 text-xs font-semibold text-white sm:gap-2 sm:px-3 sm:text-sm"
																	>
																		{tag}
																		<button
																			type="button"
																			on:click={() => removeTag(tag)}
																			aria-label="Hapus tag"
																			class="hover:text-red-400"
																		>
																			<svg
																				class="h-3.5 w-3.5 sm:h-4 sm:w-4"
																				fill="none"
																				viewBox="0 0 24 24"
																				stroke="currentColor"
																			>
																				<path
																					stroke-linecap="round"
																					stroke-linejoin="round"
																					stroke-width="2"
																					d="M6 18L18 6M6 6l12 12"
																				/>
																			</svg>
																		</button>
																	</span>
																{/each}
															</div>
														{/if}
													</div>

													<div class="flex flex-col gap-2 pt-2 sm:flex-row sm:gap-3">
														<button
															type="button"
															on:click={saveProgress}
															class="flex flex-1 items-center justify-center gap-2 rounded-xl bg-gradient-to-r from-cyan-500 to-blue-500 px-4 py-2.5 text-sm font-bold text-white hover:scale-105 sm:px-6 sm:py-3 sm:text-base"
														>
															<svg
																class="h-4 w-4 sm:h-5 sm:w-5"
																fill="none"
																viewBox="0 0 24 24"
																stroke="currentColor"
															>
																<path
																	stroke-linecap="round"
																	stroke-linejoin="round"
																	stroke-width="2"
																	d="M5 13l4 4L19 7"
																/>
															</svg>
															{editingProgressId ? 'Update' : 'Simpan'}
														</button>
														<button
															type="button"
															on:click={toggleAddProgress}
															class="flex flex-1 items-center justify-center gap-2 rounded-xl border border-white/20 bg-white/5 px-4 py-2.5 text-sm font-bold text-white hover:bg-white/10 sm:px-6 sm:py-3 sm:text-base"
														>
															<svg
																class="h-4 w-4 sm:h-5 sm:w-5"
																fill="none"
																viewBox="0 0 24 24"
																stroke="currentColor"
															>
																<path
																	stroke-linecap="round"
																	stroke-linejoin="round"
																	stroke-width="2"
																	d="M6 18L18 6M6 6l12 12"
																/>
															</svg>
															Batal
														</button>
													</div>
												</div>
											</div>
										{/if}

										<!-- Timeline Items -->
										{#if member.progressTimeline && member.progressTimeline.length > 0}
											<div class="space-y-4 sm:space-y-6">
												{#each member.progressTimeline as progress, index}
													<div
														in:scale={{ duration: 300, delay: index * 100, easing: cubicOut }}
														class="group relative overflow-hidden rounded-xl border border-white/10 bg-white/5 hover:border-white/20 hover:bg-white/10 sm:rounded-2xl"
													>
														<div class="p-4 sm:p-6">
															<div
																class="mb-3 flex flex-col gap-3 sm:mb-4 sm:flex-row sm:items-start sm:justify-between"
															>
																<div class="flex-1">
																	<div class="mb-2 flex flex-wrap items-center gap-2 sm:gap-3">
																		<span
																			class="inline-flex items-center gap-1.5 rounded-full {progress.status ===
																			'ongoing'
																				? 'bg-cyan-500/20 text-cyan-400'
																				: 'bg-green-500/20 text-green-400'} px-2.5 py-1 text-xs font-bold sm:px-3"
																		>
																			<div
																				class="h-1.5 w-1.5 rounded-full sm:h-2 sm:w-2 {progress.status ===
																				'ongoing'
																					? 'animate-pulse bg-cyan-400'
																					: 'bg-green-400'}"
																			></div>
																			{progress.status === 'ongoing' ? 'Berlangsung' : 'Selesai'}
																		</span>
																		<span class="text-xs text-gray-400 sm:text-sm"
																			>{formatDate(progress.tanggal)}</span
																		>
																	</div>
																	<h3 class="mb-2 text-lg font-bold text-white sm:text-xl">
																		{progress.judul}
																	</h3>
																	<p class="text-sm leading-relaxed text-gray-300 sm:text-base">
																		{progress.deskripsi}
																	</p>
																</div>

																{#if isOwner}
																	<div class="flex gap-2 sm:self-start">
																		<button
																			on:click={() => editProgress(progress)}
																			aria-label="Edit progress"
																			class="rounded-lg border border-white/10 bg-white/5 p-1.5 text-cyan-400 hover:bg-white/10 sm:p-2"
																		>
																			<svg
																				class="h-4 w-4 sm:h-5 sm:w-5"
																				fill="none"
																				viewBox="0 0 24 24"
																				stroke="currentColor"
																			>
																				<path
																					stroke-linecap="round"
																					stroke-linejoin="round"
																					stroke-width="2"
																					d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"
																				/>
																			</svg>
																		</button>

																		<button
																			on:click={() => deleteProgress(progress.id)}
																			aria-label="Hapus progress"
																			class="rounded-lg border border-white/10 bg-white/5 p-1.5 text-red-400 hover:bg-white/10 sm:p-2"
																		>
																			<svg
																				class="h-4 w-4 sm:h-5 sm:w-5"
																				fill="none"
																				viewBox="0 0 24 24"
																				stroke="currentColor"
																			>
																				<path
																					stroke-linecap="round"
																					stroke-linejoin="round"
																					stroke-width="2"
																					d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"
																				/>
																			</svg>
																		</button>
																	</div>
																{/if}
															</div>

															{#if progress.foto}
																<div class="mb-3 overflow-hidden rounded-lg sm:mb-4 sm:rounded-xl">
																	<img
																		src={progress.foto}
																		alt={progress.judul}
																		class="w-full object-cover transition-transform duration-300 group-hover:scale-105"
																	/>
																</div>
															{/if}

															{#if progress.tags && progress.tags.length > 0}
																<div class="flex flex-wrap gap-1.5 sm:gap-2">
																	{#each progress.tags as tag}
																		<span
																			class="rounded-full border border-white/20 bg-white/10 px-2.5 py-0.5 text-xs font-semibold text-gray-300 sm:px-3 sm:py-1"
																		>
																			#{tag}
																		</span>
																	{/each}
																</div>
															{/if}
														</div>

														{#if index < member.progressTimeline.length - 1}
															<div
																class="absolute -bottom-6 left-1/2 h-6 w-0.5 -translate-x-1/2 bg-gradient-to-b from-white/20 to-transparent"
															></div>
														{/if}
													</div>
												{/each}
											</div>
										{:else}
											<div class="py-8 text-center sm:py-12">
												<svg
													class="mx-auto mb-4 h-12 w-12 text-gray-500 sm:h-16 sm:w-16"
													fill="none"
													viewBox="0 0 24 24"
													stroke="currentColor"
												>
													<path
														stroke-linecap="round"
														stroke-linejoin="round"
														stroke-width="2"
														d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"
													/>
												</svg>
												<p class="text-sm text-gray-400 sm:text-base">
													Belum ada progress yang ditambahkan
												</p>
												{#if isOwner}
													<button
														on:click={toggleAddProgress}
														class="mt-4 text-xs font-semibold text-cyan-400 hover:text-cyan-300 sm:text-sm"
													>
														Tambah progress pertama
													</button>
												{/if}
											</div>
										{/if}
									</div>
								</div>
							{:else}
								<!-- Edit Mode -->
								<div class="space-y-4 sm:space-y-6">
									<div
										class="rounded-2xl border border-white/10 bg-white/5 p-5 backdrop-blur-xl sm:p-8 md:rounded-3xl"
									>
										<h2 class="mb-4 text-xl font-black text-white sm:mb-6 sm:text-2xl">
											Edit Profil
										</h2>

										<div class="space-y-4 sm:space-y-6">
											<div>
												<label
													for="bio"
													class="mb-2 block text-xs font-bold text-gray-300 sm:text-sm">Bio</label
												>
												<textarea
													id="bio"
													bind:value={editData.bio}
													rows="4"
													class="w-full rounded-lg border border-white/10 bg-white/5 px-3 py-2 text-sm text-white placeholder-gray-400 focus:border-cyan-400/50 focus:outline-none sm:rounded-xl sm:px-4 sm:py-3 sm:text-base"
													placeholder="Ceritakan tentang diri Anda..."
												></textarea>
											</div>

											<div>
												<label
													for="email"
													class="mb-2 block text-xs font-bold text-gray-300 sm:text-sm">Email</label
												>
												<input
													id="email"
													type="email"
													bind:value={editData.email}
													class="w-full rounded-lg border border-white/10 bg-white/5 px-3 py-2 text-sm text-white placeholder-gray-400 focus:border-cyan-400/50 focus:outline-none sm:rounded-xl sm:px-4 sm:py-3 sm:text-base"
													placeholder="email@example.com"
												/>
											</div>

											<div>
												<label
													for="phone"
													class="mb-2 block text-xs font-bold text-gray-300 sm:text-sm"
													>Nomor Telepon</label
												>
												<input
													id="phone"
													type="tel"
													bind:value={editData.phone}
													class="w-full rounded-lg border border-white/10 bg-white/5 px-3 py-2 text-sm text-white placeholder-gray-400 focus:border-cyan-400/50 focus:outline-none sm:rounded-xl sm:px-4 sm:py-3 sm:text-base"
													placeholder="+62 812-3456-7890"
												/>
											</div>

											<div>
												<label
													for="instagram"
													class="mb-2 block text-xs font-bold text-gray-300 sm:text-sm"
													>Instagram</label
												>
												<input
													id="instagram"
													type="text"
													bind:value={editData.instagram}
													class="w-full rounded-lg border border-white/10 bg-white/5 px-3 py-2 text-sm text-white placeholder-gray-400 focus:border-cyan-400/50 focus:outline-none sm:rounded-xl sm:px-4 sm:py-3 sm:text-base"
													placeholder="@username"
												/>
											</div>

											<div>
												<label
													for="lokasi"
													class="mb-2 block text-xs font-bold text-gray-300 sm:text-sm"
													>Lokasi</label
												>
												<input
													id="lokasi"
													type="text"
													bind:value={editData.lokasi}
													class="w-full rounded-lg border border-white/10 bg-white/5 px-3 py-2 text-sm text-white placeholder-gray-400 focus:border-cyan-400/50 focus:outline-none sm:rounded-xl sm:px-4 sm:py-3 sm:text-base"
													placeholder="Jakarta, Indonesia"
												/>
											</div>

											<div>
												<label
													for="quotes"
													class="mb-2 block text-xs font-bold text-gray-300 sm:text-sm"
													>Quotes Favorit</label
												>
												<textarea
													id="quotes"
													bind:value={editData.quotes}
													rows="2"
													class="w-full rounded-lg border border-white/10 bg-white/5 px-3 py-2 text-sm text-white placeholder-gray-400 focus:border-cyan-400/50 focus:outline-none sm:rounded-xl sm:px-4 sm:py-3 sm:text-base"
													placeholder="Tuliskan quotes favorit Anda..."
												></textarea>
											</div>

											<div class="flex flex-col gap-3 pt-2 sm:flex-row sm:gap-4 sm:pt-4">
												<button
													on:click={saveProfile}
													class="flex flex-1 items-center justify-center gap-2 rounded-xl bg-gradient-to-r from-cyan-500 to-blue-500 px-4 py-2.5 text-sm font-bold text-white hover:scale-105 hover:shadow-2xl hover:shadow-cyan-500/50 sm:px-6 sm:py-3 sm:text-base"
												>
													<svg
														class="h-4 w-4 sm:h-5 sm:w-5"
														fill="none"
														viewBox="0 0 24 24"
														stroke="currentColor"
														stroke-width="2"
													>
														<path
															stroke-linecap="round"
															stroke-linejoin="round"
															d="M5 13l4 4L19 7"
														/>
													</svg>
													Simpan Perubahan
												</button>
												<button
													on:click={cancelEdit}
													class="flex flex-1 items-center justify-center gap-2 rounded-xl border border-white/20 bg-white/5 px-4 py-2.5 text-sm font-bold text-white hover:bg-white/10 sm:px-6 sm:py-3 sm:text-base"
												>
													<svg
														class="h-4 w-4 sm:h-5 sm:w-5"
														fill="none"
														viewBox="0 0 24 24"
														stroke="currentColor"
														stroke-width="2"
													>
														<path
															stroke-linecap="round"
															stroke-linejoin="round"
															d="M6 18L18 6M6 6l12 12"
														/>
													</svg>
													Batal
												</button>
											</div>
										</div>
									</div>
								</div>
							{/if}
						</div>
					</div>
				</div>
			{/if}
		</div>
	</section>
{:else}
	<section class="flex min-h-screen items-center justify-center px-4 text-white sm:px-6">
		<div class="text-center">
			<h1 class="mb-4 text-3xl font-black sm:text-4xl">Anggota Tidak Ditemukan</h1>
			<p class="mb-6 text-sm text-gray-400 sm:mb-8 sm:text-base">
				Maaf, profil yang Anda cari tidak tersedia.
			</p>
			<a
				href="/anggota"
				class="inline-flex items-center gap-2 rounded-xl border border-white/20 bg-white/5 px-5 py-2.5 text-sm backdrop-blur-xl hover:bg-white/10 sm:px-6 sm:py-3 sm:text-base"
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
				Kembali ke Anggota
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
