<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Buku Kas Kelas Profesional</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome untuk Ikon -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts Inter & JetBrains Mono -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; }
        .font-mono-num { font-family: 'JetBrains Mono', monospace; }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen pb-12">

    <!-- Header / Navbar -->
    <header class="bg-indigo-700 text-white shadow-md">
        <div class="max-w-6xl mx-auto px-4 py-5 flex flex-col sm:flex-row justify-between items-center gap-3">
            <div class="flex items-center gap-3">
                <div class="bg-white/10 p-3 rounded-xl backdrop-blur-md">
                    <i class="fa-solid fa-book-open text-xl text-indigo-100"></i>
                </div>
                <div>
                    <h1 class="text-xl font-bold tracking-tight">Buku Kas Keuangan Kelas</h1>
                    <p class="text-xs text-indigo-200">Pencatatan Pemasukan, Pengeluaran, & Saldo Transparan</p>
                </div>
            </div>
            <div class="flex items-center gap-2">
                <button onclick="bukaModalTransaksi('masuk')" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold px-3.5 py-2 rounded-lg shadow transition flex items-center gap-1.5">
                    <i class="fa-solid fa-circle-plus"></i> Catat Pemasukan
                </button>
                <button onclick="bukaModalTransaksi('keluar')" class="bg-rose-600 hover:bg-rose-700 text-white text-xs font-semibold px-3.5 py-2 rounded-lg shadow transition flex items-center gap-1.5">
                    <i class="fa-solid fa-circle-minus"></i> Catat Pengeluaran
                </button>
            </div>
        </div>
    </header>

    <!-- Main Container -->
    <main class="max-w-6xl mx-auto px-4 mt-6 space-y-6">

        <!-- Notifikasi / Custom Alert -->
        <div id="notifBox" class="hidden p-4 rounded-xl text-sm font-medium transition shadow-sm border"></div>

        <!-- Dashboard Ringkasan Keuangan -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
            <!-- Saldo Kas -->
            <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200 flex items-center justify-between">
                <div>
                    <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">Saldo Kas Saat Ini</p>
                    <h3 id="txtTotalSaldo" class="text-2xl font-bold text-slate-900 mt-1 font-mono-num">Rp 0</h3>
                </div>
                <div class="w-12 h-12 bg-indigo-50 border border-indigo-100 rounded-xl flex items-center justify-center text-indigo-600 text-xl">
                    <i class="fa-solid fa-wallet"></i>
                </div>
            </div>
            <!-- Total Pemasukan -->
            <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200 flex items-center justify-between">
                <div>
                    <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">Total Pemasukan</p>
                    <h3 id="txtTotalMasuk" class="text-2xl font-bold text-emerald-600 mt-1 font-mono-num">Rp 0</h3>
                </div>
                <div class="w-12 h-12 bg-emerald-50 border border-emerald-100 rounded-xl flex items-center justify-center text-emerald-600 text-xl">
                    <i class="fa-solid fa-arrow-trend-up"></i>
                </div>
            </div>
            <!-- Total Pengeluaran -->
            <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200 flex items-center justify-between">
                <div>
                    <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">Total Pengeluaran</p>
                    <h3 id="txtTotalKeluar" class="text-2xl font-bold text-rose-600 mt-1 font-mono-num">Rp 0</h3>
                </div>
                <div class="w-12 h-12 bg-rose-50 border border-rose-100 rounded-xl flex items-center justify-center text-rose-600 text-xl">
                    <i class="fa-solid fa-arrow-trend-down"></i>
                </div>
            </div>
        </div>

        <!-- Tabel Buku Kas -->
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
            <div class="p-5 border-b border-slate-200 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-3 bg-slate-50/50">
                <div>
                    <h3 class="font-bold text-slate-800 text-base">Riwayat Transaksi Kas Kelas</h3>
                    <p class="text-xs text-slate-500">Anda dapat mengubah atau menghapus catatan jika terjadi kesalahan.</p>
                </div>
                <div class="flex items-center gap-2 w-full sm:w-auto">
                    <select id="filterKategori" onchange="renderTransaksi()" class="text-xs border border-slate-300 rounded-lg px-3 py-2 bg-white focus:outline-none focus:border-indigo-500 font-medium">
                        <option value="semua">Semua Transaksi</option>
                        <option value="masuk">Pemasukan Saja</option>
                        <option value="keluar">Pengeluaran Saja</option>
                    </select>
                    <button onclick="resetData()" class="text-xs text-slate-600 hover:text-rose-600 p-2 rounded-lg border border-slate-300 bg-white transition shadow-sm font-medium" title="Reset Semua Data">
                        <i class="fa-solid fa-trash-can"></i> Kosongkan Buku
                    </button>
                </div>
            </div>

            <!-- Tabel Utama -->
            <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse text-sm">
                    <thead>
                        <tr class="bg-slate-100 text-slate-600 text-xs uppercase tracking-wider border-b border-slate-200 font-semibold">
                            <th class="py-3.5 px-4">Tanggal</th>
                            <th class="py-3.5 px-4">Keterangan / Uraian</th>
                            <th class="py-3.5 px-4 text-right">Pemasukan (+)</th>
                            <th class="py-3.5 px-4 text-right">Pengeluaran (-)</th>
                            <th class="py-3.5 px-4 text-right">Saldo Akhir</th>
                            <th class="py-3.5 px-4 text-center">Aksi</th>
                        </tr>
                    </thead>
                    <tbody id="tabelTransaksiBody" class="divide-y divide-slate-100">
                        <!-- Data dimasukkan via JS -->
                    </tbody>
                </table>
            </div>

            <!-- State Kosong -->
            <div id="emptyState" class="hidden py-16 text-center">
                <div class="text-slate-300 text-4xl mb-2"><i class="fa-solid fa-receipt"></i></div>
                <p class="text-slate-600 text-sm font-semibold">Belum ada catatan transaksi kas.</p>
                <p class="text-slate-400 text-xs mt-1">Gunakan tombol di atas untuk menambah pemasukan atau pengeluaran.</p>
            </div>
        </div>
    </main>

    <!-- Modal Form Tambah / Edit Transaksi -->
    <div id="modalTransaksi" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-4 hidden">
        <div class="bg-white rounded-2xl shadow-2xl max-w-md w-full overflow-hidden transform transition-all border border-slate-200">
            <div class="px-6 py-4 border-b border-slate-200 flex justify-between items-center bg-slate-50">
                <h3 id="modalTitle" class="font-bold text-slate-800 text-base">Form Transaksi Kas</h3>
                <button onclick="tutupModal()" class="text-slate-400 hover:text-slate-600 text-lg">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <form id="formTransaksi" onsubmit="simpanTransaksi(event)" class="p-6 space-y-4">
                <input type="hidden" id="editIndex">
                <input type="hidden" id="jenisTransaksi">
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Tanggal</label>
                    <input type="date" id="inputTanggal" required class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm focus:outline-none focus:border-indigo-500 bg-slate-50 font-medium">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Keterangan / Keperluan (Contoh: Iuran Kas Minggu 1 / Beli Spidol)</label>
                    <input type="text" id="inputKeterangan" placeholder="Masukkan keterangan..." required class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm focus:outline-none focus:border-indigo-500 bg-slate-50 font-medium">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-600 mb-1">Nominal (Rp)</label>
                    <div class="relative">
                        <span class="absolute inset-y-0 left-0 pl-3 flex items-center text-xs font-bold text-slate-400">Rp</span>
                        <input type="number" id="inputNominal" placeholder="0" min="1" required class="w-full border border-slate-300 rounded-xl pl-9 pr-3 py-2 text-sm focus:outline-none focus:border-indigo-500 bg-slate-50 font-mono-num font-semibold">
                    </div>
                </div>
                <div class="flex justify-end gap-2 pt-2">
                    <button type="button" onclick="tutupModal()" class="px-4 py-2 rounded-xl border border-slate-300 text-slate-700 text-xs font-semibold hover:bg-slate-100 transition">Batal</button>
                    <button type="submit" class="px-5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold shadow transition">Simpan Data</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Script Aplikasi Kas -->
    <script>
        let dataTransaksi = JSON.parse(localStorage.getItem('kas_kelas_pro_data')) || [];

        document.addEventListener('DOMContentLoaded', () => {
            document.getElementById('inputTanggal').valueAsDate = new Date();
            renderTransaksi();
        });

        function formatRupiah(angka) {
            return new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0 }).format(angka);
        }

        function tampilkanNotif(pesan, tipe = 'sukses') {
            const box = document.getElementById('notifBox');
            box.innerText = pesan;
            box.className = `p-4 rounded-xl text-sm font-medium transition shadow-sm border ${tipe === 'sukses' ? 'bg-emerald-50 text-emerald-800 border-emerald-200' : 'bg-rose-50 text-rose-800 border-rose-200'}`;
            box.classList.remove('hidden');
            setTimeout(() => {
                box.classList.add('hidden');
            }, 3500);
        }

        function bukaModalTransaksi(jenis, index = null) {
            const titleElem = document.getElementById('modalTitle');
            document.getElementById('editIndex').value = index !== null ? index : '';
            document.getElementById('jenisTransaksi').value = jenis;

            if (index !== null) {
                const t = dataTransaksi[index];
                document.getElementById('inputTanggal').value = t.tanggal;
                document.getElementById('inputKeterangan').value = t.keterangan;
                document.getElementById('inputNominal').value = t.nominal;
                document.getElementById('jenisTransaksi').value = t.jenis;
                
                titleElem.innerText = t.jenis === 'masuk' ? 'Edit Pemasukan Kas' : 'Edit Pengeluaran Kas';
            } else {
                document.getElementById('inputKeterangan').value = '';
                document.getElementById('inputNominal').value = '';
                document.getElementById('inputTanggal').valueAsDate = new Date();
                
                titleElem.innerText = jenis === 'masuk' ? 'Catat Pemasukan Kas' : 'Catat Pengeluaran Kas';
            }
            document.getElementById('modalTransaksi').classList.remove('hidden');
        }

        function tutupModal() {
            document.getElementById('modalTransaksi').classList.add('hidden');
        }

        function simpanTransaksi(e) {
            e.preventDefault();
            const editIndex = document.getElementById('editIndex').value;
            const jenis = document.getElementById('jenisTransaksi').value;
            const tanggal = document.getElementById('inputTanggal').value;
            const keterangan = document.getElementById('inputKeterangan').value;
            const nominal = parseFloat(document.getElementById('inputNominal').value);

            const dataBaru = { tanggal, keterangan, jenis, nominal };

            if (editIndex !== "") {
                dataTransaksi[editIndex] = dataBaru;
                tampilkanNotif('Data transaksi berhasil diperbarui!');
            } else {
                dataTransaksi.push(dataBaru);
                tampilkanNotif(jenis === 'masuk' ? 'Pemasukan kas berhasil dicatat!' : 'Pengeluaran kas berhasil dicatat!');
            }

            simpanDanRender();
            tutupModal();
        }

        function hapusTransaksi(index) {
            if (confirm('Yakin ingin menghapus catatan transaksi ini? Saldo akan disesuaikan secara otomatis.')) {
                dataTransaksi.splice(index, 1);
                simpanDanRender();
                tampilkanNotif('Transaksi berhasil dihapus.', 'info');
            }
        }

        function resetData() {
            if (confirm('PERINGATAN: Seluruh buku kas kelas akan dikosongkan! Lanjutkan?')) {
                dataTransaksi = [];
                simpanDanRender();
                tampilkanNotif('Buku kas berhasil dikosongkan.', 'info');
            }
        }

        function simpanDanRender() {
            localStorage.setItem('kas_kelas_pro_data', JSON.stringify(dataTransaksi));
            renderTransaksi();
        }

        function renderTransaksi() {
            const filter = document.getElementById('filterKategori').value;
            const tbody = document.getElementById('tabelTransaksiBody');
            const emptyState = document.getElementById('emptyState');
            
            tbody.innerHTML = '';

            let summaryMasuk = 0;
            let summaryKeluar = 0;

            dataTransaksi.forEach(t => {
                if (t.jenis === 'masuk') summaryMasuk += t.nominal;
                else summaryKeluar += t.nominal;
            });

            const runningTotal = summaryMasuk - summaryKeluar;

            // Update Ringkasan Dashboard
            document.getElementById('txtTotalSaldo').innerText = formatRupiah(runningTotal);
            document.getElementById('txtTotalMasuk').innerText = formatRupiah(summaryMasuk);
            document.getElementById('txtTotalKeluar').innerText = formatRupiah(summaryKeluar);

            if (dataTransaksi.length === 0) {
                emptyState.classList.remove('hidden');
                return;
            } else {
                emptyState.classList.add('hidden');
            }

            // Hitung saldo berjalan baris per baris
            let currentBalance = 0;
            let calculatedRows = dataTransaksi.map((t, idx) => {
                if (t.jenis === 'masuk') {
                    currentBalance += t.nominal;
                } else {
                    currentBalance -= t.nominal;
                }
                return { ...t, balance: currentBalance, originalIndex: idx };
            });

            let finalFilteredRows = calculatedRows;
            if (filter !== 'semua') {
                finalFilteredRows = calculatedRows.filter(t => t.jenis === filter);
            }

            if (finalFilteredRows.length === 0) {
                emptyState.classList.remove('hidden');
                return;
            }

            finalFilteredRows.forEach((t) => {
                const tr = document.createElement('tr');
                tr.className = 'hover:bg-slate-50 transition border-b border-slate-100';
                
                const masukText = t.jenis === 'masuk' ? formatRupiah(t.nominal) : '-';
                const keluarText = t.jenis === 'keluar' ? formatRupiah(t.nominal) : '-';
                const masukClass = t.jenis === 'masuk' ? 'text-emerald-600 font-semibold font-mono-num' : 'text-slate-400';
                const keluarClass = t.jenis === 'keluar' ? 'text-rose-600 font-semibold font-mono-num' : 'text-slate-400';

                tr.innerHTML = `
                    <td class="py-3.5 px-4 text-xs text-slate-500 font-medium">${t.tanggal}</td>
                    <td class="py-3.5 px-4 text-sm font-medium text-slate-800">${t.keterangan}</td>
                    <td class="py-3.5 px-4 text-right text-sm ${masukClass}">${masukText}</td>
                    <td class="py-3.5 px-4 text-right text-sm ${keluarClass}">${keluarText}</td>
                    <td class="py-3.5 px-4 text-right text-sm font-bold text-slate-900 font-mono-num">${formatRupiah(t.balance)}</td>
                    <td class="py-3.5 px-4 text-center">
                        <div class="flex items-center justify-center gap-1">
                            <button onclick="bukaModalTransaksi('${t.jenis}', ${t.originalIndex})" class="text-indigo-600 hover:text-indigo-800 text-xs p-1.5 transition rounded-lg hover:bg-indigo-50" title="Edit Transaksi">
                                <i class="fa-solid fa-pen-to-square"></i>
                            </button>
                            <button onclick="hapusTransaksi(${t.originalIndex})" class="text-slate-400 hover:text-rose-600 text-xs p-1.5 transition rounded-lg hover:bg-rose-50" title="Hapus Transaksi">
                                <i class="fa-solid fa-trash"></i>
                            </button>
                        </div>
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }
    </script>
</body>
</html>

