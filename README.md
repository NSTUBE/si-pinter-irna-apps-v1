<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SI-PINTER IRNA APPS - Sistem Pendokumentasian Terpadu</title>
    <!-- Tailwind CSS untuk UI Modern & Responsif -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome untuk Icon Medis -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        /* RESET & OPTIMALISASI TEMPLATE BLOGGER */
        body, html { 
            margin: 0; 
            padding: 0; 
            height: 100%; 
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; 
            background-color: #f8fafc; 
        }
        /* Menyembunyikan elemen bawaan blog jika dipasang di Blogger */
        #header-wrapper, .header-outer, #sidebar-wrapper, .sidebar-outer,
        #footer-wrapper, .footer-outer, .post-footer, .comments, .blog-pager,
        .goog-te-banner-frame, #goog-gt-tt { 
            display: none !important; 
            height: 0 !important; 
            visibility: hidden !important; 
        }
        
        .main-app-container { 
            position: fixed; 
            top: 0; 
            left: 0; 
            width: 100%; 
            height: 100%; 
            background: #f1f5f9; 
            z-index: 999999; 
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }

        /* Desain Khusus Grid Bed */
        .bed-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(130px, 1fr));
            gap: 12px;
        }

        /* Animasi Transisi Halus */
        .transition-all-200 {
            transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
        }

        /* Kustomisasi Scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="bg-slate-100">

    <!-- CONTAINER UTAMA UNTUK BLOKIR TAMPILAN TEMPLATE BLOGGER -->
    <div class="main-app-container">

        <!-- ================= HALAMAN LOGIN ================= -->
        <div id="loginScreen" class="absolute inset-0 bg-gradient-to-br from-blue-900 via-indigo-900 to-slate-900 flex items-center justify-center z-[99999]">
            <div class="bg-white/95 backdrop-blur-md p-8 rounded-2xl shadow-2xl w-full max-w-md mx-4 border border-white/20 transition-all-200">
                <div class="text-center mb-6">
                    <div class="inline-flex p-4 bg-blue-100 rounded-full text-blue-600 mb-3 shadow-inner">
                        <i class="fas fa-hospital-user text-4xl"></i>
                    </div>
                    <h1 class="text-2xl font-extrabold text-slate-800 tracking-tight">SI-PINTER IRNA APPS</h1>
                    <p class="text-sm text-slate-500 font-medium">Sistem Pendokumentasian Terpadu Rawat Inap</p>
                </div>

                <!-- Notifikasi Error Login -->
                <div id="loginError" class="hidden bg-red-50 border-l-4 border-red-500 text-red-700 p-3 rounded-r-lg mb-4 text-xs font-semibold flex items-center gap-2">
                    <i class="fas fa-exclamation-circle text-sm"></i>
                    <span id="loginErrorMsg">Username atau Password salah!</span>
                </div>

                <div class="space-y-4">
                    <div>
                        <label class="block text-xs font-bold text-slate-600 uppercase mb-1">Username Ruangan</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3 text-slate-400">
                                <i class="fas fa-user-md"></i>
                            </span>
                            <input type="text" id="username" placeholder="Masukkan username ruangan" 
                                class="w-full pl-10 pr-4 py-2.5 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 text-slate-700 transition font-medium">
                        </div>
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-slate-600 uppercase mb-1">Password Akses</label>
                        <div class="relative">
                            <span class="absolute inset-y-0 left-0 flex items-center pl-3 text-slate-400">
                                <i class="fas fa-key"></i>
                            </span>
                            <input type="password" id="password" placeholder="••••••••" 
                                class="w-full pl-10 pr-4 py-2.5 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 text-slate-700 transition font-medium">
                        </div>
                    </div>

                    <button onclick="prosesLogin()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-4 rounded-xl shadow-lg shadow-blue-500/30 transition duration-150 flex items-center justify-center gap-2 mt-2">
                        <i class="fas fa-sign-in-alt"></i> MASUK SISTEM
                    </button>
                </div>

                <div class="mt-6 pt-4 border-t border-slate-100 text-center">
                    <span id="appModeBadge" class="inline-block px-3 py-1 bg-yellow-100 text-yellow-800 text-[10px] font-bold rounded-full uppercase tracking-wider">
                        Mode: Loading...
                    </span>
                </div>
            </div>
        </div>

        <!-- ================= DASHBOARD UTAMA (SETELAH LOGIN) ================= -->
        <div id="appScreen" class="hidden flex-1 flex flex-col h-full overflow-hidden">
            
            <!-- HEADER UTAMA -->
            <header class="bg-white border-b border-slate-200 px-6 py-4 flex flex-col md:flex-row justify-between items-start md:items-center gap-4 shadow-sm z-10">
                <div class="flex items-center gap-4">
                    <div class="bg-blue-600 text-white p-3 rounded-2xl shadow-md">
                        <i class="fas fa-laptop-medical text-2xl"></i>
                    </div>
                    <div>
                        <div class="flex items-center gap-2">
                            <h2 class="text-xl font-bold text-slate-800" id="headerWardName">RUANGAN</h2>
                            <span class="px-2 py-0.5 bg-blue-100 text-blue-800 text-[10px] font-bold rounded-full">LIVE DATA</span>
                        </div>
                        <div class="text-xs text-slate-500 flex flex-wrap items-center gap-3 mt-0.5">
                            <span id="currentTimeDisplay" class="font-semibold"><i class="far fa-clock text-blue-500 mr-1.5"></i>--:--:--</span>
                            <span class="h-3 w-px bg-slate-300"></span>
                            <span><i class="fas fa-hospital-alt text-slate-400 mr-1"></i>Kapasitas Maksimal: 40 Bed</span>
                        </div>
                    </div>
                </div>

                <!-- STATISTIK BED & TOMBOL MENU LAIN -->
                <div class="flex flex-wrap items-center gap-4 w-full md:w-auto">
                    <div class="flex gap-2 text-xs font-bold bg-slate-100 p-1.5 rounded-xl border border-slate-200/60 w-full sm:w-auto justify-around">
                        <div class="flex items-center px-3 py-1 rounded-lg bg-green-50 text-green-700">
                            <span class="w-2.5 h-2.5 bg-green-500 rounded-full mr-2"></span>
                            KOSONG: <span id="statKosong" class="ml-1 text-sm font-black">40</span>
                        </div>
                        <div class="flex items-center px-3 py-1 rounded-lg bg-red-50 text-red-700">
                            <span class="w-2.5 h-2.5 bg-red-500 rounded-full mr-2"></span>
                            TERISI: <span id="statTerisi" class="ml-1 text-sm font-black">0</span>
                        </div>
                    </div>

                    <!-- TOMBOL PENGATURAN SPREADSHEET & LOGOUT -->
                    <div class="flex items-center gap-2 ml-auto md:ml-0">
                        <button onclick="bukaModalSettings()" class="bg-slate-100 hover:bg-slate-200 text-slate-700 border border-slate-200 p-2.5 rounded-xl text-xs font-bold transition flex items-center justify-center shadow-sm" title="Pengaturan Spreadsheet">
                            <i class="fas fa-cog text-sm"></i>
                        </button>
                        <button onclick="prosesLogout()" class="bg-rose-50 hover:bg-rose-100 text-rose-600 border border-rose-200 px-4 py-2.5 rounded-xl text-xs font-bold transition duration-150 flex items-center gap-1.5 shadow-sm">
                            <i class="fas fa-sign-out-alt"></i> Keluar
                        </button>
                    </div>
                </div>
            </header>

            <!-- NAVIGASI TAB MENU -->
            <nav class="bg-blue-900 px-6 py-2 flex gap-2 shadow-inner">
                <button onclick="switchTab('dashboard')" id="tab-dashboard" class="px-4 py-2 bg-blue-800 text-white rounded-lg font-bold text-xs uppercase tracking-wider transition-all shadow-sm">
                    <i class="fas fa-th-large mr-1.5 text-blue-300"></i>Peta Bed Pasien
                </button>
                <button onclick="switchTab('riwayat')" id="tab-riwayat" class="px-4 py-2 hover:bg-blue-800 text-blue-200 hover:text-white rounded-lg font-bold text-xs uppercase tracking-wider transition-all">
                    <i class="fas fa-history mr-1.5 text-blue-300"></i>Pencarian & Riwayat Pasien
                </button>
            </nav>

            <!-- KONTEN DINAMIS -->
            <main class="flex-1 overflow-y-auto p-6 bg-slate-50">
                
                <!-- VIEW 1: DASHBOARD PETA BED -->
                <div id="view-dashboard" class="max-w-7xl mx-auto space-y-4">
                    <div class="bg-white p-4 rounded-xl border border-slate-200/80 shadow-sm flex flex-col sm:flex-row justify-between items-start sm:items-center gap-2">
                        <div>
                            <h3 class="font-bold text-slate-800 text-sm flex items-center gap-1.5">
                                <i class="fas fa-info-circle text-blue-500"></i>
                                Petunjuk Visualisasi Kamar/Bed
                            </h3>
                            <p class="text-xs text-slate-500 mt-0.5">Klik pada kotak bed berwarna hijau untuk memasukkan pasien baru, atau klik bed berwarna merah untuk mengedit data, mengisi perkembangan SBAR, atau memulangkan pasien.</p>
                        </div>
                        <div id="activeSpreadsheetIndicator" class="text-xs font-bold text-slate-600 bg-slate-100 px-3 py-1.5 rounded-lg border border-slate-200 truncate max-w-xs" title="Terkoneksi ke Google Sheets">
                            <i class="fas fa-link text-blue-500 mr-1"></i> Spreadsheet: Default Proyek
                        </div>
                    </div>
                    
                    <div class="bed-grid" id="bedContainer">
                        <!-- Kotak Bed akan di-render otomatis oleh JS -->
                    </div>
                </div>

                <!-- VIEW 2: RIWAYAT & PENCARIAN -->
                <div id="view-riwayat" class="hidden max-w-7xl mx-auto">
                    <div class="bg-white rounded-2xl border border-slate-200/80 shadow-md overflow-hidden">
                        
                        <!-- Header Filter Pencarian -->
                        <div class="p-6 bg-slate-50 border-b border-slate-100 flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
                            <div>
                                <h3 class="text-lg font-extrabold text-slate-800 flex items-center gap-2">
                                    <i class="fas fa-archive text-blue-600"></i>
                                    Arsip Pasien Rawat Inap (Discharged)
                                </h3>
                                <p class="text-xs text-slate-500 mt-1">Daftar pasien yang telah selesai menjalani perawatan di ruangan ini.</p>
                            </div>
                            <div class="relative w-full md:w-80">
                                <input type="text" id="searchInput" onkeyup="cariRiwayat()" placeholder="Cari Nama / No. RM / DPJP..." 
                                    class="w-full pl-10 pr-4 py-2 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 text-sm focus:outline-none text-slate-700 transition">
                                <i class="fas fa-search absolute left-3 top-3 text-slate-400 text-sm"></i>
                            </div>
                        </div>

                        <!-- Tabel Riwayat -->
                        <div class="overflow-x-auto">
                            <table class="w-full text-left border-collapse">
                                <thead>
                                    <tr class="bg-slate-100/50 text-slate-700 text-xs font-bold uppercase tracking-wider border-b border-slate-200">
                                        <th class="p-4">Identitas Pasien</th>
                                        <th class="p-4">No. RM</th>
                                        <th class="p-4">DPJP Utama</th>
                                        <th class="p-4">Tgl Masuk</th>
                                        <th class="p-4">Tgl Keluar</th>
                                        <th class="p-4">Status Outcome</th>
                                    </tr>
                                </thead>
                                <tbody id="historyTableBody" class="text-sm text-slate-600 divide-y divide-slate-100">
                                    <!-- Baris data di-render oleh JS -->
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            </main>
        </div>

        <!-- ================= MODAL DIALOG INPUT PASIEN & SBAR ================= -->
        <div id="bedModal" class="hidden fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-[999999] flex items-center justify-center p-4">
            <div class="bg-white rounded-2xl shadow-2xl w-full max-w-4xl flex flex-col max-h-[90vh] overflow-hidden border border-slate-100 transform scale-100 transition-all">
                
                <!-- Modal Header -->
                <div class="bg-blue-800 text-white px-6 py-4 flex justify-between items-center shadow-md">
                    <div class="flex items-center gap-3">
                        <span class="p-2 bg-blue-700 rounded-lg text-white font-black text-sm" id="modalBedBadge">BED --</span>
                        <h3 class="font-extrabold text-base tracking-wide" id="modalTitle">Pendokumentasian Bed</h3>
                    </div>
                    <button onclick="tutupModal()" class="text-white/80 hover:text-white hover:bg-white/10 p-2 rounded-lg transition">
                        <i class="fas fa-times text-xl"></i>
                    </button>
                </div>
                
                <!-- Modal Body (Scrollable) -->
                <div class="p-6 overflow-y-auto flex-1 bg-slate-50 space-y-6">
                    <input type="hidden" id="formBedId">
                    <input type="hidden" id="formPasienId">
                    
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                        
                        <!-- SISI KIRI: DATA DEMOGRAFI & DOKTER (5 Kolom / 12) -->
                        <div class="lg:col-span-5 bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm space-y-4">
                            <h4 class="font-extrabold text-slate-800 text-sm border-b border-slate-100 pb-2.5 flex items-center gap-2">
                                <i class="fas fa-user-circle text-blue-500"></i>
                                REGISTRASI PASIEN
                            </h4>
                            
                            <div class="space-y-3.5 text-xs">
                                <div>
                                    <label class="block text-slate-600 font-semibold mb-1">Nama Lengkap Pasien <span class="text-red-500">*</span></label>
                                    <input type="text" id="formNama" placeholder="Contoh: Budi Santoso" 
                                        class="w-full p-2.5 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none text-slate-700 font-medium">
                                </div>
                                
                                <div>
                                    <label class="block text-slate-600 font-semibold mb-1">Nomor Rekam Medis (RM) <span class="text-red-500">*</span></label>
                                    <input type="text" id="formRM" placeholder="Contoh: RM-00123" 
                                        class="w-full p-2.5 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none text-slate-700 font-semibold">
                                </div>
                                
                                <div>
                                    <label class="block text-slate-600 font-semibold mb-1">Dokter Penanggung Jawab Pasien (DPJP)</label>
                                    <input type="text" id="formDPJP" placeholder="Contoh: dr. Setiawan, Sp.PD" 
                                        class="w-full p-2.5 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none text-slate-700 font-medium">
                                </div>
                                
                                <div>
                                    <label class="block text-slate-600 font-semibold mb-1">Dokter Lainnya (Konsulen/Residen)</label>
                                    <input type="text" id="formDokterLain" placeholder="Contoh: dr. Anita, Sp.JP (Konsul)" 
                                        class="w-full p-2.5 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none text-slate-700 font-medium">
                                </div>
                                
                                <div id="divTglMasuk" class="hidden">
                                    <label class="block text-slate-500 font-semibold mb-1">Tanggal Masuk Rawat Inap</label>
                                    <input type="text" id="formTglMasuk" class="w-full p-2.5 border border-slate-200 bg-slate-100 rounded-xl text-slate-500 font-medium cursor-not-allowed" readonly>
                                </div>
                            </div>
                        </div>

                        <!-- SISI KANAN: TIMBANG TERIMA METODE SBAR (7 Kolom / 12) -->
                        <div class="lg:col-span-7 bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm space-y-4">
                            <h4 class="font-extrabold text-blue-800 text-sm border-b border-slate-100 pb-2.5 flex items-center gap-2">
                                <i class="fas fa-notes-medical text-blue-600"></i>
                                FORMAT TIMBANG TERIMA (S.B.A.R)
                            </h4>
                            
                            <div class="space-y-4 text-xs">
                                <div>
                                    <div class="flex justify-between items-center mb-1">
                                        <label class="font-bold text-slate-800">S (Situation)</label>
                                        <span class="text-[10px] text-slate-400 font-medium">Masalah/Keluhan utama, TTV, Kondisi mendesak</span>
                                    </div>
                                    <textarea id="formS" rows="2" placeholder="Contoh: Pasien sesak napas berat sejak jam 14.00, TD: 150/90, HR: 110x/m, RR: 28x/m, Spo2 92% free air." 
                                        class="w-full p-2.5 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none text-slate-700 transition"></textarea>
                                </div>

                                <div>
                                    <div class="flex justify-between items-center mb-1">
                                        <label class="font-bold text-slate-800">B (Background)</label>
                                        <span class="text-[10px] text-slate-400 font-medium">Diagnosis Medis, riwayat alergi, obat yang telah masuk</span>
                                    </div>
                                    <textarea id="formB" rows="2" placeholder="Contoh: Diagnosis CHF NYHA IV. Riwayat HT sejak 5 tahun. Terapi berjalan Furosemide injeksi 2x1 ampul, O2 nasal kanul 4 lpm." 
                                        class="w-full p-2.5 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none text-slate-700 transition"></textarea>
                                </div>

                                <div>
                                    <div class="flex justify-between items-center mb-1">
                                        <label class="font-bold text-slate-800">A (Assessment)</label>
                                        <span class="text-[10px] text-slate-400 font-medium">Hasil analisis klinis perawat, hasil lab/Ekg abnormal</span>
                                    </div>
                                    <textarea id="formA" rows="2" placeholder="Contoh: Ronchi basah halus (+) di basal paru. EKG menunjukkan Sinus Takikardia. Hasil lab terbaru Kalium rendah (3.1 mEq/L)." 
                                        class="w-full p-2.5 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none text-slate-700 transition"></textarea>
                                </div>

                                <div>
                                    <div class="flex justify-between items-center mb-1">
                                        <label class="font-bold text-slate-800">R (Recommendation)</label>
                                        <span class="text-[10px] text-slate-400 font-medium">Rencana tindakan perawat, delegasi shift, advis DPJP</span>
                                    </div>
                                    <textarea id="formR" rows="2" placeholder="Contoh: Naikkan terapi O2 ke simple mask 8 lpm. Lapor DPJP advis pemberian KCl drip. Cek ulang analisa gas darah 2 jam lagi." 
                                        class="w-full p-2.5 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none text-slate-700 transition"></textarea>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- AREA TERMINASI PERAWATAN (Hanya muncul jika Bed Terisi / Edit Mode) -->
                    <div id="divTerminasi" class="bg-rose-50 p-5 rounded-2xl border border-rose-150 shadow-inner space-y-3 hidden">
                        <h4 class="font-extrabold text-rose-800 text-sm flex items-center gap-1.5">
                            <i class="fas fa-door-open"></i>
                            TERMINASI PERAWATAN (KOSONGKAN TEMPAT TIDUR)
                        </h4>
                        <p class="text-xs text-rose-600">Pilih opsi pemulangan di bawah ini untuk memindahkan data pasien ini ke arsip riwayat dan mengosongkan Bed secara permanen.</p>
                        
                        <div class="flex flex-col sm:flex-row gap-4 items-center">
                            <div class="w-full sm:w-80">
                                <select id="formOutcome" class="w-full p-2.5 border border-rose-300 rounded-xl focus:ring-2 focus:ring-rose-500 focus:outline-none text-xs font-bold text-rose-800 bg-white cursor-pointer">
                                    <option value="">-- PILIH ALASAN KELUAR / OUTCOME --</option>
                                    <option value="Pulang / Sembuh">Pulang / Sembuh</option>
                                    <option value="Atas Permintaan Sendiri (APS)">Atas Permintaan Sendiri (APS)</option>
                                    <option value="Meninggal Dunia">Meninggal Dunia</option>
                                    <option value="Pindah Ruangan Lain">Pindah Ruangan Lain</option>
                                    <option value="Rujuk RS Lain">Rujuk RS Lain</option>
                                </select>
                            </div>
                            <button onclick="prosesTerminasi()" class="w-full sm:w-auto bg-rose-600 hover:bg-rose-700 text-white font-extrabold px-5 py-2.5 rounded-xl text-xs shadow-md shadow-rose-600/20 transition flex items-center justify-center gap-2">
                                <i class="fas fa-user-minus"></i> Keluar & Kosongkan Bed
                            </button>
                        </div>
                    </div>
                </div>
                
                <!-- Modal Footer -->
                <div class="bg-slate-100 px-6 py-4 flex flex-col sm:flex-row justify-between items-center gap-4 border-t border-slate-200">
                    <div class="text-[10px] text-slate-500 font-bold" id="lastUpdateInfo">
                        <!-- Info sinkronisasi waktu terakhir -->
                    </div>
                    <div class="flex gap-3 w-full sm:w-auto">
                        <button onclick="tutupModal()" class="w-1/2 sm:w-auto px-5 py-2.5 bg-white border border-slate-200 text-slate-700 font-bold rounded-xl text-xs hover:bg-slate-50 transition">
                            BATAL
                        </button>
                        <button onclick="simpanData()" id="btnSimpan" class="w-1/2 sm:w-auto px-6 py-2.5 bg-blue-600 text-white font-bold rounded-xl text-xs hover:bg-blue-700 shadow-lg shadow-blue-500/20 transition">
                            SIMPAN & UPDATE
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <!-- ================= MODAL DIALOG PENGATURAN KONEKSI SPREADSHEET ================= -->
        <div id="settingsModal" class="hidden fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-[999999] flex items-center justify-center p-4">
            <div class="bg-white rounded-2xl shadow-2xl w-full max-w-xl flex flex-col overflow-hidden border border-slate-100 transform scale-100 transition-all">
                <!-- Header -->
                <div class="bg-slate-800 text-white px-6 py-4 flex justify-between items-center">
                    <div class="flex items-center gap-2">
                        <i class="fas fa-sliders-h text-blue-400"></i>
                        <h3 class="font-extrabold text-base tracking-wide text-white">PENGATURAN SPREADSHEET</h3>
                    </div>
                    <button onclick="tutupModalSettings()" class="text-white/80 hover:text-white p-2 rounded-lg transition">
                        <i class="fas fa-times text-lg"></i>
                    </button>
                </div>
                <!-- Body -->
                <div class="p-6 bg-slate-50 space-y-4">
                    <div class="bg-blue-50 border-l-4 border-blue-500 p-4 rounded-r-xl">
                        <p class="text-xs text-blue-800 leading-relaxed font-medium">
                            <i class="fas fa-info-circle mr-1"></i>
                            Secara default, Web App terhubung ke Spreadsheet bawaan proyek Apps Script. 
                            Anda dapat mengubah rujukan ke Google Spreadsheet khusus Anda dengan menempelkan URL-nya di bawah ini.
                        </p>
                    </div>

                    <div class="space-y-2">
                        <label class="block text-xs font-bold text-slate-700 uppercase">URL Google Spreadsheet Aktif</label>
                        <textarea id="settingsSpreadsheetUrl" rows="3" placeholder="https://docs.google.com/spreadsheets/d/ID_SPREADSHEET_ANDA/edit" 
                            class="w-full p-3 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:outline-none text-xs text-slate-600 font-mono transition"></textarea>
                        <p class="text-[10px] text-slate-400 font-medium">💡 Biarkan kosong untuk menggunakan spreadsheet default yang terikat langsung di App Script.</p>
                    </div>

                    <div class="border-t border-slate-200 pt-4 space-y-2">
                        <label class="block text-xs font-bold text-slate-700 uppercase">Pembuatan Struktur Tabel Baru</label>
                        <p class="text-[11px] text-slate-500 leading-normal">
                            Jika Anda baru saja menempelkan URL spreadsheet baru yang masih kosong, klik tombol di bawah ini untuk membuat sheet `Data_Akun`, `Data_Pasien_Aktif`, dan `Riwayat_Pasien` beserta 120 Bed kosong secara otomatis.
                        </p>
                        <button onclick="inisialisasiSpreadsheet()" class="w-full bg-slate-700 hover:bg-slate-800 text-white font-bold py-2.5 px-4 rounded-xl text-xs transition flex items-center justify-center gap-2 shadow-inner">
                            <i class="fas fa-tools text-amber-400"></i> Inisialisasi Database Spreadsheet Baru
                        </button>
                    </div>
                </div>
                <!-- Footer -->
                <div class="bg-slate-100 px-6 py-4 flex justify-end gap-3 border-t border-slate-200">
                    <button onclick="tutupModalSettings()" class="px-5 py-2 bg-white border border-slate-200 text-slate-700 font-bold rounded-xl text-xs hover:bg-slate-50 transition">
                        TUTUP
                    </button>
                    <button onclick="simpanSettings()" class="px-5 py-2 bg-blue-600 text-white font-bold rounded-xl text-xs hover:bg-blue-700 transition">
                        SIMPAN KONEKSI
                    </button>
                </div>
            </div>
        </div>

        <!-- ================= INDIKATOR LOADING OVERLAY ================= -->
        <div id="loadingOverlay" class="hidden fixed inset-0 bg-slate-900/70 backdrop-blur-sm z-[9999999] flex flex-col items-center justify-center text-white">
            <div class="relative flex items-center justify-center mb-4">
                <div class="animate-spin rounded-full h-16 w-16 border-t-4 border-b-4 border-blue-500"></div>
                <i class="fas fa-heartbeat text-blue-500 text-xl absolute"></i>
            </div>
            <h2 class="text-lg font-black tracking-wider text-white">SI-PINTER SYNC...</h2>
            <p class="text-xs text-slate-300 mt-1">Sedang mengamankan data ke sistem awan</p>
        </div>

    </div>

    <!-- ================= IMPLEMENTASI LOGIKA FRONTEND & PREVIEW ================= -->
    <script>
        // ================= SAKLAR UTAMA DEPLOYMENT =================
        // UBAH IS_PREVIEW KE false JIKA AKAN DI-DEPLOY KE BLOGGER ATAU LAINNYA
        const IS_PREVIEW = true; 
        const GAS_URL = "URL_DEPLOY_GAS_ANDA_DISINI";

        // Global State internal
        let currentUserWard = "";
        let currentBedData = [];
        let currentHistoryData = [];

        // Deteksi Onload Aplikasi
        window.onload = function() {
            document.getElementById('appModeBadge').innerText = IS_PREVIEW ? "Mode: Preview (Dummy Data)" : "Mode: Live (Tersambung)";
            if (IS_PREVIEW) {
                document.getElementById('appModeBadge').className = "inline-block px-3 py-1 bg-amber-100 text-amber-800 text-[10px] font-bold rounded-full uppercase tracking-wider";
                siapkanDatabaseDummyLokal();
            } else {
                document.getElementById('appModeBadge').className = "inline-block px-3 py-1 bg-green-100 text-green-800 text-[10px] font-bold rounded-full uppercase tracking-wider";
            }
            jalankanJam();
            loadSettings();
        }

        // Timer real-time
        function jalankanJam() {
            setInterval(() => {
                const now = new Date();
                document.getElementById('currentTimeDisplay').innerHTML = `<i class="far fa-clock text-blue-500 mr-1.5"></i>Waktu Sinkron: ${now.toLocaleString('id-ID')}`;
            }, 1000);
        }

        // Loader control
        function loading(status) {
            const overlay = document.getElementById('loadingOverlay');
            if (status) {
                overlay.classList.remove('hidden');
            } else {
                overlay.classList.add('hidden');
            }
        }

        // ================= PERSISTENSI SETTINGS SPREADSHEET (LOCALSTORAGE) =================
        function loadSettings() {
            const savedUrl = localStorage.getItem('sipinter_ss_url') || "";
            document.getElementById('settingsSpreadsheetUrl').value = savedUrl;
            perbaruiIndikatorSpreadsheet(savedUrl);
        }

        function perbaruiIndikatorSpreadsheet(url) {
            const indicator = document.getElementById('activeSpreadsheetIndicator');
            if (url) {
                // Ekstrak ID Spreadsheet untuk estetika tampilan
                try {
                    const match = url.match(/\/d\/([a-zA-Z0-9-_]+)/);
                    const ssId = match ? match[1].substring(0, 10) + "..." : "Custom URL";
                    indicator.innerHTML = `<i class="fas fa-link text-emerald-500 mr-1 animate-pulse"></i> Sheet: ${ssId}`;
                    indicator.title = url;
                } catch (e) {
                    indicator.innerHTML = `<i class="fas fa-link text-emerald-500 mr-1"></i> Sheet: Custom`;
                }
            } else {
                indicator.innerHTML = `<i class="fas fa-link text-blue-500 mr-1"></i> Spreadsheet: Default Proyek`;
                indicator.title = "Menggunakan active spreadsheet bawaan Apps Script";
            }
        }

        function bukaModalSettings() {
            document.getElementById('settingsModal').classList.remove('hidden');
        }

        function tutupModalSettings() {
            document.getElementById('settingsModal').classList.add('hidden');
        }

        function simpanSettings() {
            const url = document.getElementById('settingsSpreadsheetUrl').value.trim();
            localStorage.setItem('sipinter_ss_url', url);
            perbaruiIndikatorSpreadsheet(url);
            tutupModalSettings();
            
            // Reload peta bed jika user sudah masuk
            if (currentUserWard) {
                dapatkanBeds();
            }
            alert("Koneksi Spreadsheet berhasil disimpan!");
        }

        async function inisialisasiSpreadsheet() {
            const url = document.getElementById('settingsSpreadsheetUrl').value.trim();
            if (!url) {
                alert("Harap masukkan URL Google Spreadsheet tujuan terlebih dahulu sebelum melakukan inisialisasi!");
                return;
            }
            if (!confirm("⚠️ PENTING: Tindakan ini akan mengosongkan sheet target di spreadsheet tersebut dan membuat ulang 120 Bed kosong. Lanjutkan?")) {
                return;
            }

            const res = await fetchAPI("initDatabase", { spreadsheetUrl: url });
            if (res.status === "success") {
                alert("Selamat! Inisialisasi Database baru sukses terbuat di Google Spreadsheet Anda. Silakan hubungkan & gunakan.");
                simpanSettings();
            } else {
                alert("Inisialisasi gagal: " + (res.message || "Periksa izin share Google Sheet Anda (Anyone can edit/Share ke email eksekutor)."));
            }
        }

        // ================= KOMUNIKASI FRONTEND <-> BACKEND API =================
        async function fetchAPI(action, payload) {
            loading(true);
            try {
                // Sisipkan URL spreadsheet aktif jika disimpan di LocalStorage
                const ssUrl = localStorage.getItem('sipinter_ss_url') || "";
                
                if (IS_PREVIEW) {
                    // Simulasi Delay Latency Server
                    return await new Promise(resolve => setTimeout(() => resolve(simulasiBackend(action, payload)), 500));
                } else {
                    const response = await fetch(GAS_URL, {
                        method: 'POST',
                        headers: { 'Content-Type': 'text/plain' },
                        body: JSON.stringify({ 
                            action: action, 
                            payload: payload,
                            spreadsheetUrl: ssUrl
                        })
                    });
                    return await response.json();
                }
            } catch (err) {
                alert("Koneksi gagal atau GAS URL belum dikonfigurasi dengan benar.");
                return { status: "error", message: err.toString() };
            } finally {
                loading(false);
            }
        }

        // ================= PROSES AUTENTIKASI =================
        async function prosesLogin() {
            const user = document.getElementById('username').value.trim();
            const pass = document.getElementById('password').value.trim();

            if (!user || !pass) {
                tampilkanErrorLogin("Username dan Password tidak boleh kosong!");
                return;
            }

            const res = await fetchAPI("login", { username: user, password: pass });
            if (res.status === "success") {
                currentUserWard = res.data.ruangan;
                document.getElementById('headerWardName').innerText = currentUserWard;
                document.getElementById('loginScreen').style.display = 'none';
                document.getElementById('appScreen').classList.remove('hidden');
                
                await dapatkanBeds();
            } else {
                tampilkanErrorLogin("Autentikasi Gagal! Periksa kembali Username & Password ruangan Anda.");
            }
        }

        function tampilkanErrorLogin(msg) {
            const errBox = document.getElementById('loginError');
            document.getElementById('loginErrorMsg').innerText = msg;
            errBox.classList.remove('hidden');
        }

        function prosesLogout() {
            if (confirm("Apakah perawat ingin keluar dari sistem SI-PINTER ruangan ini?")) {
                currentUserWard = "";
                document.getElementById('username').value = "";
                document.getElementById('password').value = "";
                document.getElementById('loginError').classList.add('hidden');
                document.getElementById('appScreen').classList.add('hidden');
                document.getElementById('loginScreen').style.display = 'flex';
            }
        }

        // ================= PETA TAB MENU =================
        function switchTab(tab) {
            document.getElementById('view-dashboard').classList.add('hidden');
            document.getElementById('view-riwayat').classList.add('hidden');
            
            document.getElementById('tab-dashboard').className = "px-4 py-2 text-blue-200 hover:text-white rounded-lg font-bold text-xs uppercase tracking-wider transition-all";
            document.getElementById('tab-riwayat').className = "px-4 py-2 text-blue-200 hover:text-white rounded-lg font-bold text-xs uppercase tracking-wider transition-all";

            document.getElementById(`view-${tab}`).classList.remove('hidden');
            document.getElementById(`tab-${tab}`).className = "px-4 py-2 bg-blue-800 text-white rounded-lg font-bold text-xs uppercase tracking-wider transition-all shadow-sm";

            if (tab === 'riwayat') {
                dapatkanRiwayat();
            }
        }

        // ================= LOGIKA BED MANAGEMENT =================
        async function dapatkanBeds() {
            const res = await fetchAPI("getBeds", { ruangan: currentUserWard });
            if (res.status === "success") {
                currentBedData = res.data;
                renderPetaBed();
            }
        }

        function renderPetaBed() {
            const container = document.getElementById('bedContainer');
            container.innerHTML = "";
            let terisiCount = 0;
            let kosongCount = 0;

            currentBedData.forEach((bed, index) => {
                const terisi = bed.id_pasien !== "";
                if (terisi) terisiCount++; else kosongCount++;

                const bgClass = terisi ? "bg-red-500 border-red-600 text-white hover:bg-red-600" : "bg-green-500 border-green-600 text-white hover:bg-green-600";
                const icon = terisi ? "fa-procedures" : "fa-bed";
                const namaPasien = terisi ? bed.nama : "KOSONG (Tersedia)";
                const subDetail = terisi ? `<span class="block text-[9px] text-white/90 font-medium truncate mt-0.5">RM: ${bed.rm}</span>` : `<span class="block text-[9px] text-white/70 italic">Siap Terisi</span>`;

                container.innerHTML += `
                    <div onclick="bukaModalBed(${index})" class="transition-all-200 border-b-4 rounded-xl p-3 flex flex-col justify-between h-28 cursor-pointer shadow-sm relative overflow-hidden ${bgClass}">
                        <div class="flex justify-between items-center">
                            <span class="text-xs font-black tracking-wider bg-black/25 px-2 py-0.5 rounded-md">BED ${bed.no_bed}</span>
                            <i class="fas ${icon} text-sm opacity-80"></i>
                        </div>
                        <div class="mt-2 flex-1">
                            <h4 class="font-bold text-xs truncate max-w-full leading-tight" title="${namaPasien}">${namaPasien}</h4>
                            ${subDetail}
                        </div>
                        ${terisi ? '<div class="absolute bottom-1 right-2"><span class="flex h-2 w-2 relative"><span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-white opacity-75"></span><span class="relative inline-flex rounded-full h-2 w-2 bg-white"></span></span></div>' : ''}
                    </div>
                `;
            });

            document.getElementById('statKosong').innerText = kosongCount;
            document.getElementById('statTerisi').innerText = terisiCount;
        }

        // ================= KELOLA DATA DI DIALOG MODAL =================
        function bukaModalBed(index) {
            const bed = currentBedData[index];
            
            // Atur Header Modal
            document.getElementById('modalBedBadge').innerText = `BED ${bed.no_bed}`;
            document.getElementById('formBedId').value = bed.no_bed;
            document.getElementById('formPasienId').value = bed.id_pasien;

            // Masukkan data ke form
            document.getElementById('formNama').value = bed.nama;
            document.getElementById('formRM').value = bed.rm;
            document.getElementById('formDPJP').value = bed.dpjp;
            document.getElementById('formDokterLain').value = bed.dokter_lain;
            document.getElementById('formS').value = bed.s;
            document.getElementById('formB').value = bed.b;
            document.getElementById('formA').value = bed.a;
            document.getElementById('formR').value = bed.r;

            const terisi = bed.id_pasien !== "";

            if (terisi) {
                document.getElementById('modalTitle').innerText = "Dokumentasi & Handover SBAR Pasien";
                document.getElementById('divTglMasuk').classList.remove('hidden');
                document.getElementById('formTglMasuk').value = bed.tgl_masuk;
                document.getElementById('divTerminasi').classList.remove('hidden');
                document.getElementById('formOutcome').value = ""; // Reset outcome select
                document.getElementById('lastUpdateInfo').innerHTML = `<i class="fas fa-clock mr-1 text-blue-500"></i> Update Terakhir: ${bed.waktu_update || '-'}`;
                document.getElementById('btnSimpan').innerText = "UPDATE DATA & SBAR";
            } else {
                document.getElementById('modalTitle').innerText = "Penerimaan Pasien Baru Rawat Inap";
                document.getElementById('divTglMasuk').classList.add('hidden');
                document.getElementById('divTerminasi').classList.add('hidden');
                document.getElementById('lastUpdateInfo').innerText = "Sistem siap mencatatkan rekam medis pasien masuk.";
                document.getElementById('btnSimpan').innerText = "DAFTARKAN PASIEN";
            }

            document.getElementById('bedModal').classList.remove('hidden');
        }

        function tutupModal() {
            document.getElementById('bedModal').classList.add('hidden');
        }

        async function simpanData() {
            const noBed = document.getElementById('formBedId').value;
            const nama = document.getElementById('formNama').value.trim();
            const rm = document.getElementById('formRM').value.trim();
            const dpjp = document.getElementById('formDPJP').value.trim();
            const dLain = document.getElementById('formDokterLain').value.trim();
            const sVal = document.getElementById('formS').value.trim();
            const bVal = document.getElementById('formB').value.trim();
            const aVal = document.getElementById('formA').value.trim();
            const rVal = document.getElementById('formR').value.trim();

            if (!nama || !rm) {
                alert("Harap lengkapi Nama Pasien dan No. Rekam Medis (RM)!");
                return;
            }

            // Membangun payload SBAR yang aman & tersinkronisasi
            const payload = {
                ruangan: currentUserWard,
                no_bed: noBed,
                id_pasien: document.getElementById('formPasienId').value || "PASIEN-" + Date.now(),
                nama: nama,
                rm: rm,
                dpjp: dpjp || "-",
                dokter_lain: dLain || "-",
                s: sVal,
                b: bVal,
                a: aVal,
                r: rVal,
                waktu_update: new Date().toLocaleString('id-ID')
            };

            const res = await fetchAPI("saveBed", payload);
            if (res.status === "success") {
                tutupModal();
                await dapatkanBeds();
            } else {
                alert("Gagal mengupdate database bed. Silakan coba kembali.");
            }
        }

        async function prosesTerminasi() {
            const outcome = document.getElementById('formOutcome').value;
            const noBed = document.getElementById('formBedId').value;
            const idPasien = document.getElementById('formPasienId').value;

            if (!outcome) {
                alert("Silakan tentukan status Outcome kepulangan pasien!");
                return;
            }

            if (!confirm(`Konfirmasi Pelepasan Bed: Apakah pasien di Bed ${noBed} ini dideklarasikan "${outcome}"?`)) {
                return;
            }

            const payload = {
                ruangan: currentUserWard,
                no_bed: noBed,
                id_pasien: idPasien,
                outcome: outcome,
                tgl_keluar: new Date().toLocaleString('id-ID')
            };

            const res = await fetchAPI("discharge", payload);
            if (res.status === "success") {
                tutupModal();
                await dapatkanBeds();
            } else {
                alert("Gagal melepaskan bed. Periksa koneksi.");
            }
        }

        // ================= ARSIP & RIWAYAT PASIEN =================
        async function dapatkanRiwayat() {
            const res = await fetchAPI("getHistory", { ruangan: currentUserWard });
            if (res.status === "success") {
                currentHistoryData = res.data;
                renderTabelRiwayat(currentHistoryData);
            }
        }

        function renderTabelRiwayat(data) {
            const tbody = document.getElementById('historyTableBody');
            tbody.innerHTML = "";

            if (data.length === 0) {
                tbody.innerHTML = `
                    <tr>
                        <td colspan="6" class="p-8 text-center text-slate-400 font-bold">
                            <i class="fas fa-folder-open text-4xl block mb-2 text-slate-300"></i>
                            Belum ada rekam medis keluar di ruangan ${currentUserWard}.
                        </td>
                    </tr>
                `;
                return;
            }

            data.forEach(p => {
                let badgeClass = "bg-slate-100 text-slate-800";
                if (p.outcome === "Pulang / Sembuh") badgeClass = "bg-green-100 text-green-800";
                else if (p.outcome === "Atas Permintaan Sendiri (APS)") badgeClass = "bg-amber-100 text-amber-800";
                else if (p.outcome === "Meninggal Dunia") badgeClass = "bg-red-100 text-red-800";
                else if (p.outcome === "Pindah Ruangan Lain") badgeClass = "bg-purple-100 text-purple-800";
                else if (p.outcome === "Rujuk RS Lain") badgeClass = "bg-blue-100 text-blue-800";

                tbody.innerHTML += `
                    <tr class="hover:bg-slate-50/50 transition">
                        <td class="p-4">
                            <span class="block font-bold text-slate-800 text-xs sm:text-sm">${p.nama}</span>
                            <span class="block text-[10px] text-slate-400 font-medium">Ward: ${p.ruangan || currentUserWard}</span>
                        </td>
                        <td class="p-4 font-semibold text-slate-700 text-xs sm:text-sm">${p.rm}</td>
                        <td class="p-4 text-slate-600 font-medium text-xs sm:text-sm">${p.dpjp || '-'}</td>
                        <td class="p-4 text-slate-500 text-xs">${p.tgl_masuk || '-'}</td>
                        <td class="p-4 text-slate-500 text-xs">${p.tgl_keluar || '-'}</td>
                        <td class="p-4">
                            <span class="inline-flex px-2.5 py-1 text-[10px] font-extrabold rounded-lg ${badgeClass}">
                                ${p.outcome}
                            </span>
                        </td>
                    </tr>
                `;
            });
        }

        function cariRiwayat() {
            const key = document.getElementById('searchInput').value.toLowerCase();
            const terfilter = currentHistoryData.filter(p => 
                p.nama.toLowerCase().includes(key) || 
                p.rm.toLowerCase().includes(key) || 
                p.dpjp.toLowerCase().includes(key)
            );
            renderTabelRiwayat(terfilter);
        }

        // ================= BACKEND SIMULATOR (UNTUK MODE PREVIEW LOKAL) =================
        let dbLokalBeds = {};
        let dbLokalHistory = {};

        function siapkanDatabaseDummyLokal() {
            const rList = ["IRNA CENDANA", "IRNA NUSA INDAH", "IRNA FLAMBOYAN"];
            rList.forEach(ruang => {
                dbLokalBeds[ruang] = Array.from({length: 40}, (_, i) => ({
                    no_bed: i + 1, id_pasien: "", nama: "", rm: "", dpjp: "", dokter_lain: "", tgl_masuk: "", s: "", b: "", a: "", r: "", waktu_update: ""
                }));
                dbLokalHistory[ruang] = [];
            });

            // Isi Data Dummy awal agar tidak kosong
            dbLokalBeds["IRNA CENDANA"][0] = {
                no_bed: 1, id_pasien: "P-DUMMY-101", nama: "Tn. Rahmat Wijaya", rm: "RM-09121", 
                dpjp: "dr. Suroto, Sp.PD", dokter_lain: "dr. Indah (Cardio)", tgl_masuk: "27/5/2026, 08.10.15", 
                s: "Sesak napas berkurang setelah nebulizer", b: "Koma 1 hari yang lalu, riwayat Asma akut", 
                a: "Suara paru wheezing berkurang, TD 120/80 mmHg", r: "Lanjutkan terapi O2 nasal 3 L/m", 
                waktu_update: "27/5/2026, 14.30.22"
            };
            dbLokalBeds["IRNA CENDANA"][4] = {
                no_bed: 5, id_pasien: "P-DUMMY-102", nama: "Ny. Aminah", rm: "RM-08762", 
                dpjp: "dr. Larasati, Sp.OG", dokter_lain: "-", tgl_masuk: "26/5/2026, 12.00.00", 
                s: "Nyeri luka post operasi sectio caesarea skala 4", b: "Post SC H-1 atas indikasi PEB", 
                a: "Luka bersih tidak ada rembesan darah, TD 130/80 mmHg", r: "Kelola nyeri dengan ketorolac inj, pertahankan bed rest", 
                waktu_update: "27/5/2026, 11.15.10"
            };
        }

        function simulasiBackend(action, payload) {
            if (action === "login") {
                const akunSistem = {
                    "Irnacendana": {pass: "Cendana12", ruang: "IRNA CENDANA"},
                    "Irnanusaindah": {pass: "Nusaindah1", ruang: "IRNA NUSA INDAH"},
                    "Irnaflamboyan": {pass: "Flamboyan123", ruang: "IRNA FLAMBOYAN"},
                    "admin": {pass: "edudigital", ruang: "IRNA CENDANA"},
                    "peserta": {pass: "edudigital", ruang: "IRNA NUSA INDAH"}
                };

                const validasi = akunSistem[payload.username];
                if (validasi && validasi.pass === payload.password) {
                    return { status: "success", data: { ruangan: validasi.ruang } };
                }
                return { status: "error", message: "Gagal masuk" };
            }

            if (action === "getBeds") {
                return { status: "success", data: dbLokalBeds[payload.ruangan] };
            }

            if (action === "saveBed") {
                const arr = dbLokalBeds[payload.ruangan];
                const index = arr.findIndex(b => b.no_bed == payload.no_bed);
                
                // Pertahankan tanggal masuk jika ini adalah update SBAR
                if (index !== -1) {
                    payload.tgl_masuk = arr[index].tgl_masuk || new Date().toLocaleString('id-ID');
                    arr[index] = payload;
                    return { status: "success" };
                }
                return { status: "error" };
            }

            if (action === "discharge") {
                const arr = dbLokalBeds[payload.ruangan];
                const index = arr.findIndex(b => b.no_bed == payload.no_bed);
                
                if (index !== -1) {
                    const pasien = arr[index];
                    pasien.outcome = payload.outcome;
                    pasien.tgl_keluar = payload.tgl_keluar;
                    pasien.ruangan = payload.ruangan;

                    // Masukkan ke riwayat
                    dbLokalHistory[payload.ruangan].unshift(pasien);

                    // Reset Bed agar kosong kembali
                    arr[index] = {
                        no_bed: payload.no_bed, id_pasien: "", nama: "", rm: "", dpjp: "", dokter_lain: "", tgl_masuk: "", s: "", b: "", a: "", r: "", waktu_update: ""
                    };
                    return { status: "success" };
                }
                return { status: "error" };
            }

            if (action === "getHistory") {
                return { status: "success", data: dbLokalHistory[payload.ruangan] };
            }

            if (action === "initDatabase") {
                return { status: "success" };
            }
        }
    </script>
</body>
</html>
