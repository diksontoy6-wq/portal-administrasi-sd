[Uploading index.html…]()
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Portal Edukasi SD - SD Negeri Oekiu</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Fredoka & Nunito -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Nunito:wght@600;700;800;900&display=swap" rel="stylesheet">
    <!-- QRCode.js CDN untuk generator QR Code instan -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>

    <style>
        :root {
            --font-display: 'Fredoka', sans-serif;
            --font-body: 'Nunito', sans-serif;
        }

        body {
            font-family: var(--font-body);
            background-color: #eef5fc;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
            overflow-x: hidden;
        }

        h1, h2, h3, .font-display {
            font-family: var(--font-display);
        }

        /* Sembunyikan scrollbar pada bar filter horizontal */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Animasi kartu dan tombol sentuh PID */
        .game-card {
            transition: transform 0.22s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.22s ease;
        }
        .game-card:hover {
            transform: translateY(-6px) scale(1.015);
            box-shadow: 0 20px 25px -5px rgba(11, 31, 94, 0.2), 0 8px 10px -6px rgba(11, 31, 94, 0.14);
        }
        .game-card:active {
            transform: scale(0.98);
        }

        .btn-3d {
            transition: all 0.14s ease;
            box-shadow: 0 4px 0 rgba(0, 0, 0, 0.22);
        }
        .btn-3d:active {
            transform: translateY(3px);
            box-shadow: 0 1px 0 rgba(0, 0, 0, 0.22);
        }

        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-6px); }
        }
        .animate-float {
            animation: floatSlow 3s ease-in-out infinite;
        }

        @keyframes popIn {
            0% { opacity: 0; transform: scale(0.92); }
            100% { opacity: 1; transform: scale(1); }
        }
        .animate-pop {
            animation: popIn 0.24s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        .bg-dots {
            background-image: radial-gradient(#cbd5e1 1.1px, transparent 1.1px);
            background-size: 20px 20px;
        }
    </style>
</head>
<body class="text-slate-800 bg-dots min-h-screen flex flex-col">

    <!-- ==================== NOTIFIKASI TOAST ==================== -->
    <div id="toast-container" class="fixed top-4 right-4 z-[100] flex flex-col gap-2 pointer-events-none"></div>

    <!-- ==================== HALAMAN 1: LAYAR MASUK / LOGIN ==================== -->
    <section id="login-screen" class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-gradient-to-br from-sky-100 via-blue-50 to-indigo-100 overflow-y-auto">
        <div class="w-full max-w-2xl bg-white rounded-3xl shadow-2xl border-4 border-white overflow-hidden animate-pop my-auto">
            <!-- Header Identitas Portal & Pengelola -->
            <div class="bg-gradient-to-r from-[#0b1f5e] via-[#13389c] to-[#1e40af] p-6 sm:p-8 text-white relative overflow-hidden">
                <div class="absolute -right-10 -top-10 w-44 h-44 bg-white/10 rounded-full blur-xl"></div>
                <div class="absolute -left-10 -bottom-10 w-36 h-36 bg-sky-400/20 rounded-full blur-lg"></div>

                <div class="relative z-10 flex flex-col sm:flex-row items-center justify-between gap-4 text-center sm:text-left">
                    <div>
                        <span class="inline-block px-3 py-1 rounded-full bg-amber-400 text-slate-900 font-extrabold text-xs tracking-wider uppercase mb-2 shadow-sm">
                            Media Belajar Digital Interaktif
                        </span>
                        <h1 class="text-3xl sm:text-4xl font-extrabold tracking-tight leading-tight">
                            PORTAL EDUKASI SD
                        </h1>
                        <p class="text-sky-200 font-bold text-sm sm:text-base mt-1">
                            Media Belajar Digital Aktif &amp; Inspiratif — SD Negeri Oekiu
                        </p>
                    </div>

                    <!-- Identitas Pengelola & Sekolah (Tanpa Jabatan) -->
                    <div class="bg-white/15 backdrop-blur-md border border-white/25 rounded-2xl px-4 py-3 text-center sm:text-right shrink-0">
                        <div class="text-[11px] uppercase tracking-wider text-sky-200 font-bold">Pengelola Portal</div>
                        <div class="text-lg font-extrabold text-white leading-snug">Dikson Toy</div>
                        <div class="text-xs font-extrabold text-amber-300 mt-0.5 flex items-center justify-center sm:justify-end gap-1">
                            <span>🏫</span>
                            <span>SD Negeri Oekiu</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Form Masuk Siswa / Tamu Cepat -->
            <div class="p-6 sm:p-8 space-y-6">
                <div>
                    <label for="player-name-input" class="block text-sm font-extrabold text-slate-700 mb-2">
                        1. Masukkan Nama Siswa atau Kelompok:
                    </label>
                    <div class="flex flex-col sm:flex-row gap-2.5">
                        <input type="text" id="player-name-input" placeholder="Ketik nama siswa di sini..." maxlength="28"
                            class="w-full px-4 py-3.5 rounded-2xl border-2 border-slate-200 focus:border-blue-600 focus:ring-4 focus:ring-blue-100 outline-none text-base sm:text-lg font-extrabold text-slate-800 transition">
                        <button type="button" onclick="quickGuestLogin()"
                            class="px-4 py-3.5 rounded-2xl bg-amber-100 hover:bg-amber-200 text-amber-900 font-extrabold text-sm shrink-0 transition border border-amber-300">
                            ⚡ Mode Tamu Cepat
                        </button>
                    </div>
                </div>

                <div>
                    <label class="block text-sm font-extrabold text-slate-700 mb-2.5">
                        2. Pilih Kelas (Kelas 1 s.d. Kelas 6):
                    </label>
                    <div class="grid grid-cols-3 sm:grid-cols-6 gap-2.5" id="login-class-grid">
                        <!-- Tombol Kelas 1 - 6 dirender oleh JS -->
                    </div>
                    <p class="text-xs text-slate-500 font-semibold mt-2">
                        *Materi soal otomatis menyesuaikan jenjang Kelas 1–3 (Junior) atau Kelas 4–6 (Umum).
                    </p>
                </div>

                <div class="pt-1">
                    <button type="button" onclick="handleLogin()"
                        class="w-full py-4 rounded-2xl bg-gradient-to-r from-emerald-500 to-teal-600 hover:from-emerald-600 hover:to-teal-700 text-white font-extrabold text-lg sm:text-xl tracking-wide shadow-lg btn-3d flex items-center justify-center gap-3">
                        <span>🚀 MASUK KE PORTAL GAME</span>
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== HALAMAN 2: DASHBOARD UTAMA PORTAL (GAYA MANDAI) ==================== -->
    <div id="portal-dashboard" class="hidden flex-1 flex flex-col lg:flex-row min-h-screen">

        <!-- SIDEBAR KIRI -->
        <aside class="w-full lg:w-80 xl:w-88 bg-[#d7e6f7] border-b lg:border-b-0 lg:border-r border-blue-200 p-5 flex flex-col justify-between shrink-0">
            <div class="space-y-4">
                <!-- Logo & Nama Portal -->
                <div>
                    <div class="flex items-center justify-between lg:block">
                        <div>
                            <h1 class="text-3xl xl:text-4xl font-extrabold text-[#0b1f5e] tracking-tight leading-none">
                                PORTAL EDUKASI SD
                            </h1>
                            <p class="text-xs font-extrabold text-[#1e3a8a] tracking-wide uppercase mt-1.5 leading-snug">
                                Media Belajar Digital Aktif &amp; Inspiratif<br>SD Negeri Oekiu
                            </p>
                        </div>
                        <button onclick="toggleMute()" id="mute-btn-mobile" class="lg:hidden p-3 rounded-2xl bg-white text-blue-900 shadow-sm font-extrabold text-sm">
                            🔊
                        </button>
                    </div>

                    <!-- Kartu Identitas Pengelola & Sekolah (Tanpa Jabatan) -->
                    <div class="mt-3 bg-white/85 backdrop-blur-sm rounded-2xl p-3 border border-blue-200/80 flex items-center gap-3 shadow-sm">
                        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-[#0b1f5e] to-blue-700 text-white flex items-center justify-center font-extrabold text-base shrink-0">
                            DT
                        </div>
                        <div class="min-w-0">
                            <div class="text-sm font-extrabold text-slate-800 truncate">Dikson Toy</div>
                            <div class="text-xs font-bold text-blue-700 truncate">SD Negeri Oekiu</div>
                        </div>
                    </div>
                </div>

                <!-- Switcher Halaman / Jenjang Kelas -->
                <div class="bg-white rounded-3xl p-3.5 shadow-sm border border-blue-100 relative">
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-[11px] font-extrabold text-[#0b1f5e] uppercase tracking-wider">
                            ⬇️ PILIH HALAMAN / JENJANG ⬇️
                        </span>
                        <span class="px-2 py-0.5 rounded-full bg-rose-500 text-white text-[10px] font-extrabold animate-pulse">
                            CEK SINI!
                        </span>
                    </div>

                    <div class="space-y-2">
                        <button onclick="setJenjangFilter('ALL')" id="jenjang-btn-ALL"
                            class="jenjang-btn w-full py-2.5 px-3 rounded-2xl font-extrabold text-xs flex items-center justify-between transition bg-[#0b1f5e] text-white shadow">
                            <span class="flex items-center gap-2"><span>🎓</span> <span>SEMUA KELAS</span></span>
                            <span class="text-[10px] opacity-80">Kls 1–6</span>
                        </button>
                        <button onclick="setJenjangFilter('JUNIOR')" id="jenjang-btn-JUNIOR"
                            class="jenjang-btn w-full py-2.5 px-3 rounded-2xl font-extrabold text-xs flex items-center justify-between transition bg-slate-100 text-slate-700 hover:bg-blue-50">
                            <span class="flex items-center gap-2"><span>🎈</span> <span>KELAS 1–3 (JUNIOR)</span></span>
                            <span class="text-[10px] opacity-75">Fase A–B</span>
                        </button>
                        <button onclick="setJenjangFilter('UMUM')" id="jenjang-btn-UMUM"
                            class="jenjang-btn w-full py-2.5 px-3 rounded-2xl font-extrabold text-xs flex items-center justify-between transition bg-slate-100 text-slate-700 hover:bg-blue-50">
                            <span class="flex items-center gap-2"><span>🏆</span> <span>KELAS 4–6 (UMUM)</span></span>
                            <span class="text-[10px] opacity-75">Fase B–C</span>
                        </button>
                    </div>

                    <!-- Indikator Siswa & Kelas Aktif -->
                    <div class="mt-3 pt-2.5 border-t border-slate-100 flex items-center justify-between text-xs">
                        <span class="font-bold text-slate-500">Siswa Aktif:</span>
                        <span id="sidebar-active-student" class="font-extrabold text-blue-800 truncate max-w-[165px]">Siswa (Kelas 1)</span>
                    </div>
                </div>

                <!-- Widget QR Code Interaktif -->
                <div onclick="openQrModal()" class="hidden lg:flex flex-col items-center bg-white/95 hover:bg-white rounded-3xl p-4 shadow-sm border border-blue-100 cursor-pointer transition group">
                    <div id="sidebar-qrcode" class="p-2 bg-white rounded-2xl border-2 border-slate-100 group-hover:scale-105 transition-transform"></div>
                    <span class="mt-2.5 text-[11px] font-extrabold text-blue-800 tracking-wide uppercase">
                        🔍 KLIK UNTUK MEMPERBESAR
                    </span>
                </div>
            </div>

            <!-- Tombol Aksi Sidebar Bawah -->
            <div class="mt-5 space-y-2.5 pt-3 border-t border-blue-200/80">
                <button onclick="openScoreModal()"
                    class="w-full py-3 px-4 rounded-2xl bg-emerald-500 hover:bg-emerald-600 text-white font-extrabold text-xs sm:text-sm tracking-wide uppercase shadow btn-3d flex items-center justify-center gap-2">
                    <span>📓</span> <span>Jurnal &amp; Skor Siswa</span>
                </button>
                <button onclick="logoutToLogin()"
                    class="w-full py-2.5 px-4 rounded-2xl bg-white hover:bg-slate-50 text-[#0b1f5e] font-extrabold text-xs tracking-wide uppercase shadow-sm border border-blue-100 transition flex items-center justify-center gap-2">
                    <span>👤</span> <span>GANTI SISWA / KELAS</span>
                </button>
                <button onclick="toggleMute()" id="mute-btn-desktop"
                    class="hidden lg:flex w-full py-2 px-4 rounded-2xl bg-blue-100/80 hover:bg-blue-200/80 text-blue-900 font-extrabold text-xs items-center justify-center gap-2 transition">
                    <span>🔊</span> <span>Efek Suara: AKTIF</span>
                </button>
            </div>
        </aside>

        <!-- AREA UTAMA KANAN -->
        <main class="flex-1 p-4 sm:p-6 lg:p-8 flex flex-col min-w-0">

            <!-- Header Portal dengan Judul, Subjudul, dan Sorotan Puzzle Kata (S-P-O) -->
            <div class="bg-white rounded-3xl p-4 sm:p-5 shadow-sm border border-slate-200/80 mb-5 flex flex-col xl:flex-row xl:items-center justify-between gap-4">
                <div>
                    <div class="flex flex-wrap items-center gap-2 mb-1">
                        <h2 class="text-xl sm:text-2xl font-extrabold text-[#0b1f5e]">
                            Koleksi Game Edukasi Interaktif SD Negeri Oekiu
                        </h2>
                        <button onclick="selectSubjectFilter('Puzzle Kata (S-P-O)')"
                            class="px-3 py-1 rounded-full bg-fuchsia-100 hover:bg-fuchsia-200 text-fuchsia-800 text-xs font-extrabold transition flex items-center gap-1">
                            <span>🧩</span> <span>Unggulan: Puzzle Kata (S-P-O)</span>
                        </button>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-600 font-semibold">
                        Pilih kategori mata pelajaran atau langsung ketuk tombol <strong>MAIN</strong> pada kartu permainan di bawah ini.
                    </p>
                </div>

                <!-- Badge Info Pemain & Bintang -->
                <div class="flex items-center justify-between sm:justify-end gap-3 bg-slate-50 px-4 py-2.5 rounded-2xl border border-slate-200/80 shrink-0">
                    <div class="flex items-center gap-2.5">
                        <span class="w-9 h-9 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center font-extrabold text-base">🎒</span>
                        <div>
                            <div class="text-[11px] text-slate-400 font-bold leading-none">Pemain &amp; Kelas</div>
                            <div class="text-sm font-extrabold text-slate-800 leading-tight mt-0.5" id="header-player-badge">Siswa • Kelas 1</div>
                        </div>
                    </div>
                    <div class="h-8 w-[1px] bg-slate-200"></div>
                    <div class="text-right">
                        <div class="text-[11px] text-slate-400 font-bold leading-none">Total Bintang</div>
                        <div class="text-base font-extrabold text-amber-500 leading-tight mt-0.5" id="header-stars-badge">⭐ 0</div>
                    </div>
                </div>
            </div>

            <!-- Bar Filter Kategori Mata Pelajaran Lengkap dengan Ikon -->
            <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-2 mb-4" id="subject-filter-bar">
                <!-- Dirender oleh JS -->
            </div>

            <!-- Bar Status Filter Aktif -->
            <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                <div class="flex items-center gap-2">
                    <h3 class="text-lg sm:text-xl font-extrabold text-slate-800" id="grid-status-title">Semua Kategori (Semua Kelas)</h3>
                    <span class="px-3 py-0.5 rounded-full bg-[#0b1f5e] text-white text-xs font-extrabold" id="game-count-pill">9 Game</span>
                </div>
                <button onclick="openQrModal()" class="lg:hidden px-3 py-1.5 rounded-xl bg-white border border-slate-200 text-xs font-extrabold text-blue-800 shadow-sm">
                    📱 Tampilkan QR Code
                </button>
            </div>

            <!-- Kisi-Kisi Kartu 9 Mini-Game -->
            <div id="games-grid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 xl:grid-cols-4 2xl:grid-cols-5 gap-5">
                <!-- Kartu game dirender dinamis oleh JS -->
            </div>

            <!-- Footer -->
            <footer class="mt-auto pt-8 text-center sm:text-left flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 font-semibold border-t border-slate-200/80 gap-2">
                <div>
                    Pengelola Portal: <strong class="text-slate-700">Dikson Toy</strong> — <strong class="text-[#0b1f5e]">SD Negeri Oekiu</strong>
                </div>
                <div>
                    Portal Game Edukasi Interaktif SD • Ramah Papan Interaktif Digital (PID)
                </div>
            </footer>
        </main>
    </div>

    <!-- ==================== MODAL QR CODE DIPERBESAR ==================== -->
    <div id="qr-modal" class="hidden fixed inset-0 z-50 bg-slate-900/75 backdrop-blur-sm flex items-center justify-center p-4" onclick="closeQrModal()">
        <div class="bg-white rounded-3xl p-6 sm:p-8 max-w-sm w-full text-center shadow-2xl animate-pop" onclick="event.stopPropagation()">
            <h3 class="text-2xl font-extrabold text-[#0b1f5e] mb-1">Pindai QR Code</h3>
            <p class="text-xs text-slate-500 font-semibold mb-5">Arahkan kamera HP untuk membuka Portal Edukasi SD Negeri Oekiu</p>
            <div id="modal-qrcode" class="inline-block p-4 bg-white rounded-3xl border-4 border-blue-100 shadow-inner"></div>
            <p id="current-url-text" class="text-[11px] text-slate-400 mt-3 break-all font-mono"></p>
            <button onclick="closeQrModal()" class="mt-6 w-full py-3 rounded-2xl bg-[#0b1f5e] text-white font-extrabold text-sm btn-3d">
                TUTUP
            </button>
        </div>
    </div>

    <!-- ==================== MODAL JURNAL & SKOR SISWA ==================== -->
    <div id="score-modal" class="hidden fixed inset-0 z-50 bg-slate-900/75 backdrop-blur-sm flex items-center justify-center p-4" onclick="closeScoreModal()">
        <div class="bg-white rounded-3xl p-6 sm:p-7 max-w-lg w-full shadow-2xl animate-pop" onclick="event.stopPropagation()">
            <div class="flex items-center justify-between mb-4">
                <div>
                    <h3 class="text-2xl font-extrabold text-slate-800">📓 Jurnal &amp; Skor Siswa</h3>
                    <p class="text-xs text-slate-500 font-semibold">Rekap hasil permainan siswa SD Negeri Oekiu pada sesi ini</p>
                </div>
                <button onclick="closeScoreModal()" class="w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 font-extrabold text-slate-600">✕</button>
            </div>
            <div id="score-history-list" class="max-h-72 overflow-y-auto space-y-2.5 pr-1">
                <!-- Daftar riwayat skor -->
            </div>
            <div class="mt-5">
                <button onclick="closeScoreModal()" class="w-full py-3 rounded-2xl bg-[#0b1f5e] text-white font-extrabold text-sm btn-3d">
                    KEMBALI KE PORTAL
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== ARENA MINI-GAME FULL-SCREEN ==================== -->
    <section id="game-arena-modal" class="hidden fixed inset-0 z-50 bg-slate-900/85 backdrop-blur-md flex items-center justify-center p-2 sm:p-5 overflow-y-auto">
        <div class="w-full max-w-4xl bg-white rounded-3xl shadow-2xl overflow-hidden flex flex-col max-h-[95vh] animate-pop">

            <!-- Header Arena Game -->
            <div id="arena-header" class="px-5 py-4 bg-gradient-to-r from-blue-700 to-indigo-800 text-white flex items-center justify-between gap-3 shrink-0">
                <div class="flex items-center gap-3 min-w-0">
                    <span id="arena-icon" class="text-3xl bg-white/20 p-2 rounded-2xl shrink-0">🎮</span>
                    <div class="min-w-0">
                        <div class="flex items-center gap-2">
                            <h2 id="arena-title" class="text-lg sm:text-2xl font-extrabold truncate">Judul Game</h2>
                            <span id="arena-level-pill" class="px-2.5 py-0.5 rounded-full bg-amber-400 text-slate-900 text-xs font-extrabold shrink-0">Kelas 1</span>
                        </div>
                        <p id="arena-subtitle" class="text-xs text-white/90 truncate font-semibold">Keterangan</p>
                    </div>
                </div>

                <!-- HUD Skor, Timer, Keluar -->
                <div class="flex items-center gap-2 sm:gap-3 shrink-0">
                    <div class="bg-white/15 px-3 py-1.5 rounded-2xl text-center">
                        <div class="text-[10px] uppercase text-white/80 font-extrabold">Skor</div>
                        <div id="arena-score" class="text-base sm:text-lg font-extrabold text-amber-300">0</div>
                    </div>
                    <div class="bg-white/15 px-3 py-1.5 rounded-2xl text-center">
                        <div class="text-[10px] uppercase text-white/80 font-extrabold">Waktu</div>
                        <div id="arena-timer" class="text-base sm:text-lg font-extrabold text-white">75s</div>
                    </div>
                    <button onclick="exitGameArena()" class="px-3.5 py-2.5 rounded-2xl bg-rose-500 hover:bg-rose-600 text-white font-extrabold text-xs sm:text-sm shadow btn-3d">
                        ✕ Keluar
                    </button>
                </div>
            </div>

            <!-- Area Konten Game -->
            <div id="arena-body" class="p-4 sm:p-7 flex-1 overflow-y-auto flex flex-col justify-center items-center bg-slate-50">
                <!-- Konten mini-game dirender dinamis di sini -->
            </div>
        </div>
    </section>

    <!-- ==================== SCRIPT UTAMA APLIKASI ==================== -->
    <script>
        // =====================================================================
        // 1. EFEK SUARA SINTETIS WEB AUDIO API (Tanpa File Audio Eksternal)
        // =====================================================================
        const SFX = {
            ctx: null,
            muted: false,
            init() {
                if (!this.ctx) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    if (AudioCtx) this.ctx = new AudioCtx();
                }
                if (this.ctx && this.ctx.state === 'suspended') {
                    this.ctx.resume();
                }
            },
            playTone(freq, type = 'sine', duration = 0.14, volume = 0.16, delay = 0) {
                if (this.muted) return;
                try {
                    this.init();
                    if (!this.ctx) return;
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = type;
                    osc.frequency.setValueAtTime(freq, this.ctx.currentTime + delay);
                    gain.gain.setValueAtTime(volume, this.ctx.currentTime + delay);
                    gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + delay + duration);
                    osc.connect(gain);
                    gain.connect(this.ctx.destination);
                    osc.start(this.ctx.currentTime + delay);
                    osc.stop(this.ctx.currentTime + delay + duration);
                } catch (e) {}
            },
            click() {
                this.playTone(540, 'triangle', 0.08, 0.12);
            },
            correct() {
                this.playTone(523.25, 'sine', 0.12, 0.18, 0);
                this.playTone(659.25, 'sine', 0.12, 0.18, 0.08);
                this.playTone(783.99, 'sine', 0.22, 0.2, 0.16);
            },
            wrong() {
                this.playTone(230, 'sawtooth', 0.16, 0.14, 0);
                this.playTone(175, 'sawtooth', 0.22, 0.14, 0.12);
            },
            win() {
                [523.25, 659.25, 783.99, 1046.5].forEach((f, idx) => {
                    this.playTone(f, 'triangle', 0.22, 0.2, idx * 0.1);
                });
            }
        };

        function toggleMute() {
            SFX.muted = !SFX.muted;
            const dBtn = document.getElementById('mute-btn-desktop');
            const mBtn = document.getElementById('mute-btn-mobile');
            if (dBtn) dBtn.innerHTML = SFX.muted ? '<span>🔇</span> <span>Efek Suara: MATI</span>' : '<span>🔊</span> <span>Efek Suara: AKTIF</span>';
            if (mBtn) mBtn.textContent = SFX.muted ? '🔇' : '🔊';
            if (!SFX.muted) SFX.click();
        }

        // =====================================================================
        // 2. KATEGORI MATA PELAJARAN & KATALOG 9 MINI-GAME
        // =====================================================================
        const SUBJECT_CATEGORIES = [
            { id: 'Semua', label: 'Semua', icon: '🌟' },
            { id: 'Puzzle Kata (S-P-O)', label: 'Puzzle Kata (S-P-O)', icon: '🧩' },
            { id: 'Numerasi', label: 'Numerasi', icon: '🔢' },
            { id: 'Literasi', label: 'Literasi', icon: '📖' },
            { id: 'Bahasa Inggris', label: 'Bahasa Inggris', icon: '🐝' },
            { id: 'Agama Kristen', label: 'Agama Kristen', icon: '✝️' },
            { id: 'Agama Islam', label: 'Agama Islam', icon: '🕌' },
            { id: 'Logika', label: 'Logika', icon: '🧠' },
            { id: 'Ice Breaking', label: 'Ice Breaking', icon: '🎯' }
        ];

        const GAMES_DATA = [
            {
                id: 'puzzle-spo',
                title: 'PUZZLE KALIMAT S-P-O',
                subtitle: 'Susun Kata ke Kotak Subjek (S), Predikat (P), & Objek (O)!',
                categories: ['Puzzle Kata (S-P-O)', 'Literasi'],
                primaryCategory: 'Puzzle Kata (S-P-O)',
                jenjang: ['JUNIOR', 'UMUM'],
                badge: 'HOT!',
                gradient: 'from-fuchsia-600 via-pink-600 to-rose-600',
                icon: '🧩',
                engine: 'spo_puzzle'
            },
            {
                id: 'gebuk-guling-math',
                title: 'GEBUK GULING MATEMATIKA',
                subtitle: 'Adu Cepat Berhitung Operasi Bilangan di Atas Bambu!',
                categories: ['Numerasi'],
                primaryCategory: 'Numerasi',
                jenjang: ['JUNIOR', 'UMUM'],
                badge: 'HOT!',
                gradient: 'from-red-600 via-rose-600 to-amber-600',
                icon: '🧮',
                engine: 'math_speed'
            },
            {
                id: 'kata-gol-literasi',
                title: 'KATA GOL! LITERASI',
                subtitle: 'Susun Kata Menjadi Kalimat Utuh & Cetak Gol ke Gawang!',
                categories: ['Literasi', 'Puzzle Kata (S-P-O)'],
                primaryCategory: 'Literasi',
                jenjang: ['JUNIOR', 'UMUM'],
                badge: 'HOT!',
                gradient: 'from-emerald-800 via-green-700 to-teal-700',
                icon: '⚽',
                engine: 'kata_gol'
            },
            {
                id: 'bee-english-arena',
                title: 'BEE ENGLISH ARENA',
                subtitle: 'Kuis Kosakata & Percakapan Bahasa Inggris Interaktif SD!',
                categories: ['Bahasa Inggris'],
                primaryCategory: 'Bahasa Inggris',
                jenjang: ['JUNIOR', 'UMUM'],
                badge: 'HOT!',
                gradient: 'from-amber-600 via-orange-500 to-yellow-500',
                icon: '🐝',
                engine: 'quiz_english'
            },
            {
                id: 'pelita-kasih-kristen',
                title: 'PELITA KASIH (AGAMA KRISTEN)',
                subtitle: 'Kuis Kisah Alkitab, Tokoh Iman, Doa & Kasih Sesama!',
                categories: ['Agama Kristen'],
                primaryCategory: 'Agama Kristen',
                jenjang: ['JUNIOR', 'UMUM'],
                badge: 'HOT!',
                gradient: 'from-sky-600 via-blue-600 to-indigo-700',
                icon: '✝️',
                engine: 'quiz_kristen'
            },
            {
                id: 'cahaya-iman-islam',
                title: 'CAHAYA IMAN (AGAMA ISLAM)',
                subtitle: 'Kuis Rukun Iman, Rukun Islam, Kisah Nabi & Akhlak Mulia!',
                categories: ['Agama Islam'],
                primaryCategory: 'Agama Islam',
                jenjang: ['JUNIOR', 'UMUM'],
                badge: 'HOT!',
                gradient: 'from-teal-600 via-emerald-600 to-green-700',
                icon: '🕌',
                engine: 'quiz_islam'
            },
            {
                id: 'ketapel-sakti-logika',
                title: 'KETAPEL SAKTI LOGIKA',
                subtitle: 'Bidik Pola Gambar, Deret Angka & Teka-Teki Logika SD!',
                categories: ['Logika'],
                primaryCategory: 'Logika',
                jenjang: ['JUNIOR', 'UMUM'],
                badge: 'HOT!',
                gradient: 'from-amber-800 via-yellow-700 to-orange-700',
                icon: '🏹',
                engine: 'quiz_logika'
            },
            {
                id: 'porogapit-numeriq',
                title: 'POROGAPIT & NUMERIQ ARENA',
                subtitle: 'Tantangan Pembagian, Pecahan Sederhana & Nilai Tempat!',
                categories: ['Numerasi'],
                primaryCategory: 'Numerasi',
                jenjang: ['JUNIOR', 'UMUM'],
                badge: 'HOT!',
                gradient: 'from-indigo-600 via-purple-600 to-violet-700',
                icon: '📐',
                engine: 'quiz_numeriq'
            },
            {
                id: 'tebak-cepat-icebreaking',
                title: 'TEBAK CEPAT ICE BREAKING',
                subtitle: 'Tebak-Tebakan Seru Penyegar Suasana Kelas di Depan PID!',
                categories: ['Ice Breaking'],
                primaryCategory: 'Ice Breaking',
                jenjang: ['JUNIOR', 'UMUM'],
                badge: 'HOT!',
                gradient: 'from-cyan-600 via-sky-600 to-blue-600',
                icon: '🎯',
                engine: 'quiz_icebreaking'
            }
        ];

        // =====================================================================
        // 3. STATE PORTAL & LOGIKA LOGIN
        // =====================================================================
        let state = {
            playerName: '',
            selectedClass: '1',       // '1'..'6'
            activeJenjang: 'ALL',     // 'ALL' | 'JUNIOR' (1-3) | 'UMUM' (4-6)
            activeSubject: 'Semua',
            totalStars: 0,
            journal: []
        };

        let chosenLoginClass = '1';

        function initLoginUI() {
            const grid = document.getElementById('login-class-grid');
            grid.innerHTML = '';
            for (let c = 1; c <= 6; c++) {
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.id = `login-class-btn-${c}`;
                btn.onclick = () => selectLoginClass(String(c));
                btn.className = `py-3 rounded-2xl font-extrabold text-sm sm:text-base border-2 transition ${
                    c === 1
                        ? 'bg-[#0b1f5e] text-white border-[#0b1f5e] shadow-md scale-105'
                        : 'bg-slate-50 text-slate-700 border-slate-200 hover:border-blue-400'
                }`;
                btn.textContent = `Kelas ${c}`;
                grid.appendChild(btn);
            }
        }

        function selectLoginClass(cls) {
            SFX.click();
            chosenLoginClass = cls;
            for (let c = 1; c <= 6; c++) {
                const btn = document.getElementById(`login-class-btn-${c}`);
                if (String(c) === cls) {
                    btn.className = 'py-3 rounded-2xl font-extrabold text-sm sm:text-base border-2 transition bg-[#0b1f5e] text-white border-[#0b1f5e] shadow-md scale-105';
                } else {
                    btn.className = 'py-3 rounded-2xl font-extrabold text-sm sm:text-base border-2 transition bg-slate-50 text-slate-700 border-slate-200 hover:border-blue-400';
                }
            }
        }

        function quickGuestLogin() {
            SFX.click();
            const guestNames = ['Tamu Ceria', 'Kelompok Garuda', 'Bintang Oekiu', 'Tim Juara', 'Siswa Hebat'];
            document.getElementById('player-name-input').value = guestNames[Math.floor(Math.random() * guestNames.length)];
            handleLogin();
        }

        function handleLogin() {
            const nameVal = document.getElementById('player-name-input').value.trim();
            if (!nameVal) {
                SFX.wrong();
                showToast('Masukkan Nama Siswa atau klik Mode Tamu Cepat!', 'error');
                document.getElementById('player-name-input').focus();
                return;
            }

            SFX.correct();
            state.playerName = nameVal;
            state.selectedClass = chosenLoginClass;
            state.activeJenjang = parseInt(chosenLoginClass, 10) <= 3 ? 'JUNIOR' : 'UMUM';

            document.getElementById('login-screen').classList.add('hidden');
            document.getElementById('portal-dashboard').classList.remove('hidden');

            syncPlayerDisplay();
            renderSubjectFilterBar();
            setJenjangFilter(state.activeJenjang);
            initQrCodeWidgets();
            showToast(`Selamat datang, ${state.playerName} (Kelas ${state.selectedClass})!`);
        }

        function logoutToLogin() {
            SFX.click();
            document.getElementById('portal-dashboard').classList.add('hidden');
            document.getElementById('login-screen').classList.remove('hidden');
        }

        function syncPlayerDisplay() {
            const label = `${state.playerName} • Kelas ${state.selectedClass}`;
            document.getElementById('sidebar-active-student').textContent = `${state.playerName} (Kls ${state.selectedClass})`;
            document.getElementById('header-player-badge').textContent = label;
            document.getElementById('header-stars-badge').textContent = `⭐ ${state.totalStars}`;
        }

        // =====================================================================
        // 4. QR CODE WIDGET (SIDEBAR & MODAL POPUP)
        // =====================================================================
        let qrReady = false;
        function initQrCodeWidgets() {
            if (qrReady) return;
            const url = window.location.href;
            document.getElementById('current-url-text').textContent = url;
            try {
                new QRCode(document.getElementById('sidebar-qrcode'), {
                    text: url,
                    width: 132,
                    height: 132,
                    colorDark: '#0b1f5e',
                    colorLight: '#ffffff',
                    correctLevel: QRCode.CorrectLevel.M
                });
                new QRCode(document.getElementById('modal-qrcode'), {
                    text: url,
                    width: 230,
                    height: 230,
                    colorDark: '#0b1f5e',
                    colorLight: '#ffffff',
                    correctLevel: QRCode.CorrectLevel.M
                });
                qrReady = true;
            } catch (err) {}
        }

        function openQrModal() {
            SFX.click();
            document.getElementById('qr-modal').classList.remove('hidden');
        }
        function closeQrModal() {
            SFX.click();
            document.getElementById('qr-modal').classList.add('hidden');
        }

        // =====================================================================
        // 5. FILTER JENJANG & KATEGORI MATA PELAJARAN
        // =====================================================================
        function setJenjangFilter(jenjangKey) {
            SFX.click();
            state.activeJenjang = jenjangKey;
            ['ALL', 'JUNIOR', 'UMUM'].forEach(key => {
                const btn = document.getElementById(`jenjang-btn-${key}`);
                if (!btn) return;
                if (key === jenjangKey) {
                    btn.className = 'jenjang-btn w-full py-2.5 px-3 rounded-2xl font-extrabold text-xs flex items-center justify-between transition bg-[#0b1f5e] text-white shadow';
                } else {
                    btn.className = 'jenjang-btn w-full py-2.5 px-3 rounded-2xl font-extrabold text-xs flex items-center justify-between transition bg-slate-100 text-slate-700 hover:bg-blue-50';
                }
            });
            renderGamesCatalog();
        }

        function selectSubjectFilter(subjectId) {
            SFX.click();
            state.activeSubject = subjectId;
            renderSubjectFilterBar();
            renderGamesCatalog();
        }

        function renderSubjectFilterBar() {
            const bar = document.getElementById('subject-filter-bar');
            bar.innerHTML = '';
            SUBJECT_CATEGORIES.forEach(cat => {
                const active = state.activeSubject === cat.id;
                const btn = document.createElement('button');
                btn.onclick = () => selectSubjectFilter(cat.id);
                btn.className = `px-4 py-2.5 rounded-full font-extrabold text-xs sm:text-sm whitespace-nowrap flex items-center gap-2 transition shadow-sm shrink-0 ${
                    active
                        ? 'bg-[#0b1f5e] text-white shadow-md scale-[1.02]'
                        : 'bg-white text-slate-700 hover:bg-blue-50 border border-slate-200'
                }`;
                btn.innerHTML = `<span>${cat.icon}</span><span>${cat.label}</span>`;
                bar.appendChild(btn);
            });
        }

        function renderGamesCatalog() {
            const grid = document.getElementById('games-grid');
            grid.innerHTML = '';

            const filtered = GAMES_DATA.filter(g => {
                const matchSubject = state.activeSubject === 'Semua' || g.categories.includes(state.activeSubject);
                const matchJenjang = state.activeJenjang === 'ALL' || g.jenjang.includes(state.activeJenjang);
                return matchSubject && matchJenjang;
            });

            const jenjangText = state.activeJenjang === 'ALL' ? 'Semua Kelas (1–6)' :
                                state.activeJenjang === 'JUNIOR' ? 'Kelas 1–3 (Junior)' : 'Kelas 4–6 (Umum)';
            document.getElementById('grid-status-title').textContent = `${state.activeSubject} • ${jenjangText}`;
            document.getElementById('game-count-pill').textContent = `${filtered.length} Game`;

            filtered.forEach(game => {
                const card = document.createElement('div');
                card.className = `game-card rounded-3xl p-5 bg-gradient-to-br ${game.gradient} text-white shadow-lg flex flex-col justify-between relative overflow-hidden border-2 border-white/30`;

                card.innerHTML = `
                    <div class="absolute -right-8 -bottom-8 w-32 h-32 bg-white/10 rounded-full pointer-events-none"></div>

                    <!-- Baris Atas: Tombol Bagikan, Ikon Game, Badge HOT! -->
                    <div class="flex items-start justify-between gap-2 relative z-10">
                        <button onclick="copyShareGame('${game.title}', '${game.primaryCategory}')" title="Bagikan Info Game"
                            class="w-9 h-9 rounded-full bg-white/20 hover:bg-white/35 backdrop-blur-sm flex items-center justify-center transition">
                            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M8.684 13.342C8.886 12.938 9 12.482 9 12c0-.482-.114-.938-.316-1.342m0 2.684a3 3 0 110-2.684m0 2.684l6.632 3.316m-6.632-6l6.632-3.316m0 0a3 3 0 105.367-2.684 3 3 0 00-5.367 2.684zm0 9.316a3 3 0 105.368 2.684 3 3 0 00-5.368-2.684z"/>
                            </svg>
                        </button>

                        <div class="w-16 h-16 rounded-full bg-white/25 backdrop-blur-md border-2 border-white/50 flex items-center justify-center text-4xl shadow-inner animate-float">
                            ${game.icon}
                        </div>

                        <span class="px-2.5 py-1 rounded-full bg-gradient-to-r from-orange-500 to-amber-500 border border-white text-[10px] font-extrabold tracking-wider shadow-sm">
                            ${game.badge}
                        </span>
                    </div>

                    <!-- Judul & Subjudul Kartu -->
                    <div class="text-center my-4 relative z-10">
                        <span class="inline-block px-2.5 py-0.5 rounded-full bg-black/25 text-[11px] font-extrabold text-white/95 mb-2">
                            ${game.primaryCategory}
                        </span>
                        <h3 class="text-lg sm:text-xl font-extrabold tracking-tight leading-snug drop-shadow-sm">
                            ${game.title}
                        </h3>
                        <p class="text-xs text-white/90 mt-1 line-clamp-2 font-semibold">
                            ${game.subtitle}
                        </p>
                    </div>

                    <!-- Tombol MAIN -->
                    <div class="relative z-10">
                        <button onclick="openGameArena('${game.id}')"
                            class="w-full py-2.5 rounded-2xl bg-white/25 hover:bg-white/35 text-white backdrop-blur-sm border border-white/45 font-extrabold text-sm tracking-wider uppercase shadow btn-3d">
                            MAIN
                        </button>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function copyShareGame(title, category) {
            SFX.click();
            const msg = `Ayo main "${title}" (${category}) di Portal Edukasi SD Negeri Oekiu - Dikson Toy!`;
            const el = document.createElement('textarea');
            el.value = msg;
            document.body.appendChild(el);
            el.select();
            document.execCommand('copy');
            document.body.removeChild(el);
            showToast('Info game disalin ke papan klip!');
        }

        // =====================================================================
        // 6. BANK SOAL KAYA UNTUK SEMUA 9 MINI-GAME (KELAS 1-3 & KELAS 4-6)
        // =====================================================================

        // --- DATA GAME 1: PUZZLE KALIMAT S-P-O (8 soal Junior, 8 soal Umum) ---
        const SPO_DATA = {
            JUNIOR: [
                { s: 'Ibu', p: 'memasak', o: 'sayur', hint: 'Pelaku (Subjek) adalah Ibu.' },
                { s: 'Adik', p: 'minum', o: 'susu', hint: 'Susun pelaku (S), kegiatan (P), lalu benda (O).' },
                { s: 'Budi', p: 'membaca', o: 'buku', hint: 'Budi melakukan kegiatan membaca.' },
                { s: 'Kucing', p: 'menangkap', o: 'tikus', hint: 'Hewan pelaku diletakkan di kotak Subjek (S).' },
                { s: 'Siti', p: 'menyiram', o: 'bunga', hint: 'Siti (S) + menyiram (P) + bunga (O).' },
                { s: 'Ayah', p: 'mencuci', o: 'motor', hint: 'Kata kerja mencuci berada di kotak Predikat (P).' },
                { s: 'Edo', p: 'menendang', o: 'bola', hint: 'Bola adalah benda yang dikenai tindakan (Objek).' },
                { s: 'Rina', p: 'menulis', o: 'surat', hint: 'Rina adalah Subjek (S).' }
            ],
            UMUM: [
                { s: 'Siswa SD Negeri Oekiu', p: 'membersihkan', o: 'halaman sekolah', hint: 'Kelompok kata pelaku diletakkan di Subjek (S).' },
                { s: 'Petani', p: 'menanam', o: 'padi unggul', hint: 'Kata kerja berawalan me- menempati Predikat (P).' },
                { s: 'Pak Dikson', p: 'membimbing', o: 'para siswa', hint: 'Siapa yang membimbing? Letakkan di Subjek (S).' },
                { s: 'Nelayan', p: 'menjaring', o: 'ikan segar', hint: 'Ikan segar adalah sasaran tindakan (Objek).' },
                { s: 'Tumbuhan hijau', p: 'menyerap', o: 'cahaya matahari', hint: 'Susun struktur kalimat aktif S - P - O.' },
                { s: 'Pustakawan', p: 'merapikan', o: 'rak buku', hint: 'Pelaku pekerjaan menjadi Subjek (S).' },
                { s: 'Dokter', p: 'memeriksa', o: 'kesehatan pasien', hint: 'Susun pelaku, tindakan, lalu sasaran.' },
                { s: 'Regu piket', p: 'menyapu', o: 'lantai kelas', hint: 'Lantai kelas merupakan Objek (O).' }
            ]
        };

        // --- DATA GAME 3: KATA GOL! LITERASI (8 soal Junior, 8 soal Umum) ---
        const KATA_GOL_DATA = {
            JUNIOR: [
                { words: ['Saya', 'rajin', 'belajar', 'membaca'], hint: 'Kalimat tentang kebiasaan belajar' },
                { words: ['Ibu', 'pergi', 'ke', 'pasar'], hint: 'Kegiatan Ibu di pagi hari' },
                { words: ['Ani', 'mencuci', 'tangan', 'bersih'], hint: 'Menjaga kebersihan diri' },
                { words: ['Burung', 'terbang', 'tinggi', 'di langit'], hint: 'Hewan yang bersayap' },
                { words: ['Ayah', 'membaca', 'koran', 'pagi'], hint: 'Kegiatan Ayah di teras' },
                { words: ['Kami', 'bermain', 'bola', 'bersama'], hint: 'Bermain rukun dengan teman' },
                { words: ['Bunga', 'mawar', 'berwarna', 'merah'], hint: 'Ciri-ciri bunga di taman' },
                { words: ['Adik', 'tidur', 'nyenyak', 'di kamar'], hint: 'Istirahat di malam hari' }
            ],
            UMUM: [
                { words: ['Siswa', 'SD Negeri Oekiu', 'rajin', 'menjaga', 'kebersihan'], hint: 'Sikap terpuji di lingkungan sekolah' },
                { words: ['Membaca', 'buku', 'dapat', 'menambah', 'wawasan', 'ilmu'], hint: 'Manfaat gemar membaca' },
                { words: ['Gotong royong', 'membuat', 'pekerjaan', 'berat', 'menjadi', 'ringan'], hint: 'Nilai kerja sama di masyarakat' },
                { words: ['Kita', 'harus', 'saling', 'menghormati', 'antar', 'sesama'], hint: 'Hidup rukun dalam keberagaman' },
                { words: ['Pohon', 'di hutan', 'berfungsi', 'mencegah', 'bencana', 'banjir'], hint: 'Manfaat kelestarian alam' },
                { words: ['Disiplin', 'waktu', 'adalah', 'kunci', 'meraih', 'prestasi'], hint: 'Kebiasaan baik pelajar' },
                { words: ['Bahasa Indonesia', 'merupakan', 'bahasa', 'persatuan', 'bangsa'], hint: 'Makna Sumpah Pemuda' },
                { words: ['Hemat', 'energi', 'listrik', 'membantu', 'menjaga', 'bumi'], hint: 'Perilaku peduli lingkungan' }
            ]
        };

        // --- DATA GAME 4: BEE ENGLISH ARENA (8 soal Junior, 8 soal Umum) ---
        const ENGLISH_DATA = {
            JUNIOR: [
                { q: 'What is the English word for "Apel"?', opts: ['Apple', 'Banana', 'Orange', 'Grape'], ans: 0 },
                { q: '"Book" dalam Bahasa Indonesia artinya...', opts: ['Pensil', 'Buku', 'Tas', 'Meja'], ans: 1 },
                { q: 'What color is the sky (langit)?', opts: ['Red', 'Green', 'Blue', 'Black'], ans: 2 },
                { q: 'Hewan berkaki empat yang mengeong dalam Bahasa Inggris adalah...', opts: ['Dog', 'Bird', 'Fish', 'Cat'], ans: 3 },
                { q: 'Angka "Five" artinya adalah...', opts: ['Tiga', 'Empat', 'Lima', 'Enam'], ans: 2 },
                { q: '"Good Morning" diucapkan pada waktu...', opts: ['Pagi hari', 'Sore hari', 'Malam hari', 'Tengah malam'], ans: 0 },
                { q: 'Bahasa Inggris dari "Pensil" adalah...', opts: ['Ruler', 'Eraser', 'Pencil', 'Chair'], ans: 2 },
                { q: '"Thank you" artinya adalah...', opts: ['Sama-sama', 'Terima kasih', 'Permisi', 'Selamat tidur'], ans: 1 }
            ],
            UMUM: [
                { q: 'Bahasa Inggris dari "Guru" adalah...', opts: ['Student', 'Teacher', 'Doctor', 'Farmer'], ans: 1 },
                { q: 'Complete the sentence: "She ___ to school every day."', opts: ['go', 'goes', 'going', 'gone'], ans: 1 },
                { q: 'What is the day after Wednesday?', opts: ['Tuesday', 'Thursday', 'Friday', 'Monday'], ans: 1 },
                { q: '"Library" is a place where students can read...', opts: ['Books', 'Shoes', 'Trees', 'Cars'], ans: 0 },
                { q: 'Translate into Indonesian: "We must keep our school clean."', opts: ['Kita harus menjaga sekolah kita tetap bersih.', 'Kita harus pulang ke rumah.', 'Sekolah kita sangat besar.', 'Kami bermain di halaman.'], ans: 0 },
                { q: 'Which one is a profession (pekerjaan)?', opts: ['Elephant', 'Nurse', 'Mountain', 'Window'], ans: 1 },
                { q: 'Opposite (lawan kata) of "Big" is...', opts: ['Tall', 'Fast', 'Small', 'Long'], ans: 2 },
                { q: '"Twelve plus eight equals..."', opts: ['Eighteen', 'Nineteen', 'Twenty', 'Thirty'], ans: 2 }
            ]
        };

        // --- DATA GAME 5: PELITA KASIH - AGAMA KRISTEN (8 soal Junior, 8 soal Umum) ---
        const KRISTEN_DATA = {
            JUNIOR: [
                { q: 'Siapakah yang menciptakan langit, bumi, dan seluruh makhluk hidup?', opts: ['Tuhan Allah', 'Nabi Nuh', 'Raja Daud', 'Musa'], ans: 0 },
                { q: 'Kitab suci umat Kristen adalah...', opts: ['Weda', 'Alkitab', 'Tripitaka', 'Zabur'], ans: 1 },
                { q: 'Tuhan Yesus lahir di kota...', opts: ['Yerusalem', 'Nazaret', 'Betlehem', 'Galilea'], ans: 2 },
                { q: 'Siapakah nama ibu Tuhan Yesus?', opts: ['Maria', 'Marta', 'Sara', 'Ribka'], ans: 0 },
                { q: 'Sebelum makan dan tidur, anak Kristen sebaiknya...', opts: ['Langsung tidur', 'Berdoa mengucap syukur', 'Bermain dulu', 'Berdiam diri'], ans: 1 },
                { q: 'Siapakah yang membuat bahtera besar saat air bah datang?', opts: ['Nuh', 'Daniel', 'Yusuf', 'Simson'], ans: 0 },
                { q: 'Jika ada teman yang jatuh di halaman sekolah, sikap kasih kita adalah...', opts: ['Menertawakannya', 'Segera menolongnya', 'Membiarkannya', 'Memarahinya'], ans: 1 },
                { q: 'Hari raya untuk memperingati kelahiran Tuhan Yesus disebut...', opts: ['Paskah', 'Natal', 'Pentakosta', 'Kenaikan'], ans: 1 }
            ],
            UMUM: [
                { q: 'Hukum kasih yang utama mengajarkan kita untuk mengasihi Tuhan Allah dan...', opts: ['Diri sendiri saja', 'Sesama manusia seperti diri sendiri', 'Harta benda', 'Teman satu kelas saja'], ans: 1 },
                { q: 'Gembala muda yang mengalahkan raksasa Goliat dengan iman kepada Tuhan adalah...', opts: ['Salomo', 'Daud', 'Samuel', 'Yosua'], ans: 1 },
                { q: 'Siapakah nabi yang dipakai Tuhan untuk memimpin bangsa Israel keluar dari Mesir?', opts: ['Musa', 'Elia', 'Yesaya', 'Yeremia'], ans: 0 },
                { q: 'Doa yang diajarkan langsung oleh Tuhan Yesus kepada murid-murid-Nya adalah...', opts: ['Doa Bapa Kami', 'Doa Syafaat', 'Doa Makan', 'Doa Malam'], ans: 0 },
                { q: 'Hari raya kebangkitan Tuhan Yesus dari kematian diperingati sebagai hari...', opts: ['Natal', 'Jumat Agung', 'Paskah', 'Kenaikan'], ans: 2 },
                { q: 'Buah Roh menurut Galatia 5:22–23 diawali dengan...', opts: ['Kemarahan', 'Kasih, sukacita, damai sejahtera', 'Kesombongan', 'Kekayaan'], ans: 1 },
                { q: 'Siapakah tokoh Alkitab yang tetap setia berdoa meski dimasukkan ke gua singa?', opts: ['Daniel', 'Yunus', 'Petrus', 'Zakeus'], ans: 0 },
                { q: 'Wujud mengasihi sesama di lingkungan SD Negeri Oekiu adalah...', opts: ['Memilih-milih teman', 'Hidup rukun, jujur, dan saling membantu', 'Mengejek teman yang salah', 'Bermain sendiri'], ans: 1 }
            ]
        };

        // --- DATA GAME 6: CAHAYA IMAN - AGAMA ISLAM (8 soal Junior, 8 soal Umum) ---
        const ISLAM_DATA = {
            JUNIOR: [
                { q: 'Kitab suci umat Islam adalah...', opts: ['Injil', 'Taurat', 'Al-Qur\'an', 'Zabur'], ans: 2 },
                { q: 'Jumlah Rukun Islam ada berapa perkara?', opts: ['3', '4', '5', '6'], ans: 2 },
                { q: 'Sebelum memulai belajar dan makan, kita membaca...', opts: ['Alhamdulillah', 'Bismillahirrahmanirrahim', 'Subhanallah', 'Allahu Akbar'], ans: 1 },
                { q: 'Nabi terakhir dan teladan bagi umat Islam adalah...', opts: ['Nabi Ibrahim AS', 'Nabi Musa AS', 'Nabi Isa AS', 'Nabi Muhammad SAW'], ans: 3 },
                { q: 'Shalat wajib dalam sehari semalam dilaksanakan sebanyak...', opts: ['3 waktu', '4 waktu', '5 waktu', '6 waktu'], ans: 2 },
                { q: 'Ucapan syukur ketika mendapat nilai bagus atau selesai makan adalah...', opts: ['Alhamdulillah', 'Innalillahi', 'Astaghfirullah', 'MasyaAllah'], ans: 0 },
                { q: 'Rukun Iman yang pertama adalah iman kepada...', opts: ['Malaikat', 'Allah SWT', 'Kitab-kitab', 'Hari Kiamat'], ans: 1 },
                { q: 'Menghormati orang tua dan guru adalah contoh perilaku...', opts: ['Akhlak terpuji', 'Akhlak tercela', 'Perbuatan sia-sia', 'Sombong'], ans: 0 }
            ],
            UMUM: [
                { q: 'Bulan suci tempat umat Islam diwajibkan melaksanakan ibadah puasa adalah...', opts: ['Muharram', 'Ramadhan', 'Syawal', 'Dzulhijjah'], ans: 1 },
                { q: 'Arah kiblat umat Islam di seluruh dunia saat shalat menghadap ke...', opts: ['Masjid Nabawi', 'Ka\'bah di Mekah', 'Gunung Uhud', 'Madinah'], ans: 1 },
                { q: 'Surah pertama dalam Al-Qur\'an yang wajib dibaca pada setiap rakaat shalat adalah...', opts: ['Al-Ikhlas', 'An-Nas', 'Al-Fatihah', 'Al-Falaq'], ans: 2 },
                { q: 'Zakat yang wajib dikeluarkan umat Islam menjelang Hari Raya Idul Fitri disebut...', opts: ['Zakat Mal', 'Zakat Fitrah', 'Sedekah Jariyah', 'Infak'], ans: 1 },
                { q: 'Sifat wajib bagi rasul "Siddiq" memiliki arti...', opts: ['Dapat dipercaya', 'Benar / Jujur', 'Menyampaikan', 'Cerdas'], ans: 1 },
                { q: 'Nabi yang diberi mukjizat dapat membelah lautan dengan tongkat atas izin Allah adalah...', opts: ['Nabi Nuh AS', 'Nabi Musa AS', 'Nabi Sulaiman AS', 'Nabi Yunus AS'], ans: 1 },
                { q: 'Hukum melaksanakan shalat fardhu lima waktu bagi muslim yang baligh adalah...', opts: ['Sunnah', 'Mubah', 'Fardhu \'Ain (Wajib)', 'Makruh'], ans: 2 },
                { q: 'Salah satu hikmah berpuasa di bulan Ramadhan adalah melatih...', opts: ['Sifat boros', 'Kesabaran dan kepedulian sosial', 'Kemalasan', 'Amarahlah'], ans: 1 }
            ]
        };

        // --- DATA GAME 7: KETAPEL SAKTI LOGIKA (8 soal Junior, 8 soal Umum) ---
        const LOGIKA_DATA = {
            JUNIOR: [
                { q: 'Lanjutkan pola gambar berikut: 🍎 🍌 🍎 🍌 🍎 ...', opts: ['🍎', '🍌', '🍇', '🍉'], ans: 1 },
                { q: 'Lengkapi deret angka: 2, 4, 6, 8, ...', opts: ['9', '10', '11', '12'], ans: 1 },
                { q: 'Benda manakah yang BUKAN kelompok buah-buahan?', opts: ['Mangga', 'Jeruk', 'Pensil', 'Pepaya'], ans: 2 },
                { q: 'Jika hari ini hari Senin, maka besok adalah hari...', opts: ['Minggu', 'Selasa', 'Rabu', 'Kamis'], ans: 1 },
                { q: 'Lanjutkan pola bentuk: 🔵 🔺 🔵 🔺 🔵 ...', opts: ['🔵', '🟩', '🔺', '⭐'], ans: 2 },
                { q: 'Hewan mana yang paling tinggi badannya?', opts: ['Kucing', 'Kelinci', 'Jerapah', 'Ayam'], ans: 2 },
                { q: 'Lengkapi deret angka mundur: 10, 9, 8, 7, ...', opts: ['5', '6', '8', '9'], ans: 1 },
                { q: 'Mana yang lebih berat: 1 kg kapas atau 1 kg batu?', opts: ['1 kg batu', '1 kg kapas', 'Sama beratnya (1 kg)', 'Tidak bisa ditimbang'], ans: 2 }
            ],
            UMUM: [
                { q: 'Lengkapi deret bilangan: 3, 6, 12, 24, ...', opts: ['30', '36', '48', '42'], ans: 2 },
                { q: 'Andi lebih tinggi dari Budi. Budi lebih tinggi dari Ciko. Siapa yang paling pendek?', opts: ['Andi', 'Budi', 'Ciko', 'Sama tinggi'], ans: 2 },
                { q: 'Lanjutkan pola huruf: A, C, E, G, ...', opts: ['H', 'I', 'J', 'K'], ans: 1 },
                { q: 'Jika semua burung memiliki sayap, dan merpati adalah burung, maka...', opts: ['Merpati tidak bersayap', 'Merpati memiliki sayap', 'Merpati adalah ikan', 'Semua hewan bisa terbang'], ans: 1 },
                { q: 'Lengkapi deret: 1, 4, 9, 16, ...', opts: ['20', '24', '25', '30'], ans: 2 },
                { q: 'Sebuah jam menunjukkan pukul 09.00. Dua jam kemudian pukul...', opts: ['10.00', '11.00', '12.00', '07.00'], ans: 1 },
                { q: 'Manakah kata yang tidak termasuk kelompok alat transportasi?', opts: ['Perahu', 'Sepeda', 'Pesawat', 'Kompor'], ans: 3 },
                { q: 'Ada 5 burung di dahan pohon. 2 burung terbang pergi, lalu 1 datang lagi. Berapa burung di dahan sekarang?', opts: ['3', '4', '5', '6'], ans: 1 }
            ]
        };

        // --- DATA GAME 8: POROGAPIT & NUMERIQ ARENA (8 soal Junior, 8 soal Umum) ---
        const NUMERIQ_DATA = {
            JUNIOR: [
                { q: 'Nilai tempat angka 4 pada bilangan 47 adalah...', opts: ['Satuan', 'Puluhan', 'Ratusan', 'Ribuan'], ans: 1 },
                { q: '12 permen dibagi rata kepada 3 anak. Setiap anak mendapat...', opts: ['3 permen', '4 permen', '5 permen', '6 permen'], ans: 1 },
                { q: 'Bilangan yang terletak di antara 29 dan 31 adalah...', opts: ['28', '30', '32', '33'], ans: 1 },
                { q: 'Setengah dari 10 buah apel adalah...', opts: ['2 apel', '4 apel', '5 apel', '8 apel'], ans: 2 },
                { q: '3 puluhan + 6 satuan = ...', opts: ['63', '36', '9', '306'], ans: 1 },
                { q: '20 dibagi 4 sama dengan...', opts: ['4', '5', '6', '10'], ans: 1 },
                { q: 'Manakah bilangan yang paling besar?', opts: ['58', '85', '69', '74'], ans: 1 },
                { q: '15 buah jeruk dimasukkan ke 5 kantong sama banyak. Isi tiap kantong adalah...', opts: ['2 jeruk', '3 jeruk', '4 jeruk', '5 jeruk'], ans: 1 }
            ],
            UMUM: [
                { q: 'Hasil pembagian porogapit dari 144 ÷ 6 adalah...', opts: ['22', '24', '26', '28'], ans: 1 },
                { q: 'Bentuk pecahan paling sederhana dari 6/8 adalah...', opts: ['2/3', '3/4', '1/2', '4/5'], ans: 1 },
                { q: 'Nilai tempat angka 7 pada bilangan 3.745 adalah...', opts: ['Puluhan', 'Ratusan', 'Ribuan', 'Satuan'], ans: 1 },
                { q: 'Hasil dari 225 ÷ 9 adalah...', opts: ['15', '25', '35', '45'], ans: 1 },
                { q: 'Hasil dari 1/4 + 2/4 adalah...', opts: ['3/8', '3/4', '2/4', '1/2'], ans: 1 },
                { q: 'Sebuah pita sepanjang 180 cm dipotong menjadi 4 bagian sama panjang. Panjang tiap potongan adalah...', opts: ['40 cm', '45 cm', '50 cm', '55 cm'], ans: 1 },
                { q: 'Bentuk desimal dari pecahan 1/2 adalah...', opts: ['0,2', '0,25', '0,5', '1,2'], ans: 2 },
                { q: 'Hasil dari 312 ÷ 8 adalah...', opts: ['36', '38', '39', '41'], ans: 2 }
            ]
        };

        // --- DATA GAME 9: TEBAK CEPAT ICE BREAKING (8 soal Junior, 8 soal Umum) ---
        const ICEBREAKING_DATA = {
            JUNIOR: [
                { q: 'Aku berkulit berduri tajam, tapi daging buahku manis dan harum sekali. Buah apakah aku? 👑', opts: ['Semangka', 'Durian', 'Pisang', 'Salak'], ans: 1 },
                { q: 'Aku punya belalai panjang dan telinga lebar. Hewan apakah aku? 🐘', opts: ['Jerapah', 'Gajah', 'Kuda', 'Rusa'], ans: 1 },
                { q: 'Pekerjaanku mengajar siswa membaca dan berhitung di sekolah. Siapakah aku?', opts: ['Dokter', 'Guru', 'Nelayan', 'Pilot'], ans: 1 },
                { q: 'Aku bersinar hangat di siang hari dan terbenam di sore hari. Apakah aku? ☀️', opts: ['Bulan', 'Matahari', 'Bintang', 'Pelangi'], ans: 1 },
                { q: 'Aku berleher sangat panjang dan suka makan daun di puncak pohon. Hewan apakah aku?', opts: ['Singa', 'Jerapah', 'Zebra', 'Kambing'], ans: 1 },
                { q: 'Aku dipakai di kepala untuk melindungi dari panas matahari dan hujan. Benda apakah aku?', opts: ['Sepatu', 'Topi', 'Kaus kaki', 'Tas'], ans: 1 },
                { q: 'Aku kendaraan roda dua yang dikayuh memakai kaki. Apakah aku? 🚲', opts: ['Mobil', 'Sepeda', 'Kapal', 'Pesawat'], ans: 1 },
                { q: 'Aku muncul di langit setelah hujan dengan 7 warna indah. Apakah aku? 🌈', opts: ['Awan mendung', 'Pelangi', 'Petir', 'Angin'], ans: 1 }
            ],
            UMUM: [
                { q: 'Semakin diisi, aku justru semakin ringan dan bisa terbang tinggi. Apakah aku?', opts: ['Ember air', 'Balon udara', 'Karung beras', 'Kotak kayu'], ans: 1 },
                { q: 'Aku punya banyak gigi, tetapi tidak pernah bisa menggigit atau makan. Benda apakah aku?', opts: ['Gergaji / Sisir', 'Buaya', 'Hiu', 'Gunting'], ans: 0 },
                { q: 'Aku selalu basah saat sedang mengeringkan badanmu setelah mandi. Apakah aku?', opts: ['Sabun', 'Handuk', 'Gayung', 'Sikat gigi'], ans: 1 },
                { q: 'Pekerjaanku mengemudikan pesawat terbang melintasi awan. Siapakah aku? ✈️', opts: ['Masinis', 'Nakhoda', 'Pilot', 'Sopir'], ans: 2 },
                { q: 'Aku memiliki jarum dan angka, selalu berjalan tanpa pernah lelah. Apakah aku? ⏰', opts: ['Kompas', 'Jam dinding', 'Penggaris', 'Termometer'], ans: 1 },
                { q: 'Jika aku diucapkan, maka aku langsung hilang dan tidak ada lagi. Apakah aku?', opts: ['Rahasia / Keheningan', 'Angin', 'Suara musik', 'Bayangan'], ans: 0 },
                { q: 'Aku punya kota tanpa rumah, hutan tanpa pohon, dan sungai tanpa air. Apakah aku?', opts: ['Peta / Globe', 'Lukisan', 'Televisi', 'Buku tulis'], ans: 0 },
                { q: 'Buah apa yang selalu membawa nama hari di dalam namanya?', opts: ['Apel', 'Rabutan (Rambutan)', 'Mangga', 'Anggur'], ans: 1 }
            ]
        };

        // =====================================================================
        // 7. ENGINE ARENA MINI-GAME INTERAKTIF
        // =====================================================================
        let session = {
            game: null,
            levelTier: 'JUNIOR', // 'JUNIOR' (Kelas 1-3) | 'UMUM' (Kelas 4-6)
            score: 0,
            timeLeft: 75,
            timerId: null,
            qIndex: 0,
            totalQ: 8
        };

        function getActiveLevelTier() {
            if (state.activeJenjang === 'JUNIOR') return 'JUNIOR';
            if (state.activeJenjang === 'UMUM') return 'UMUM';
            return parseInt(state.selectedClass, 10) <= 3 ? 'JUNIOR' : 'UMUM';
        }

        function openGameArena(gameId) {
            const game = GAMES_DATA.find(g => g.id === gameId);
            if (!game) return;

            SFX.click();
            const tier = getActiveLevelTier();

            session = {
                game: game,
                levelTier: tier,
                score: 0,
                timeLeft: 75,
                timerId: null,
                qIndex: 0,
                totalQ: 8
            };

            document.getElementById('arena-header').className = `px-5 py-4 bg-gradient-to-r ${game.gradient} text-white flex items-center justify-between gap-3 shrink-0`;
            document.getElementById('arena-icon').textContent = game.icon;
            document.getElementById('arena-title').textContent = game.title;
            document.getElementById('arena-level-pill').textContent = tier === 'JUNIOR' ? 'Kelas 1–3' : 'Kelas 4–6';
            document.getElementById('arena-subtitle').textContent = `${game.primaryCategory} • Pemain: ${state.playerName} (Kelas ${state.selectedClass})`;
            document.getElementById('arena-score').textContent = '0';
            document.getElementById('arena-timer').textContent = '75s';

            document.getElementById('game-arena-modal').classList.remove('hidden');

            clearInterval(session.timerId);
            session.timerId = setInterval(() => {
                session.timeLeft--;
                document.getElementById('arena-timer').textContent = `${session.timeLeft}s`;
                if (session.timeLeft <= 0) {
                    endGameSession('Waktu Habis!');
                }
            }, 1000);

            renderCurrentRound();
        }

        function exitGameArena() {
            SFX.click();
            clearInterval(session.timerId);
            document.getElementById('game-arena-modal').classList.add('hidden');
        }

        function endGameSession(headline = 'Permainan Selesai!') {
            clearInterval(session.timerId);
            SFX.win();

            const starsEarned = Math.max(1, Math.round(session.score / 20));
            state.totalStars += starsEarned;
            state.journal.unshift({
                player: state.playerName,
                classNum: state.selectedClass,
                gameTitle: session.game.title,
                category: session.game.primaryCategory,
                score: session.score,
                stars: starsEarned,
                time: new Date().toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' })
            });
            syncPlayerDisplay();

            document.getElementById('arena-body').innerHTML = `
                <div class="text-center max-w-md mx-auto animate-pop">
                    <div class="text-6xl mb-3">🏆</div>
                    <h3 class="text-3xl font-extrabold text-slate-800">${headline}</h3>
                    <p class="text-sm text-slate-500 font-semibold mt-1">
                        Luar biasa, <strong>${state.playerName}</strong> (Kelas ${state.selectedClass})!
                    </p>

                    <div class="my-6 bg-white rounded-3xl p-6 shadow-md border border-slate-200 grid grid-cols-2 gap-4">
                        <div>
                            <div class="text-xs font-extrabold text-slate-400 uppercase">Skor Akhir</div>
                            <div class="text-3xl font-extrabold text-[#0b1f5e] mt-1">${session.score}</div>
                        </div>
                        <div>
                            <div class="text-xs font-extrabold text-slate-400 uppercase">Bintang Diraih</div>
                            <div class="text-3xl font-extrabold text-amber-500 mt-1">+${starsEarned} ⭐</div>
                        </div>
                    </div>

                    <div class="flex flex-col sm:flex-row gap-3">
                        <button onclick="openGameArena('${session.game.id}')" class="flex-1 py-3.5 px-5 rounded-2xl bg-emerald-500 hover:bg-emerald-600 text-white font-extrabold text-sm shadow btn-3d">
                            🔄 MAIN LAGI
                        </button>
                        <button onclick="exitGameArena()" class="flex-1 py-3.5 px-5 rounded-2xl bg-[#0b1f5e] hover:bg-blue-900 text-white font-extrabold text-sm shadow btn-3d">
                            🏠 KEMBALI KE PORTAL
                        </button>
                    </div>
                </div>
            `;
        }

        function submitRoundAnswer(isCorrect, message) {
            if (isCorrect) {
                SFX.correct();
                session.score += 10;
                document.getElementById('arena-score').textContent = session.score;
                showToast(message || 'Benar! +10 Poin 🎉', 'success');
            } else {
                SFX.wrong();
                showToast(message || 'Kurang tepat, lanjut ke soal berikutnya!', 'error');
            }

            session.qIndex++;
            if (session.qIndex >= session.totalQ) {
                setTimeout(() => endGameSession('Semua Tantangan Tuntas!'), 450);
            } else {
                setTimeout(() => renderCurrentRound(), 450);
            }
        }

        function getRoundHeaderHtml() {
            const levelText = session.levelTier === 'JUNIOR' ? 'Kelas 1–3 (Junior)' : 'Kelas 4–6 (Umum)';
            return `
                <div class="w-full max-w-3xl mb-3 flex items-center justify-between text-xs font-extrabold text-slate-500">
                    <span>Soal ke-${session.qIndex + 1} dari ${session.totalQ}</span>
                    <span>Tingkat: ${levelText}</span>
                </div>
            `;
        }

        function renderCurrentRound() {
            const eng = session.game.engine;
            if (eng === 'spo_puzzle') renderSpoPuzzleRound();
            else if (eng === 'math_speed') renderMathSpeedRound();
            else if (eng === 'kata_gol') renderKataGolRound();
            else renderMultipleChoiceRound(eng);
        }

        // ---------------------------------------------------------------------
        // ENGINE 1: PUZZLE KALIMAT S-P-O (3 Slot Subjek, Predikat, Objek)
        // ---------------------------------------------------------------------
        let spoState = { item: null, slots: [null, null, null], pieces: [], locked: false };

        function renderSpoPuzzleRound() {
            const bank = SPO_DATA[session.levelTier];
            const item = bank[session.qIndex % bank.length];
            spoState = {
                item: item,
                slots: [null, null, null],
                pieces: [
                    { id: 0, text: item.s, role: 'S' },
                    { id: 1, text: item.p, role: 'P' },
                    { id: 2, text: item.o, role: 'O' }
                ].sort(() => Math.random() - 0.5),
                locked: false
            };
            drawSpoPuzzleBoard();
        }

        function drawSpoPuzzleBoard() {
            const metaSlots = [
                { title: 'SUBJEK (S)', desc: 'Pelaku / Tokoh', boxClass: 'border-sky-400 bg-sky-50 text-sky-900', pillClass: 'bg-sky-600' },
                { title: 'PREDIKAT (P)', desc: 'Kegiatan / Kata Kerja', boxClass: 'border-amber-400 bg-amber-50 text-amber-900', pillClass: 'bg-amber-600' },
                { title: 'OBJEK (O)', desc: 'Sasaran / Benda', boxClass: 'border-emerald-400 bg-emerald-50 text-emerald-900', pillClass: 'bg-emerald-600' }
            ];
            const placedIds = spoState.slots.filter(Boolean).map(p => p.id);

            document.getElementById('arena-body').innerHTML = `
                ${getRoundHeaderHtml()}
                <div class="w-full max-w-3xl bg-white rounded-3xl p-5 sm:p-7 shadow-md border border-slate-200 text-center">
                    <span class="inline-block px-3 py-1 rounded-full bg-fuchsia-100 text-fuchsia-800 text-xs font-extrabold uppercase tracking-wider mb-2">
                        🧩 Susun Kepingan Kata ke Kotak S - P - O
                    </span>
                    <p class="text-xs sm:text-sm text-slate-500 font-semibold mb-4">
                        Ketuk kartu kata di bawah untuk mengisi kotak <strong>SUBJEK (S)</strong>, <strong>PREDIKAT (P)</strong>, dan <strong>OBJEK (O)</strong>!
                    </p>

                    <!-- 3 Kotak Slot S - P - O -->
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 my-4">
                        ${metaSlots.map((m, i) => {
                            const val = spoState.slots[i];
                            return `
                                <div onclick="unplaceSpoSlot(${i})"
                                    class="rounded-2xl border-2 ${val ? 'border-solid shadow-sm cursor-pointer hover:opacity-90' : 'border-dashed'} ${m.boxClass} p-3.5 flex flex-col items-center justify-between min-h-[116px] transition">
                                    <span class="px-2.5 py-0.5 rounded-full ${m.pillClass} text-white text-[10px] font-extrabold tracking-wider">
                                        ${m.title}
                                    </span>
                                    <div class="my-2 font-extrabold text-base sm:text-lg leading-snug">
                                        ${val
                                            ? `<span class="inline-block px-3 py-1.5 rounded-xl bg-white shadow-sm border border-slate-200 text-slate-900 animate-pop">${val.text}</span>`
                                            : `<span class="text-xs font-bold opacity-60">Kosong (${m.desc})</span>`
                                        }
                                    </div>
                                    <span class="text-[10px] font-bold opacity-75">
                                        ${val ? 'Ketuk untuk melepas' : `Kotak ke-${i + 1}`}
                                    </span>
                                </div>
                            `;
                        }).join('')}
                    </div>

                    <!-- Kepingan Kartu Kata -->
                    <div class="mt-5 pt-4 border-t border-slate-100">
                        <div class="text-xs font-extrabold text-slate-400 uppercase tracking-wider mb-3">Pilih Kartu Kata:</div>
                        <div class="flex flex-wrap items-center justify-center gap-3">
                            ${spoState.pieces.map(p => {
                                const used = placedIds.includes(p.id);
                                return `
                                    <button type="button" ${used || spoState.locked ? 'disabled' : ''} onclick="placeSpoCard(${p.id})"
                                        class="px-5 py-3.5 rounded-2xl font-extrabold text-base sm:text-lg transition shadow btn-3d ${
                                            used
                                                ? 'bg-slate-200 text-slate-400 opacity-40 cursor-not-allowed shadow-none'
                                                : 'bg-gradient-to-r from-fuchsia-600 to-purple-700 hover:from-fuchsia-700 hover:to-purple-800 text-white'
                                        }">
                                        🧩 ${p.text}
                                    </button>
                                `;
                            }).join('')}
                        </div>
                    </div>

                    <!-- Tombol Kontrol -->
                    <div class="mt-6 flex flex-wrap items-center justify-center gap-3">
                        <button type="button" onclick="clearSpoBoard()" ${spoState.locked ? 'disabled' : ''}
                            class="px-4 py-2.5 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-extrabold text-xs sm:text-sm">
                            ↺ Kosongkan Kotak
                        </button>
                        <button type="button" onclick="verifySpoAnswer()" ${spoState.slots.includes(null) || spoState.locked ? 'disabled' : ''}
                            class="px-6 py-2.5 rounded-2xl font-extrabold text-xs sm:text-sm shadow btn-3d transition ${
                                spoState.slots.includes(null) || spoState.locked
                                    ? 'bg-slate-300 text-slate-500 cursor-not-allowed shadow-none'
                                    : 'bg-emerald-500 hover:bg-emerald-600 text-white'
                            }">
                            ✅ PERIKSA SUSUNAN S-P-O
                        </button>
                    </div>
                    <p class="text-[11px] text-slate-400 font-semibold mt-3">💡 Petunjuk: ${spoState.item.hint}</p>
                </div>
            `;
        }

        function placeSpoCard(pieceId) {
            if (spoState.locked) return;
            const emptyIndex = spoState.slots.indexOf(null);
            if (emptyIndex === -1) return;
            const found = spoState.pieces.find(p => p.id === pieceId);
            if (!found) return;
            SFX.click();
            spoState.slots[emptyIndex] = found;
            drawSpoPuzzleBoard();
        }

        function unplaceSpoSlot(slotIdx) {
            if (spoState.locked || !spoState.slots[slotIdx]) return;
            SFX.click();
            spoState.slots[slotIdx] = null;
            drawSpoPuzzleBoard();
        }

        function clearSpoBoard() {
            if (spoState.locked) return;
            SFX.click();
            spoState.slots = [null, null, null];
            drawSpoPuzzleBoard();
        }

        function verifySpoAnswer() {
            if (spoState.locked || spoState.slots.includes(null)) return;
            spoState.locked = true;
            const ok = spoState.slots[0].role === 'S' && spoState.slots[1].role === 'P' && spoState.slots[2].role === 'O';
            const correctStr = `${spoState.item.s} (S) + ${spoState.item.p} (P) + ${spoState.item.o} (O)`;
            submitRoundAnswer(
                ok,
                ok ? `Tepat! Kalimat: "${spoState.item.s} ${spoState.item.p} ${spoState.item.o}."` : `Susunan tepat: ${correctStr}`
            );
        }

        // ---------------------------------------------------------------------
        // ENGINE 2: GEBUK GULING MATEMATIKA (Adaptif Kelas 1-3 & 4-6)
        // ---------------------------------------------------------------------
        function renderMathSpeedRound() {
            let a, b, op, ans;
            if (session.levelTier === 'JUNIOR') {
                op = Math.random() > 0.45 ? '+' : '-';
                a = Math.floor(Math.random() * 18) + 3;
                b = Math.floor(Math.random() * 12) + 1;
                if (op === '-' && b > a) [a, b] = [b, a];
                ans = op === '+' ? a + b : a - b;
            } else {
                const ops = ['×', '÷', '+', '-'];
                op = ops[Math.floor(Math.random() * ops.length)];
                if (op === '×') {
                    a = Math.floor(Math.random() * 12) + 3;
                    b = Math.floor(Math.random() * 9) + 2;
                    ans = a * b;
                } else if (op === '÷') {
                    b = Math.floor(Math.random() * 9) + 2;
                    ans = Math.floor(Math.random() * 12) + 2;
                    a = b * ans;
                } else {
                    a = Math.floor(Math.random() * 95) + 25;
                    b = Math.floor(Math.random() * 65) + 15;
                    if (op === '-' && b > a) [a, b] = [b, a];
                    ans = op === '+' ? a + b : a - b;
                }
            }

            const optionsSet = new Set([ans]);
            while (optionsSet.size < 4) {
                const delta = (Math.floor(Math.random() * 7) + 1) * (Math.random() > 0.5 ? 1 : -1);
                optionsSet.add(Math.max(0, ans + delta));
            }
            const choices = Array.from(optionsSet).sort(() => Math.random() - 0.5);

            document.getElementById('arena-body').innerHTML = `
                ${getRoundHeaderHtml()}
                <div class="w-full max-w-2xl bg-white rounded-3xl p-6 sm:p-8 shadow-md border border-slate-200 text-center">
                    <div class="text-xs font-extrabold uppercase tracking-wider text-rose-600 mb-2">🧮 Adu Cepat Berhitung di Atas Bambu!</div>
                    <div class="text-4xl sm:text-6xl font-extrabold text-slate-800 my-6 tracking-wide">
                        ${a} <span class="text-rose-600">${op}</span> ${b} = ?
                    </div>
                    <div class="grid grid-cols-2 gap-3.5 mt-6">
                        ${choices.map(val => `
                            <button onclick="submitRoundAnswer(${val === ans}, '${val === ans ? 'Tepat! ' + a + ' ' + op + ' ' + b + ' = ' + ans : 'Ups! Jawaban benar: ' + ans}')"
                                class="py-4 sm:py-5 rounded-2xl bg-gradient-to-b from-amber-400 to-orange-500 hover:from-amber-500 hover:to-orange-600 text-white font-extrabold text-2xl sm:text-3xl shadow btn-3d">
                                ${val}
                            </button>
                        `).join('')}
                    </div>
                </div>
            `;
        }

        // ---------------------------------------------------------------------
        // ENGINE 3: KATA GOL! LITERASI (Susun Kalimat Cetak Gol)
        // ---------------------------------------------------------------------
        let kataGolState = { target: [], chosen: [] };

        function renderKataGolRound() {
            const bank = KATA_GOL_DATA[session.levelTier];
            const item = bank[session.qIndex % bank.length];
            kataGolState = { target: item.words, chosen: [] };
            const scrambled = [...item.words].sort(() => Math.random() - 0.5);

            document.getElementById('arena-body').innerHTML = `
                ${getRoundHeaderHtml()}
                <div class="w-full max-w-2xl bg-white rounded-3xl p-6 sm:p-8 shadow-md border border-slate-200 text-center">
                    <div class="text-xs font-extrabold uppercase tracking-wider text-emerald-700 mb-1">⚽ Susun Kata Menjadi Kalimat Utuh &amp; Cetak Gol!</div>
                    <p class="text-xs text-slate-400 font-bold mb-3">Petunjuk: ${item.hint}</p>

                    <div id="gol-sentence-box" class="min-h-[68px] p-3 my-4 rounded-2xl bg-emerald-50 border-2 border-dashed border-emerald-400 flex flex-wrap items-center justify-center gap-2">
                        <span class="text-xs text-emerald-700/70 font-bold">Ketuk kepingan kata di bawah secara berurutan...</span>
                    </div>

                    <div class="flex flex-wrap items-center justify-center gap-2.5 my-5">
                        ${scrambled.map((w, idx) => `
                            <button type="button" id="gol-chip-${idx}" onclick="pickGolWord('${w.replace(/'/g, "\\'")}', ${idx})"
                                class="px-4 py-3 rounded-2xl bg-slate-800 hover:bg-slate-700 text-white font-extrabold text-base sm:text-lg shadow btn-3d">
                                ${w}
                            </button>
                        `).join('')}
                    </div>

                    <button type="button" onclick="renderKataGolRound()"
                        class="px-5 py-2.5 rounded-2xl bg-slate-200 hover:bg-slate-300 text-slate-700 font-extrabold text-xs sm:text-sm">
                        ↺ Ulangi Susunan
                    </button>
                </div>
            `;
        }

        function pickGolWord(word, idx) {
            SFX.click();
            const btn = document.getElementById(`gol-chip-${idx}`);
            if (!btn || btn.disabled) return;
            btn.disabled = true;
            btn.classList.add('opacity-30', 'pointer-events-none');

            kataGolState.chosen.push(word);
            const box = document.getElementById('gol-sentence-box');
            box.innerHTML = kataGolState.chosen.map(w => `
                <span class="px-3.5 py-2 rounded-xl bg-emerald-600 text-white font-extrabold text-sm sm:text-base shadow-sm animate-pop">${w}</span>
            `).join('');

            if (kataGolState.chosen.length === kataGolState.target.length) {
                const isOk = kataGolState.chosen.join(' ') === kataGolState.target.join(' ');
                submitRoundAnswer(
                    isOk,
                    isOk ? 'GOOOL! Susunan kalimat tepat!' : `Susunan tepat: "${kataGolState.target.join(' ')}"`
                );
            }
        }

        // ---------------------------------------------------------------------
        // ENGINE 4–9: KUIS PILIHAN GANDA INTERAKTIF (English, Kristen, Islam, Logika, Numeriq, Ice Breaking)
        // ---------------------------------------------------------------------
        function renderMultipleChoiceRound(engineKey) {
            const mapBanks = {
                quiz_english: ENGLISH_DATA,
                quiz_kristen: KRISTEN_DATA,
                quiz_islam: ISLAM_DATA,
                quiz_logika: LOGIKA_DATA,
                quiz_numeriq: NUMERIQ_DATA,
                quiz_icebreaking: ICEBREAKING_DATA
            };
            const selectedBank = mapBanks[engineKey][session.levelTier];
            const item = selectedBank[session.qIndex % selectedBank.length];
            const letters = ['A', 'B', 'C', 'D'];

            document.getElementById('arena-body').innerHTML = `
                ${getRoundHeaderHtml()}
                <div class="w-full max-w-2xl bg-white rounded-3xl p-6 sm:p-8 shadow-md border border-slate-200">
                    <div class="text-lg sm:text-2xl font-extrabold text-slate-800 text-center leading-snug mb-6">
                        ${item.q}
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                        ${item.opts.map((opt, idx) => `
                            <button onclick="submitRoundAnswer(${idx === item.ans}, '${idx === item.ans ? 'Jawaban Benar!' : 'Jawaban tepat: ' + item.opts[item.ans].replace(/'/g, "\\'")}')"
                                class="p-4 rounded-2xl bg-slate-50 hover:bg-[#0b1f5e] text-slate-800 hover:text-white border-2 border-slate-200 hover:border-[#0b1f5e] font-extrabold text-left text-base sm:text-lg transition flex items-center gap-3 shadow-sm btn-3d group">
                                <span class="w-9 h-9 rounded-xl bg-blue-100 group-hover:bg-white/20 text-[#0b1f5e] group-hover:text-white font-extrabold flex items-center justify-center shrink-0">
                                    ${letters[idx]}
                                </span>
                                <span>${opt}</span>
                            </button>
                        `).join('')}
                    </div>
                </div>
            `;
        }

        // =====================================================================
        // 8. MODAL JURNAL & SKOR SISWA + TOAST NOTIFIKASI
        // =====================================================================
        function openScoreModal() {
            SFX.click();
            const list = document.getElementById('score-history-list');
            if (state.journal.length === 0) {
                list.innerHTML = `
                    <div class="text-center py-8 text-slate-400">
                        <div class="text-4xl mb-2">📊</div>
                        <p class="text-sm font-bold">Belum ada catatan skor pada sesi ini.<br>Ayo pilih salah satu game dan mulai bermain!</p>
                    </div>
                `;
            } else {
                list.innerHTML = state.journal.map(row => `
                    <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200 flex items-center justify-between gap-3">
                        <div>
                            <div class="text-sm font-extrabold text-slate-800">
                                ${row.player} <span class="text-xs font-bold text-blue-700">(Kelas ${row.classNum})</span>
                            </div>
                            <div class="text-xs text-slate-500 font-semibold">${row.gameTitle} • ${row.category} • Pukul ${row.time}</div>
                        </div>
                        <div class="text-right shrink-0">
                            <div class="text-base font-extrabold text-emerald-600">${row.score} Poin</div>
                            <div class="text-xs font-extrabold text-amber-500">+${row.stars} ⭐</div>
                        </div>
                    </div>
                `).join('');
            }
            document.getElementById('score-modal').classList.remove('hidden');
        }

        function closeScoreModal() {
            SFX.click();
            document.getElementById('score-modal').classList.add('hidden');
        }

        function showToast(msg, type = 'info') {
            const container = document.getElementById('toast-container');
            const el = document.createElement('div');
            const bg = type === 'success' ? 'bg-emerald-600' : type === 'error' ? 'bg-rose-600' : 'bg-[#0b1f5e]';
            el.className = `${bg} text-white px-4 py-3 rounded-2xl shadow-xl font-extrabold text-xs sm:text-sm animate-pop max-w-xs`;
            el.textContent = msg;
            container.appendChild(el);
            setTimeout(() => {
                el.style.opacity = '0';
                el.style.transition = 'opacity 0.25s ease';
                setTimeout(() => el.remove(), 250);
            }, 2500);
        }

        window.addEventListener('DOMContentLoaded', () => {
            initLoginUI();
        });
    </script>
</body>
</html>
