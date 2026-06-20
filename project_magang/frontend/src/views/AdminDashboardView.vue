<template>
  <div class="flex min-h-screen bg-slate-50 font-sans text-slate-900">
    <!-- SIDEBAR -->
    <aside class="w-64 bg-slate-900 text-white flex flex-col shadow-xl fixed h-full z-50">
      <div class="p-6">
        <div class="flex items-center gap-4 mb-8 border-b border-slate-700 pb-6">
          <div class="bg-blue-600 p-3 rounded-lg shadow text-white">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 14l9-5-9-5-9 5 9 5V10l-9 5-9-5V7l9 5z" />
            </svg>
          </div>
          <div>
            <h2 class="font-bold text-2xl tracking-tight text-white">SKPM</h2>
            <p class="text-sm text-blue-300 font-medium">STIE SBI</p>
          </div>
        </div>

        <nav class="space-y-3">
          <button @click="currentPage = 'dashboard'" 
            :class="['w-full flex items-center gap-3 p-4 rounded-lg transition-all font-medium text-base', currentPage === 'dashboard' ? 'bg-blue-600 text-white shadow' : 'hover:bg-slate-800 text-slate-300 hover:text-white']">
            <span class="text-xl">📊</span>
            <span>Dashboard Admin</span>
          </button>
          
          <button @click="currentPage = 'manage-users'" 
            :class="['w-full flex items-center gap-3 p-4 rounded-lg transition-all font-medium text-base', currentPage === 'manage-users' ? 'bg-blue-600 text-white shadow' : 'hover:bg-slate-800 text-slate-300 hover:text-white']">
            <span class="text-xl">👥</span>
            <span>Manajemen User</span>
          </button>

          <button @click="handleLogout" 
            class="w-full flex items-center gap-3 p-4 rounded-lg transition-all font-medium text-base bg-red-600/20 text-red-400 hover:bg-red-600/30 mt-8">
            <span class="text-xl">🚪</span>
            <span>Logout Sistem</span>
          </button>
        </nav>
      </div>
    </aside>

    <!-- MAIN CONTENT -->
    <main class="flex-1 ml-64 p-8 overflow-y-auto">
      <!-- DASHBOARD VIEW -->
      <div v-if="currentPage === 'dashboard'">
        <header class="flex flex-col md:flex-row md:justify-between md:items-center gap-6 mb-8">
          <div>
            <h1 class="text-3xl font-bold text-slate-900">Panel Kendali Utama</h1>
            <p class="text-slate-600 text-base mt-1">Super Admin • STIE SBI Yogyakarta</p>
          </div>
          <div class="bg-white px-6 py-3 rounded-xl shadow border border-slate-300 flex items-center gap-4">
            <div class="w-12 h-12 bg-blue-600 rounded-full flex items-center justify-center text-white font-bold text-xl">SA</div>
            <div class="text-left">
              <p class="text-base font-bold text-slate-900">Super Admin</p>
              <p class="text-sm text-green-600 font-semibold mt-1 flex items-center gap-1">
                <span class="w-2 h-2 rounded-full bg-green-500"></span> Online
              </p>
            </div>
          </div>
        </header>

        <!-- Statistik Cards -->
        <div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-6 mb-8">
          <div class="bg-blue-600 p-6 rounded-xl shadow text-white">
            <p class="text-base font-semibold text-blue-100 mb-2">Total Mahasiswa</p>
            <p class="text-4xl font-bold">{{ stats.total_mahasiswa }}</p>
          </div>
          <div class="bg-white p-6 rounded-xl shadow border border-slate-300">
            <p class="text-base font-semibold text-slate-600 mb-2">Antrean Validasi</p>
            <p class="text-4xl font-bold text-amber-600">{{ stats.total_pending }}</p>
          </div>
          <div class="bg-white p-6 rounded-xl shadow border border-slate-300">
            <p class="text-base font-semibold text-slate-600 mb-2">Telah Disahkan</p>
            <p class="text-4xl font-bold text-green-600">{{ stats.total_valid }}</p>
          </div>
          <div class="bg-white p-6 rounded-xl shadow border border-slate-300">
            <p class="text-base font-semibold text-slate-600 mb-2">Ditolak</p>
            <p class="text-4xl font-bold text-red-600">{{ stats.total_tolak }}</p>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
          <!-- KOLOM KIRI -->
          <div class="lg:col-span-5 space-y-6">
            <!-- Form Tambah Kategori -->
            <div class="bg-white rounded-xl shadow border border-slate-300 overflow-hidden">
              <div class="p-6 border-b border-slate-300 bg-slate-100">
                <h2 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                  <span class="text-orange-500 text-2xl">✨</span> Tambah Kategori Baru
                </h2>
                <p class="text-base text-slate-600 mt-1">Isi formulir untuk menambahkan kategori kegiatan SKPM.</p>
              </div>
              
              <form @submit.prevent="submitKategori" class="p-6 space-y-5">
                <div>
                  <label class="block text-base font-bold text-slate-800 mb-2">Bidang Kegiatan</label>
                  <input v-model="newKategori.bidang" type="text" placeholder="Contoh: Seminar, Workshop, Lomba" 
                         class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none text-base text-slate-900" required />
                </div>

                <div>
                  <label class="block text-base font-bold text-slate-800 mb-2">Nama Kegiatan <span class="text-red-500">*</span></label>
                  <input v-model="newKategori.nama_kegiatan" type="text" placeholder="Detail kegiatan..." 
                         class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none text-base text-slate-900" required />
                  <p v-if="kategoriError" class="text-red-500 text-sm mt-1">{{ kategoriError }}</p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                  <div>
                    <label class="block text-base font-bold text-slate-800 mb-2">Partisipasi (Peran)</label>
                    <input v-model="newKategori.partisipasi" type="text" placeholder="Contoh: Ketua, Anggota" 
                           class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none text-base text-slate-900" />
                  </div>
                  <div>
                    <label class="block text-base font-bold text-slate-800 mb-2">Tingkatan / Level</label>
                    <select v-model="newKategori.level" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none text-base text-slate-900" required>
                      <option value="" disabled selected>-- Pilih Level --</option>
                      <option value="Lokal/Daerah">Tingkat Lokal / Daerah</option>
                      <option value="Nasional">Tingkat Nasional</option>
                      <option value="Internasional">Tingkat Internasional</option>
                    </select>
                  </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                  <div>
                    <label class="block text-base font-bold text-slate-800 mb-2">Sifat Kegiatan</label>
                    <select v-model="newKategori.sifat" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none text-base text-slate-900" required>
                      <option value="Pilihan">Sifat Pilihan</option>
                      <option value="Wajib">Sifat Wajib</option>
                    </select>
                  </div>
                  <div>
                    <label class="block text-base font-bold text-slate-800 mb-2">Bobot Poin</label>
                    <input v-model="newKategori.bobot_poin" type="number" placeholder="Nilai poin" 
                           class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none text-xl font-bold text-slate-900" required />
                  </div>
                </div>

                <button type="submit" :disabled="loadingKategori" 
                        class="w-full bg-slate-900 hover:bg-slate-800 text-white py-4 rounded-lg font-bold text-base transition-all shadow flex items-center justify-center gap-2 mt-4">
                  {{ loadingKategori ? 'Menyimpan...' : '✨ Simpan Kategori' }}
                </button>
              </form>
            </div>

            <!-- Daftar Kategori Kegiatan -->
            <div class="bg-white rounded-xl shadow border border-slate-300 overflow-hidden">
              <div class="p-6 border-b border-slate-300 bg-slate-100">
                <h2 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                  <span class="text-green-500 text-2xl">📋</span> Daftar Kategori Kegiatan
                </h2>
                <p class="text-base text-slate-600 mt-1">Seluruh kategori yang tersedia di sistem.</p>
              </div>
              <div class="max-h-[400px] overflow-y-auto">
                <table class="w-full text-left border-collapse">
                  <thead class="bg-slate-200 text-slate-800 text-sm font-bold sticky top-0 shadow-sm">
                    <tr>
                      <th class="py-3 px-4 w-16 text-center">No</th>
                      <th class="py-3 px-4">Nama Kegiatan</th>
                      <th class="py-3 px-4 text-center">Poin</th>
                      <th class="py-3 px-4 text-center">Aksi</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-200">
                    <tr v-for="(kat, index) in paginatedKategori" :key="kat.id" class="hover:bg-slate-50 transition-colors">
                      <td class="py-3 px-4 text-center">{{ (kategoriPage - 1) * kategoriItemsPerPage + index + 1 }}</td>
                      <td class="py-3 px-4">
                        <p class="font-bold text-slate-800">{{ kat.nama_kegiatan }}</p>
                        <p class="text-xs text-slate-500 mt-0.5">{{ kat.bidang }} • {{ kat.level }} • {{ kat.sifat }}</p>
                      </td>
                      <td class="py-3 px-4 text-center">
                        <span class="inline-block px-3 py-1 bg-blue-100 text-blue-800 font-bold rounded-lg text-sm">{{ kat.bobot_poin }}</span>
                      </td>
                      <td class="py-3 px-4 text-center">
                        <button @click="editKategori(kat)" class="px-3 py-1.5 bg-amber-500 hover:bg-amber-600 text-white rounded-lg font-semibold text-xs transition-colors mr-2">✏️ Edit</button>
                        <button @click="hapusKategori(kat.id)" class="px-3 py-1.5 bg-red-600 hover:bg-red-700 text-white rounded-lg font-semibold text-xs transition-colors">🗑️ Hapus</button>
                      </td>
                    </tr>
                    <tr v-if="listKategori.length === 0">
                      <td colspan="4" class="py-8 text-center text-slate-500 font-medium">Belum ada kategori terdaftar.</td>
                    </tr>
                  </tbody>
                </table>
              </div>
              <div v-if="listKategori.length > kategoriItemsPerPage" class="p-4 border-t border-slate-300 bg-slate-100 flex justify-between items-center">
                <span class="text-xs font-bold text-slate-500">Halaman {{ kategoriPage }} dari {{ kategoriTotalPages }}</span>
                <div class="flex gap-2">
                  <button @click="kategoriPage--" :disabled="kategoriPage === 1" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">← Prev</button>
                  <button @click="kategoriPage++" :disabled="kategoriPage === kategoriTotalPages" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">Next →</button>
                </div>
              </div>
            </div>

            <!-- Form Plotting DPA -->
            <div class="bg-blue-600 rounded-xl shadow-lg overflow-hidden">
              <div class="p-6 border-b border-blue-500">
                <h2 class="text-xl font-bold text-white flex items-center gap-2">
                  <span class="text-2xl">🤝</span> Plotting DPA
                </h2>
                <p class="text-base text-blue-100 mt-1">Hubungkan mahasiswa dengan Dosen Pembimbing.</p>
              </div>
              
              <form @submit.prevent="assignDPA" class="p-6 space-y-5">
                <div>
                  <label class="block text-sm font-bold text-blue-100 mb-2">Pilih Mahasiswa (Belum Punya DPA)</label>
                  <select v-model="assignment.mahasiswa_id" class="w-full p-4 bg-blue-500/30 border border-blue-400 rounded-lg text-base text-white outline-none focus:ring-2 focus:ring-white" required>
                    <option value="">-- Pilih Mahasiswa --</option>
                    <option v-for="mhs in unassignedMhs" :key="mhs.id" :value="mhs.id">
                      {{ mhs.full_name || mhs.username }} ({{ mhs.nim_nip || '-' }})
                    </option>
                  </select>
                </div>
                
                <div>
                  <label class="block text-sm font-bold text-blue-100 mb-2">Pilih Dosen Pembimbing (DPA)</label>
                  <select v-model="assignment.dpa_id" class="w-full p-4 bg-blue-500/30 border border-blue-400 rounded-lg text-base text-white outline-none focus:ring-2 focus:ring-white" required>
                    <option value="">-- Pilih DPA --</option>
                    <option v-for="dpa in dpaList" :key="dpa.id" :value="dpa.id">
                      {{ dpa.full_name || dpa.username }} ({{ dpa.nim_nip || '-' }})
                    </option>
                  </select>
                </div>
                
                <button type="submit" :disabled="loadingAssign" class="w-full bg-white text-blue-600 py-4 rounded-lg font-bold text-base hover:bg-blue-50 transition shadow flex items-center justify-center gap-2 mt-4">
                  {{ loadingAssign ? 'Memproses...' : '🔗 Hubungkan DPA' }}
                </button>
              </form>
            </div>
          </div>

          <!-- KOLOM KANAN -->
          <div class="lg:col-span-7 space-y-6">
            <!-- Tabel Antrean Validasi -->
            <div class="bg-white rounded-xl shadow border border-slate-300 overflow-hidden">
              <div class="p-6 border-b border-slate-300 bg-slate-100">
                <h2 class="text-xl font-bold text-slate-900">Antrean Validasi Final</h2>
                <p class="text-base text-slate-600 mt-1">Daftar pengajuan yang menunggu persetujuan final dari Super Admin.</p>
              </div>
              
              <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse">
                  <thead class="bg-slate-200 text-slate-800 text-sm font-bold border-b-2 border-slate-300">
                    <tr>
                      <th class="py-3 px-4 w-16 text-center">No</th>
                      <th class="py-3 px-4">Mahasiswa & DPA</th>
                      <th class="py-3 px-4">Detail Kegiatan</th>
                      <th class="py-3 px-4 text-center">Poin</th>
                      <th class="py-3 px-4 text-center">Status</th>
                      <th class="py-3 px-4 text-center">Aksi</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-200">
                    <tr v-for="(log, index) in paginatedLogs" :key="log.id" class="hover:bg-slate-50 transition-colors">
                      <td class="py-3 px-4 text-center">{{ (logsPage - 1) * logsItemsPerPage + index + 1 }}</td>
                      <td class="py-3 px-4">
                        <p class="font-bold text-slate-900 text-sm">{{ log.mahasiswa_nama || '-' }}</p>
                        <p class="text-xs text-slate-500">NIM: {{ log.nim || log.mahasiswa_nim || '-' }}</p>
                        <span class="inline-block mt-1 text-[10px] bg-purple-100 text-purple-700 px-2 py-0.5 rounded-md">DPA: {{ log.dpa_nama || log.dpa_username || '-' }}</span>
                      </td>
                      <td class="py-3 px-4">
                        <p class="font-semibold text-slate-800 text-sm">{{ log.judul_kegiatan || '-' }}</p>
                        <p class="text-xs text-slate-500 mt-1">{{ formatDate(log.created_at) }}</p>
                      </td>
                      <td class="py-3 px-4 text-center">
                        <span class="inline-block px-2 py-1 rounded-lg bg-blue-100 text-blue-800 font-bold text-sm">{{ log.poin || log.bobot_poin_kategori || 0 }}</span>
                      </td>
                      <td class="py-3 px-4 text-center">
                        <span :class="getStatusBadgeClass(log.status_dpa || log.status)" class="px-2 py-1 rounded-full text-[10px] font-bold">
                          {{ formatStatusLabel(log.status_dpa || log.status) }}
                        </span>
                      </td>
                      <td class="py-3 px-4 text-center">
                        <div class="flex gap-2 justify-center">
                          <button @click="updateStatus(log.id, 'approved_final')" class="w-8 h-8 bg-green-500 hover:bg-green-600 text-white rounded-lg transition-all flex items-center justify-center text-sm" title="Setujui">✓</button>
                          <button @click="openRejectModal(log.id)" class="w-8 h-8 bg-red-500 hover:bg-red-600 text-white rounded-lg transition-all flex items-center justify-center text-sm" title="Tolak">✕</button>
                        </div>
                      </td>
                    </tr>
                    <tr v-if="filteredLogs.length === 0">
                      <td colspan="6" class="py-12 text-center text-slate-500 font-medium">📋 Tidak ada antrean validasi</td>
                    </tr>
                  </tbody>
                </table>
              </div>

              <div v-if="filteredLogs.length > 0" class="p-4 border-t border-slate-300 bg-slate-100 flex justify-between items-center">
                <span class="text-xs font-bold text-slate-500">Halaman {{ logsPage }} dari {{ logsTotalPages }}</span>
                <div class="flex gap-2">
                  <button @click="prevPage" :disabled="logsPage === 1" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">← Prev</button>
                  <button @click="nextPage" :disabled="logsPage === logsTotalPages" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">Next →</button>
                </div>
              </div>
            </div>

            <!-- Daftar Plotting DPA & Mahasiswa -->
            <div class="bg-white rounded-xl shadow border border-slate-300 overflow-hidden">
              <div class="p-6 border-b border-slate-300 bg-slate-100">
                <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4">
                  <div>
                    <h2 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                      <span class="text-purple-500 text-2xl">👥</span> Daftar Plotting DPA & Mahasiswa
                    </h2>
                    <p class="text-base text-slate-600 mt-1">Seluruh mahasiswa yang sudah memiliki Dosen Pembimbing.</p>
                  </div>
                  <div class="relative">
                    <span class="absolute inset-y-0 left-0 pl-3 flex items-center text-slate-500">🔍</span>
                    <input v-model="searchPlotting" type="text" placeholder="Cari Nama atau NIM..." class="w-full sm:w-64 pl-10 pr-4 py-2 border border-slate-300 rounded-lg focus:outline-none focus:border-blue-500 text-sm" />
                  </div>
                </div>
              </div>
              
              <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse">
                  <thead class="bg-slate-200 text-slate-800 text-sm font-bold border-b-2 border-slate-300">
                    <tr>
                      <th class="py-3 px-4 w-16 text-center">No</th>
                      <th class="py-3 px-4">Nama Mahasiswa</th>
                      <th class="py-3 px-4">NIM</th>
                      <th class="py-3 px-4 text-center">Total Poin</th>
                      <th class="py-3 px-4">Dosen Pembimbing</th>
                      <th class="py-3 px-4">NIP DPA</th>
                      <th class="py-3 px-4 text-center">Aksi</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-200">
                    <tr v-for="(item, index) in paginatedPlotting" :key="item.id" class="hover:bg-slate-50 transition-colors">
                      <td class="py-3 px-4 text-center">{{ (plottingPage - 1) * plottingItemsPerPage + index + 1 }}</td>
                      <td class="py-3 px-4"><p class="font-bold text-slate-800 text-sm">{{ item.full_name || item.username || '-' }}</p></td>
                      <td class="py-3 px-4"><span class="font-mono text-sm">{{ item.nim_nip || '-' }}</span></td>
                      <td class="py-3 px-4 text-center"><span :class="item.total_poin >= 100 ? 'bg-green-100 text-green-700' : 'bg-amber-100 text-amber-700'" class="inline-block px-2 py-1 rounded-lg font-bold text-sm">{{ item.total_poin || 0 }} Poin</span></td>
                      <td class="py-3 px-4"><div class="flex items-center gap-2"><span class="w-6 h-6 bg-green-100 border border-green-300 text-green-700 rounded-full flex items-center justify-center text-xs font-bold">✓</span><span class="font-semibold text-slate-800">{{ item.dpa_name }}</span></div></td>
                      <td class="py-3 px-4"><span class="text-xs text-slate-600">{{ item.dpa_nip || '-' }}</span></td>
                      <td class="py-3 px-4 text-center"><button @click="hapusPlotting(item.id, item.full_name)" class="px-3 py-1.5 bg-red-600 hover:bg-red-700 text-white rounded-lg font-semibold text-xs transition-colors">🗑️ Hapus Plot</button></td>
                    </tr>
                    <tr v-if="filteredPlotting.length === 0"><td colspan="7" class="py-12 text-center text-slate-500 font-medium">📋 Belum ada mahasiswa yang memiliki DPA</td></tr>
                  </tbody>
                </table>
              </div>

              <div v-if="filteredPlotting.length > 0" class="p-4 border-t border-slate-300 bg-slate-100 flex justify-between items-center">
                <span class="text-xs font-bold text-slate-500">Halaman {{ plottingPage }} dari {{ plottingTotalPages }}</span>
                <div class="flex gap-2">
                  <button @click="plottingPage > 1 ? plottingPage-- : null" :disabled="plottingPage === 1" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">← Prev</button>
                  <button @click="plottingPage < plottingTotalPages ? plottingPage++ : null" :disabled="plottingPage === plottingTotalPages" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">Next →</button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- MANAGE USERS VIEW -->
      <div v-if="currentPage === 'manage-users'">
        <div class="manage-users-container">
          <header class="flex flex-col md:flex-row md:justify-between md:items-center gap-6 mb-8">
            <div>
              <h1 class="text-3xl font-bold text-slate-900">Manajemen User</h1>
              <p class="text-slate-600 text-base mt-1">Kelola data mahasiswa, dosen, akademik, dan kemahasiswaan</p>
            </div>
            <div class="flex gap-3">
              <button @click="fetchUsers" class="bg-green-600 hover:bg-green-700 text-white px-4 py-3 rounded-lg font-bold transition-all shadow flex items-center gap-2">
                <span class="text-xl">🔄</span> Refresh
              </button>
              <button @click="openAddUserModal" class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-3 rounded-lg font-bold transition-all shadow flex items-center gap-2">
                <span class="text-xl">➕</span> Tambah User Baru
              </button>
            </div>
          </header>

          <!-- Tabs -->
          <div class="bg-white rounded-xl shadow border border-slate-300 overflow-hidden mb-6">
            <div class="border-b border-slate-300 bg-slate-50">
              <div class="flex flex-wrap gap-2 p-3">
                <button @click="userTab = 'mahasiswa'; resetPagination()" :class="['px-6 py-3 rounded-lg font-bold transition-all', userTab === 'mahasiswa' ? 'bg-blue-600 text-white shadow' : 'text-slate-600 hover:bg-slate-200']">🎓 Mahasiswa ({{ allMahasiswa.length }})</button>
                <button @click="userTab = 'dosen'; resetPagination()" :class="['px-6 py-3 rounded-lg font-bold transition-all', userTab === 'dosen' ? 'bg-blue-600 text-white shadow' : 'text-slate-600 hover:bg-slate-200']">👨‍🏫 Dosen/DPA ({{ allDosen.length }})</button>
                <button @click="userTab = 'akademik'; resetPagination()" :class="['px-6 py-3 rounded-lg font-bold transition-all', userTab === 'akademik' ? 'bg-blue-600 text-white shadow' : 'text-slate-600 hover:bg-slate-200']">📚 Akademik ({{ allAkademik.length }})</button>
                <button @click="userTab = 'kemahasiswaan'; resetPagination()" :class="['px-6 py-3 rounded-lg font-bold transition-all', userTab === 'kemahasiswaan' ? 'bg-blue-600 text-white shadow' : 'text-slate-600 hover:bg-slate-200']">🎯 Kemahasiswaan ({{ allKemahasiswaan.length }})</button>
                <button @click="userTab = 'admin'; resetPagination()" :class="['px-6 py-3 rounded-lg font-bold transition-all', userTab === 'admin' ? 'bg-blue-600 text-white shadow' : 'text-slate-600 hover:bg-slate-200']">👑 Admin ({{ allAdmin.length }})</button>
              </div>
            </div>

            <!-- Search Bar -->
            <div class="p-5 border-b border-slate-300 bg-white">
              <div class="relative">
                <span class="absolute inset-y-0 left-0 pl-3 flex items-center text-slate-500">🔍</span>
                <input v-model="searchUser" type="text" placeholder="Cari berdasarkan nama, NIM/NIP, atau email..." class="w-full pl-10 pr-4 py-3 border-2 border-slate-300 rounded-lg focus:outline-none focus:border-blue-500 text-base" />
              </div>
            </div>

            <!-- Loading Indicator -->
            <div v-if="loadingUsers" class="flex justify-center items-center py-12">
              <div class="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>
              <span class="ml-3 text-slate-600">Memuat data user...</span>
            </div>

            <!-- MAHASISWA TABLE -->
            <div v-if="userTab === 'mahasiswa' && !loadingUsers" class="overflow-x-auto">
              <table class="w-full text-left border-collapse">
                <thead class="bg-slate-200 text-slate-800 text-sm font-bold sticky top-0 shadow-sm">
                  <tr>
                    <th class="py-3 px-4 w-16 text-center">No</th>
                    <th class="py-3 px-4">Nama Lengkap</th>
                    <th class="py-3 px-4">NIM</th>
                    <th class="py-3 px-4">Email</th>
                    <th class="py-3 px-4">No. Telepon</th>
                    <th class="py-3 px-4">DPA</th>
                    <th class="py-3 px-4 text-center">Total Poin</th>
                    <th class="py-3 px-4 text-center">Aksi</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  <tr v-for="(mhs, index) in paginatedMahasiswa" :key="mhs.id" class="hover:bg-slate-50 transition-colors">
                    <td class="py-3 px-4 text-center">{{ (mahasiswaPage - 1) * itemsPerPage + index + 1 }}</td>
                    <td class="py-3 px-4 font-semibold">{{ mhs.full_name || mhs.username || '-' }}</td>
                    <td class="py-3 px-4 font-mono text-sm">{{ mhs.nim_nip || '-' }}</td>
                    <td class="py-3 px-4">{{ mhs.email || '-' }}</td>
                    <td class="py-3 px-4">{{ mhs.no_telp || '-' }}</td>
                    <td class="py-3 px-4">
                      <span v-if="mhs.dpa_pembimbing" class="text-green-600 font-medium">{{ mhs.dpa_pembimbing.full_name || mhs.dpa_pembimbing.username }}</span>
                      <span v-else class="text-amber-600 text-sm">Belum ada DPA</span>
                    </td>
                    <td class="py-3 px-4 text-center"><span class="font-bold text-blue-600">{{ mhs.total_poin || 0 }}</span></td>
                    <td class="py-3 px-4 text-center">
                      <button @click="editUser(mhs)" class="px-3 py-1.5 bg-amber-500 hover:bg-amber-600 text-white rounded-lg font-semibold text-xs transition-colors mr-2">✏️ Edit</button>
                      <button @click="hapusUser(mhs.id, mhs.full_name || mhs.username)" class="px-3 py-1.5 bg-red-600 hover:bg-red-700 text-white rounded-lg font-semibold text-xs transition-colors">🗑️ Hapus</button>
                    </td>
                  </tr>
                  <tr v-if="filteredMahasiswa.length === 0">
                    <td colspan="8" class="py-12 text-center text-slate-500 font-medium">📋 Tidak ada data mahasiswa <button @click="fetchUsers" class="ml-3 text-blue-600 underline">Refresh</button></td>
                  </tr>
                </tbody>
              </table>
              <div v-if="filteredMahasiswa.length > 0" class="p-4 border-t border-slate-300 bg-slate-100 flex justify-between items-center">
                <span class="text-xs font-bold text-slate-500">Halaman {{ mahasiswaPage }} dari {{ mahasiswaTotalPages }}</span>
                <div class="flex gap-2"><button @click="mahasiswaPage--" :disabled="mahasiswaPage === 1" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">← Prev</button><button @click="mahasiswaPage++" :disabled="mahasiswaPage === mahasiswaTotalPages" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">Next →</button></div>
              </div>
            </div>

            <!-- DOSEN TABLE -->
            <div v-if="userTab === 'dosen' && !loadingUsers" class="overflow-x-auto">
              <table class="w-full text-left border-collapse">
                <thead class="bg-slate-200 text-slate-800 text-sm font-bold sticky top-0 shadow-sm">
                  <tr><th class="py-3 px-4 w-16 text-center">No</th><th class="py-3 px-4">Nama Lengkap</th><th class="py-3 px-4">NIP</th><th class="py-3 px-4">Email</th><th class="py-3 px-4">No. Telepon</th><th class="py-3 px-4 text-center">Jml Bimbingan</th><th class="py-3 px-4 text-center">Aksi</th></tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  <tr v-for="(dosen, index) in paginatedDosen" :key="dosen.id" class="hover:bg-slate-50 transition-colors">
                    <td class="py-3 px-4 text-center">{{ (dosenPage - 1) * itemsPerPage + index + 1 }}</td>
                    <td class="py-3 px-4 font-semibold">{{ dosen.full_name || dosen.username || '-' }}</td>
                    <td class="py-3 px-4 font-mono text-sm">{{ dosen.nim_nip || '-' }}</td>
                    <td class="py-3 px-4">{{ dosen.email || '-' }}</td>
                    <td class="py-3 px-4">{{ dosen.no_telp || '-' }}</td>
                    <td class="py-3 px-4 text-center"><span class="inline-block px-2 py-1 bg-purple-100 text-purple-700 rounded-lg text-xs font-bold">{{ dosen.jumlah_bimbingan || 0 }} Mhs</span></td>
                    <td class="py-3 px-4 text-center"><button @click="editUser(dosen)" class="px-3 py-1.5 bg-amber-500 hover:bg-amber-600 text-white rounded-lg font-semibold text-xs transition-colors mr-2">✏️ Edit</button><button @click="hapusUser(dosen.id, dosen.full_name || dosen.username)" class="px-3 py-1.5 bg-red-600 hover:bg-red-700 text-white rounded-lg font-semibold text-xs transition-colors">🗑️ Hapus</button></td>
                  </tr>
                  <tr v-if="filteredDosen.length === 0"><td colspan="7" class="py-12 text-center text-slate-500 font-medium">📋 Tidak ada data dosen <button @click="fetchUsers" class="ml-3 text-blue-600 underline">Refresh</button></td></tr>
                </tbody>
              </table>
              <div v-if="filteredDosen.length > 0" class="p-4 border-t border-slate-300 bg-slate-100 flex justify-between items-center">
                <span class="text-xs font-bold text-slate-500">Halaman {{ dosenPage }} dari {{ dosenTotalPages }}</span>
                <div class="flex gap-2"><button @click="dosenPage--" :disabled="dosenPage === 1" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">← Prev</button><button @click="dosenPage++" :disabled="dosenPage === dosenTotalPages" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">Next →</button></div>
              </div>
            </div>

            <!-- AKADEMIK TABLE -->
            <div v-if="userTab === 'akademik' && !loadingUsers" class="overflow-x-auto">
              <table class="w-full text-left border-collapse">
                <thead class="bg-slate-200 text-slate-800 text-sm font-bold sticky top-0 shadow-sm">
                  <tr><th class="py-3 px-4 w-16 text-center">No</th><th class="py-3 px-4">Nama Lengkap</th><th class="py-3 px-4">Email</th><th class="py-3 px-4">No. Telepon</th><th class="py-3 px-4 text-center">Aksi</th></tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  <tr v-for="(akademik, index) in paginatedAkademik" :key="akademik.id" class="hover:bg-slate-50 transition-colors">
                    <td class="py-3 px-4 text-center">{{ (akademikPage - 1) * itemsPerPage + index + 1 }}</td>
                    <td class="py-3 px-4 font-semibold">{{ akademik.full_name || akademik.username || '-' }}</td>
                    <td class="py-3 px-4">{{ akademik.email || '-' }}</td>
                    <td class="py-3 px-4">{{ akademik.no_telp || '-' }}</td>
                    <td class="py-3 px-4 text-center"><button @click="editUser(akademik)" class="px-3 py-1.5 bg-amber-500 hover:bg-amber-600 text-white rounded-lg font-semibold text-xs transition-colors mr-2">✏️ Edit</button><button @click="hapusUser(akademik.id, akademik.full_name || akademik.username)" class="px-3 py-1.5 bg-red-600 hover:bg-red-700 text-white rounded-lg font-semibold text-xs transition-colors">🗑️ Hapus</button></td>
                  </tr>
                  <tr v-if="filteredAkademik.length === 0"><td colspan="5" class="py-12 text-center text-slate-500 font-medium">📋 Tidak ada data akademik <button @click="fetchUsers" class="ml-3 text-blue-600 underline">Refresh</button></td></tr>
                </tbody>
              </table>
              <div v-if="filteredAkademik.length > 0" class="p-4 border-t border-slate-300 bg-slate-100 flex justify-between items-center">
                <span class="text-xs font-bold text-slate-500">Halaman {{ akademikPage }} dari {{ akademikTotalPages }}</span>
                <div class="flex gap-2"><button @click="akademikPage--" :disabled="akademikPage === 1" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">← Prev</button><button @click="akademikPage++" :disabled="akademikPage === akademikTotalPages" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">Next →</button></div>
              </div>
            </div>

            <!-- KEMAHASISWAAN TABLE -->
            <div v-if="userTab === 'kemahasiswaan' && !loadingUsers" class="overflow-x-auto">
              <table class="w-full text-left border-collapse">
                <thead class="bg-slate-200 text-slate-800 text-sm font-bold sticky top-0 shadow-sm">
                  <tr><th class="py-3 px-4 w-16 text-center">No</th><th class="py-3 px-4">Nama Lengkap</th><th class="py-3 px-4">Email</th><th class="py-3 px-4">No. Telepon</th><th class="py-3 px-4 text-center">Aksi</th></tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  <tr v-for="(kemahasiswaan, index) in paginatedKemahasiswaan" :key="kemahasiswaan.id" class="hover:bg-slate-50 transition-colors">
                    <td class="py-3 px-4 text-center">{{ (kemahasiswaanPage - 1) * itemsPerPage + index + 1 }}</td>
                    <td class="py-3 px-4 font-semibold">{{ kemahasiswaan.full_name || kemahasiswaan.username || '-' }}</td>
                    <td class="py-3 px-4">{{ kemahasiswaan.email || '-' }}</td>
                    <td class="py-3 px-4">{{ kemahasiswaan.no_telp || '-' }}</td>
                    <td class="py-3 px-4 text-center"><button @click="editUser(kemahasiswaan)" class="px-3 py-1.5 bg-amber-500 hover:bg-amber-600 text-white rounded-lg font-semibold text-xs transition-colors mr-2">✏️ Edit</button><button @click="hapusUser(kemahasiswaan.id, kemahasiswaan.full_name || kemahasiswaan.username)" class="px-3 py-1.5 bg-red-600 hover:bg-red-700 text-white rounded-lg font-semibold text-xs transition-colors">🗑️ Hapus</button></td>
                  </tr>
                  <tr v-if="filteredKemahasiswaan.length === 0"><td colspan="5" class="py-12 text-center text-slate-500 font-medium">📋 Tidak ada data kemahasiswaan <button @click="fetchUsers" class="ml-3 text-blue-600 underline">Refresh</button></td></tr>
                </tbody>
              </table>
              <div v-if="filteredKemahasiswaan.length > 0" class="p-4 border-t border-slate-300 bg-slate-100 flex justify-between items-center">
                <span class="text-xs font-bold text-slate-500">Halaman {{ kemahasiswaanPage }} dari {{ kemahasiswaanTotalPages }}</span>
                <div class="flex gap-2"><button @click="kemahasiswaanPage--" :disabled="kemahasiswaanPage === 1" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">← Prev</button><button @click="kemahasiswaanPage++" :disabled="kemahasiswaanPage === kemahasiswaanTotalPages" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">Next →</button></div>
              </div>
            </div>

            <!-- ADMIN TABLE -->
            <div v-if="userTab === 'admin' && !loadingUsers" class="overflow-x-auto">
              <table class="w-full text-left border-collapse">
                <thead class="bg-slate-200 text-slate-800 text-sm font-bold sticky top-0 shadow-sm">
                  <tr><th class="py-3 px-4 w-16 text-center">No</th><th class="py-3 px-4">Nama Lengkap</th><th class="py-3 px-4">Email</th><th class="py-3 px-4">No. Telepon</th><th class="py-3 px-4 text-center">Aksi</th></tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  <tr v-for="(admin, index) in paginatedAdmin" :key="admin.id" class="hover:bg-slate-50 transition-colors">
                    <td class="py-3 px-4 text-center">{{ (adminPage - 1) * itemsPerPage + index + 1 }}</td>
                    <td class="py-3 px-4 font-semibold">{{ admin.full_name || admin.username || '-' }}</td>
                    <td class="py-3 px-4">{{ admin.email || '-' }}</td>
                    <td class="py-3 px-4">{{ admin.no_telp || '-' }}</td>
                    <td class="py-3 px-4 text-center"><button @click="editUser(admin)" class="px-3 py-1.5 bg-amber-500 hover:bg-amber-600 text-white rounded-lg font-semibold text-xs transition-colors mr-2">✏️ Edit</button><button @click="hapusUser(admin.id, admin.full_name || admin.username)" class="px-3 py-1.5 bg-red-600 hover:bg-red-700 text-white rounded-lg font-semibold text-xs transition-colors">🗑️ Hapus</button></td>
                  </tr>
                  <tr v-if="filteredAdmin.length === 0"><td colspan="5" class="py-12 text-center text-slate-500 font-medium">📋 Tidak ada data admin <button @click="fetchUsers" class="ml-3 text-blue-600 underline">Refresh</button></td></tr>
                </tbody>
              </table>
              <div v-if="filteredAdmin.length > 0" class="p-4 border-t border-slate-300 bg-slate-100 flex justify-between items-center">
                <span class="text-xs font-bold text-slate-500">Halaman {{ adminPage }} dari {{ adminTotalPages }}</span>
                <div class="flex gap-2"><button @click="adminPage--" :disabled="adminPage === 1" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">← Prev</button><button @click="adminPage++" :disabled="adminPage === adminTotalPages" class="px-3 py-1 bg-white border border-slate-300 rounded-lg text-xs font-bold hover:bg-slate-50 disabled:opacity-50">Next →</button></div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </main>

    <!-- MODAL ADD/EDIT USER -->
    <transition name="modal">
      <div v-if="showAddUserModal || showEditUserModal" class="fixed inset-0 bg-slate-900/80 z-[60] flex items-center justify-center p-4 overflow-y-auto" @click.self="closeUserModal">
        <div class="bg-white rounded-xl w-full max-w-2xl p-8 shadow-2xl border border-slate-300 max-h-[90vh] overflow-y-auto">
          <h3 class="text-2xl font-bold text-slate-900 mb-2">{{ showEditUserModal ? 'Edit Data User' : 'Tambah User Baru' }}</h3>
          <p class="text-slate-600 text-base mb-6 border-b border-slate-200 pb-4">{{ showEditUserModal ? 'Perbarui informasi user ini' : 'Isi formulir untuk menambahkan user baru ke sistem' }}</p>
          
          <div class="space-y-6">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div><label class="block text-base font-bold text-slate-800 mb-2">Role <span class="text-red-500">*</span></label><select v-model="userForm.role" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none" required><option value="mahasiswa">Mahasiswa</option><option value="dosen">Dosen / DPA</option><option value="akademik">Akademik</option><option value="kemahasiswaan">Kemahasiswaan</option><option value="admin">Admin</option></select></div>
              <div><label class="block text-base font-bold text-slate-800 mb-2">Username <span class="text-red-500">*</span></label><input v-model="userForm.username" type="text" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none" required /></div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div><label class="block text-base font-bold text-slate-800 mb-2">Nama Lengkap</label><input v-model="userForm.full_name" type="text" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none" /></div>
              <div><label class="block text-base font-bold text-slate-800 mb-2">Email</label><input v-model="userForm.email" type="email" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none" /></div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div><label class="block text-base font-bold text-slate-800 mb-2">{{ userForm.role === 'mahasiswa' ? 'NIM' : (userForm.role === 'dosen' ? 'NIP' : 'NIM/NIP (Opsional)' ) }}</label><input v-model="userForm.nim_nip" type="text" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none" /></div>
              <div><label class="block text-base font-bold text-slate-800 mb-2">No. Telepon</label><input v-model="userForm.no_telp" type="text" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none" /></div>
            </div>

            <div>
              <label class="block text-base font-bold text-slate-800 mb-2">Password <span class="text-red-500">*</span><span v-if="showEditUserModal" class="text-sm font-normal text-slate-500 ml-2">(Kosongkan jika tidak ingin mengubah)</span></label>
              <input v-model="userForm.password" type="password" :required="!showEditUserModal" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none" :placeholder="showEditUserModal ? 'Masukkan password baru jika ingin mengubah' : 'Masukkan password'" />
            </div>
          </div>
          
          <div class="flex gap-4 mt-8 pt-6 border-t border-slate-200">
            <button @click="closeUserModal" class="flex-1 py-4 bg-slate-200 border border-slate-400 text-slate-800 rounded-lg font-bold hover:bg-slate-300 transition-colors">Batal</button>
            <button @click="showEditUserModal ? updateUser() : createUser()" :disabled="loadingUser" class="flex-1 py-4 bg-blue-600 text-white rounded-lg font-bold hover:bg-blue-700 transition-colors">{{ loadingUser ? 'Memproses...' : (showEditUserModal ? 'Simpan Perubahan' : 'Tambah User') }}</button>
          </div>
        </div>
      </div>
    </transition>

    <!-- MODAL EDIT KATEGORI -->
    <transition name="modal">
      <div v-if="showEditKategoriModal" class="fixed inset-0 bg-slate-900/80 z-[60] flex items-center justify-center p-4" @click.self="showEditKategoriModal = false">
        <div class="bg-white rounded-xl w-full max-w-2xl p-8 shadow-2xl border border-slate-300">
          <h3 class="text-2xl font-bold text-slate-900 mb-2">Edit Data Kategori</h3>
          <p class="text-slate-600 text-base mb-6 border-b border-slate-200 pb-4">Perbarui informasi kategori ini.</p>
          
          <div class="space-y-6">
            <div><label class="block text-base font-bold text-slate-800 mb-2">Bidang Kegiatan</label><input v-model="selectedKategori.bidang" type="text" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none" required /></div>
            <div><label class="block text-base font-bold text-slate-800 mb-2">Nama Kegiatan</label><input v-model="selectedKategori.nama_kegiatan" type="text" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none" required /></div>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6"><div><label class="block text-base font-bold text-slate-800 mb-2">Partisipasi</label><input v-model="selectedKategori.partisipasi" type="text" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none" /></div><div><label class="block text-base font-bold text-slate-800 mb-2">Level</label><select v-model="selectedKategori.level" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none"><option value="Lokal/Daerah">Lokal/Daerah</option><option value="Nasional">Nasional</option><option value="Internasional">Internasional</option></select></div></div>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6"><div><label class="block text-base font-bold text-slate-800 mb-2">Sifat</label><select v-model="selectedKategori.sifat" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none"><option value="Pilihan">Pilihan</option><option value="Wajib">Wajib</option></select></div><div><label class="block text-base font-bold text-slate-800 mb-2">Bobot Poin</label><input v-model="selectedKategori.bobot_poin" type="number" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-blue-600 rounded-lg outline-none" /></div></div>
          </div>
          
          <div class="flex gap-4 mt-8 pt-6 border-t border-slate-200"><button @click="showEditKategoriModal = false" class="flex-1 py-4 bg-slate-200 border border-slate-400 text-slate-800 rounded-lg font-bold hover:bg-slate-300 transition-colors">Batal</button><button @click="saveEditKategori" class="flex-1 py-4 bg-blue-600 text-white rounded-lg font-bold hover:bg-blue-700 transition-colors">Simpan Perubahan</button></div>
        </div>
      </div>
    </transition>

    <!-- MODAL TOLAK PENGAJUAN -->
    <transition name="modal">
      <div v-if="showRejectModal" class="fixed inset-0 bg-slate-900/80 z-[60] flex items-center justify-center p-4" @click.self="closeRejectModal">
        <div class="bg-white rounded-xl w-full max-w-md p-8 shadow-2xl border border-slate-300">
          <h3 class="text-2xl font-bold text-slate-900 mb-2">Tolak Pengajuan</h3>
          <p class="text-slate-600 text-base mb-6 border-b border-slate-200 pb-4">Berikan alasan penolakan.</p>
          
          <div class="space-y-4"><div><label class="block text-base font-bold text-slate-800 mb-2">Alasan Penolakan <span class="text-red-500">*</span></label><textarea v-model="rejectReason" rows="4" class="w-full p-4 bg-white border-2 border-slate-300 focus:border-red-500 rounded-lg outline-none" placeholder="Tuliskan alasan penolakan..."></textarea></div></div>
          
          <div class="flex gap-4 mt-8 pt-6 border-t border-slate-200"><button @click="closeRejectModal" class="flex-1 py-4 bg-slate-200 border border-slate-400 text-slate-800 rounded-lg font-bold hover:bg-slate-300 transition-colors">Batal</button><button @click="confirmReject" :disabled="!rejectReason.trim()" :class="['flex-1 py-4 text-white rounded-lg font-bold transition-colors', rejectReason.trim() ? 'bg-red-600 hover:bg-red-700' : 'bg-slate-400 cursor-not-allowed']">Konfirmasi Tolak</button></div>
        </div>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from "vue";
import { useRouter } from "vue-router";
import api from "../api/api";

const router = useRouter();
const currentPage = ref("dashboard");

// Loading states
const loadingKategori = ref(false);
const loadingAssign = ref(false);
const loadingUser = ref(false);
const loadingUsers = ref(false);
const kategoriError = ref("");

// Stats
const stats = ref({ total_mahasiswa: 0, total_pending: 0, total_valid: 0, total_tolak: 0 });

// Data lists
const recentLogs = ref([]);
const dpaList = ref([]);
const unassignedMhs = ref([]);
const listKategori = ref([]);
const listPlotting = ref([]);
const allUsers = ref([]);

// Form models
const newKategori = ref({ bidang: "", nama_kegiatan: "", partisipasi: "", level: "", sifat: "Pilihan", bobot_poin: 0 });
const assignment = ref({ mahasiswa_id: "", dpa_id: "" });

// Edit Kategori
const showEditKategoriModal = ref(false);
const selectedKategori = ref({});

// User Management
const userTab = ref("mahasiswa");
const showAddUserModal = ref(false);
const showEditUserModal = ref(false);
const searchUser = ref("");
const userForm = ref({ id: null, username: "", password: "", full_name: "", email: "", nim_nip: "", no_telp: "", role: "mahasiswa" });

// Pagination
const logsPage = ref(1);
const logsItemsPerPage = ref(10);
const kategoriPage = ref(1);
const kategoriItemsPerPage = ref(5);
const plottingPage = ref(1);
const plottingItemsPerPage = ref(10);
const searchPlotting = ref("");
const mahasiswaPage = ref(1);
const dosenPage = ref(1);
const akademikPage = ref(1);
const kemahasiswaanPage = ref(1);
const adminPage = ref(1);
const itemsPerPage = ref(10);

// Modal reject
const showRejectModal = ref(false);
const rejectReason = ref("");
const pendingRejectId = ref(null);

// Reset pagination
const resetPagination = () => {
  mahasiswaPage.value = 1;
  dosenPage.value = 1;
  akademikPage.value = 1;
  kemahasiswaanPage.value = 1;
  adminPage.value = 1;
};

// Helper function untuk mencocokkan role (FLEKSIBEL)
const matchRole = (userRole, targetRole) => {
  if (!userRole) return false;
  const role = userRole.toString().toLowerCase().trim();
  
  // Mapping role - SESUAIKAN DENGAN DATABASE ANDA
  const roleMappings = {
    mahasiswa: ['mahasiswa', 'mhs', 'student', 'siswa'],
    dosen: ['dosen', 'dpa', 'lecturer', 'pembimbing', 'dosen/dpa', 'dosen dpa'],
    akademik: ['akademik', 'academic', 'akd', 'baak'],
    kemahasiswaan: ['kemahasiswaan', 'studentaffairs', 'kemahasiswaan', 'ormawa', 'kemahasiswaan'],
    admin: ['admin', 'administrator', 'superadmin', 'super']
  };
  
  const targets = roleMappings[targetRole] || [targetRole];
  return targets.includes(role);
};

// Computed users
const allMahasiswa = computed(() => allUsers.value.filter(u => matchRole(u.role, 'mahasiswa')));
const allDosen = computed(() => allUsers.value.filter(u => matchRole(u.role, 'dosen')));
const allAkademik = computed(() => allUsers.value.filter(u => matchRole(u.role, 'akademik')));
const allKemahasiswaan = computed(() => allUsers.value.filter(u => matchRole(u.role, 'kemahasiswaan')));
const allAdmin = computed(() => allUsers.value.filter(u => matchRole(u.role, 'admin')));

// Filtered users
const filteredMahasiswa = computed(() => {
  let filtered = allMahasiswa.value;
  if (searchUser.value && searchUser.value.trim()) {
    const q = searchUser.value.toLowerCase().trim();
    filtered = filtered.filter(u => {
      const name = (u.full_name || u.username || "").toLowerCase();
      const nim = (u.nim_nip || "").toLowerCase();
      const email = (u.email || "").toLowerCase();
      return name.includes(q) || nim.includes(q) || email.includes(q);
    });
  }
  return filtered;
});

const filteredDosen = computed(() => {
  let filtered = allDosen.value;
  if (searchUser.value && searchUser.value.trim()) {
    const q = searchUser.value.toLowerCase().trim();
    filtered = filtered.filter(u => {
      const name = (u.full_name || u.username || "").toLowerCase();
      const nip = (u.nim_nip || "").toLowerCase();
      const email = (u.email || "").toLowerCase();
      return name.includes(q) || nip.includes(q) || email.includes(q);
    });
  }
  return filtered;
});

const filteredAkademik = computed(() => {
  let filtered = allAkademik.value;
  if (searchUser.value && searchUser.value.trim()) {
    const q = searchUser.value.toLowerCase().trim();
    filtered = filtered.filter(u => {
      const name = (u.full_name || u.username || "").toLowerCase();
      const email = (u.email || "").toLowerCase();
      return name.includes(q) || email.includes(q);
    });
  }
  return filtered;
});

const filteredKemahasiswaan = computed(() => {
  let filtered = allKemahasiswaan.value;
  if (searchUser.value && searchUser.value.trim()) {
    const q = searchUser.value.toLowerCase().trim();
    filtered = filtered.filter(u => {
      const name = (u.full_name || u.username || "").toLowerCase();
      const email = (u.email || "").toLowerCase();
      return name.includes(q) || email.includes(q);
    });
  }
  return filtered;
});

const filteredAdmin = computed(() => {
  let filtered = allAdmin.value;
  if (searchUser.value && searchUser.value.trim()) {
    const q = searchUser.value.toLowerCase().trim();
    filtered = filtered.filter(u => {
      const name = (u.full_name || u.username || "").toLowerCase();
      const email = (u.email || "").toLowerCase();
      return name.includes(q) || email.includes(q);
    });
  }
  return filtered;
});

// Total pages
const mahasiswaTotalPages = computed(() => Math.ceil(filteredMahasiswa.value.length / itemsPerPage.value) || 1);
const dosenTotalPages = computed(() => Math.ceil(filteredDosen.value.length / itemsPerPage.value) || 1);
const akademikTotalPages = computed(() => Math.ceil(filteredAkademik.value.length / itemsPerPage.value) || 1);
const kemahasiswaanTotalPages = computed(() => Math.ceil(filteredKemahasiswaan.value.length / itemsPerPage.value) || 1);
const adminTotalPages = computed(() => Math.ceil(filteredAdmin.value.length / itemsPerPage.value) || 1);

// Paginated users
const paginatedMahasiswa = computed(() => filteredMahasiswa.value.slice((mahasiswaPage.value - 1) * itemsPerPage.value, mahasiswaPage.value * itemsPerPage.value));
const paginatedDosen = computed(() => filteredDosen.value.slice((dosenPage.value - 1) * itemsPerPage.value, dosenPage.value * itemsPerPage.value));
const paginatedAkademik = computed(() => filteredAkademik.value.slice((akademikPage.value - 1) * itemsPerPage.value, akademikPage.value * itemsPerPage.value));
const paginatedKemahasiswaan = computed(() => filteredKemahasiswaan.value.slice((kemahasiswaanPage.value - 1) * itemsPerPage.value, kemahasiswaanPage.value * itemsPerPage.value));
const paginatedAdmin = computed(() => filteredAdmin.value.slice((adminPage.value - 1) * itemsPerPage.value, adminPage.value * itemsPerPage.value));

// Watch search
let searchTimeout;
watch(searchUser, () => {
  if (searchTimeout) clearTimeout(searchTimeout);
  searchTimeout = setTimeout(() => resetPagination(), 300);
});

// Check if kategori name exists
const isKategoriNameExists = (name, excludeId = null) => {
  return listKategori.value.some(kat => 
    kat.nama_kegiatan.toLowerCase() === name.toLowerCase() && kat.id !== excludeId
  );
};

// Filter logs
const filteredLogs = computed(() => {
  return recentLogs.value.filter(log => {
    const status = String(log.status || log.status_dpa || "").toLowerCase();
    return status === "pending" || status === "approved_dpa";
  });
});

const logsTotalPages = computed(() => Math.ceil(filteredLogs.value.length / logsItemsPerPage.value) || 1);
const paginatedLogs = computed(() => filteredLogs.value.slice((logsPage.value - 1) * logsItemsPerPage.value, logsPage.value * logsItemsPerPage.value));

// Pagination kategori
const kategoriTotalPages = computed(() => Math.ceil(listKategori.value.length / kategoriItemsPerPage.value) || 1);
const paginatedKategori = computed(() => listKategori.value.slice((kategoriPage.value - 1) * kategoriItemsPerPage.value, kategoriPage.value * kategoriItemsPerPage.value));

// Filter plotting
const filteredPlotting = computed(() => {
  let filtered = listPlotting.value;
  if (searchPlotting.value && searchPlotting.value.trim()) {
    const q = searchPlotting.value.toLowerCase().trim();
    filtered = filtered.filter(item => {
      const name = (item.full_name || item.username || "").toLowerCase();
      const nim = (item.nim_nip || "").toLowerCase();
      const dpa = (item.dpa_name || "").toLowerCase();
      return name.includes(q) || nim.includes(q) || dpa.includes(q);
    });
  }
  return filtered;
});

const plottingTotalPages = computed(() => Math.ceil(filteredPlotting.value.length / plottingItemsPerPage.value) || 1);
const paginatedPlotting = computed(() => filteredPlotting.value.slice((plottingPage.value - 1) * plottingItemsPerPage.value, plottingPage.value * plottingItemsPerPage.value));

// Pagination methods
const prevPage = () => { if (logsPage.value > 1) logsPage.value--; };
const nextPage = () => { if (logsPage.value < logsTotalPages.value) logsPage.value++; };
const goToPage = (page) => { logsPage.value = page; };

// Fetch all data
const fetchAllData = async () => {
  const token = localStorage.getItem("access_token");
  if (!token) {
    router.push("/login");
    return;
  }
  
  const config = { headers: { Authorization: `Bearer ${token}` } };
  
  try {
    const [dashRes, userRes, kategoriRes, plottingRes] = await Promise.all([
      api.get("api/superadmin-dashboard/", config),
      api.get("api/users-list-for-assigning/", config).catch(() => ({ data: { dpa_list: [], unassigned_mhs: [] } })),
      api.get("api/kategori/", config).catch(() => ({ data: [] })),
      api.get("api/plotting-list/", config).catch(() => ({ data: [] }))
    ]);
    
    stats.value = dashRes.data.stats || { total_mahasiswa: 0, total_pending: 0, total_valid: 0, total_tolak: 0 };
    recentLogs.value = dashRes.data.recent_logs || [];
    dpaList.value = userRes.data.dpa_list || [];
    unassignedMhs.value = userRes.data.unassigned_mhs || [];
    listKategori.value = kategoriRes.data || [];
    listPlotting.value = plottingRes.data || [];
    
    await fetchUsers();
    
  } catch (err) {
    console.error("Gagal memuat data:", err);
    if (err.response?.status === 401) {
      localStorage.clear();
      router.push("/login");
    }
  }
};

// Fetch users
const fetchUsers = async () => {
  loadingUsers.value = true;
  const token = localStorage.getItem("access_token");
  
  try {
    const response = await api.get("api/users/", {
      headers: { Authorization: `Bearer ${token}` }
    });
    
    let usersData = response.data || [];
    
    if (Array.isArray(usersData)) {
      allUsers.value = usersData;
    } else if (usersData.results && Array.isArray(usersData.results)) {
      allUsers.value = usersData.results;
    } else if (usersData.data && Array.isArray(usersData.data)) {
      allUsers.value = usersData.data;
    } else {
      allUsers.value = [];
    }
    
    console.log("=== USER DATA ===");
    console.log("Total users:", allUsers.value.length);
    console.log("Roles in DB:", [...new Set(allUsers.value.map(u => u.role))]);
    
  } catch (err) {
    console.error("Gagal memuat data user:", err);
    allUsers.value = [];
    if (err.response?.status === 401) {
      localStorage.clear();
      router.push("/login");
    }
  } finally {
    loadingUsers.value = false;
  }
};

// Submit kategori
const submitKategori = async () => {
  kategoriError.value = "";
  
  if (!newKategori.value.bidang || !newKategori.value.nama_kegiatan || !newKategori.value.level || !newKategori.value.bobot_poin) {
    alert("Harap lengkapi semua field yang wajib diisi!");
    return;
  }
  
  if (isKategoriNameExists(newKategori.value.nama_kegiatan)) {
    kategoriError.value = `Nama kegiatan "${newKategori.value.nama_kegiatan}" sudah ada!`;
    return;
  }
  
  loadingKategori.value = true;
  const token = localStorage.getItem("access_token");
  
  try {
    await api.post("api/kategori/", newKategori.value, { headers: { Authorization: `Bearer ${token}` } });
    newKategori.value = { bidang: "", nama_kegiatan: "", partisipasi: "", level: "", sifat: "Pilihan", bobot_poin: 0 };
    alert("Kategori berhasil ditambahkan!");
    fetchAllData();
  } catch (err) {
    console.error(err);
    alert("Gagal menyimpan kategori: " + (err.response?.data?.message || err.message));
  } finally {
    loadingKategori.value = false;
  }
};

// Edit kategori
const editKategori = (kat) => {
  selectedKategori.value = { ...kat };
  showEditKategoriModal.value = true;
};

const saveEditKategori = async () => {
  if (isKategoriNameExists(selectedKategori.value.nama_kegiatan, selectedKategori.value.id)) {
    alert(`Nama kegiatan "${selectedKategori.value.nama_kegiatan}" sudah ada!`);
    return;
  }
  
  const token = localStorage.getItem("access_token");
  try {
    await api.patch(`api/kategori/${selectedKategori.value.id}/`, selectedKategori.value, { headers: { Authorization: `Bearer ${token}` } });
    alert("Kategori berhasil diperbarui!");
    showEditKategoriModal.value = false;
    fetchAllData();
  } catch (err) {
    alert("Gagal memperbarui kategori: " + (err.response?.data?.message || err.message));
  }
};

// Hapus kategori
const hapusKategori = async (id) => {
  if (!confirm("Yakin ingin menghapus kategori ini?")) return;
  const token = localStorage.getItem("access_token");
  try {
    await api.delete(`api/kategori/${id}/`, { headers: { Authorization: `Bearer ${token}` } });
    alert("Kategori berhasil dihapus!");
    fetchAllData();
  } catch (err) {
    alert("Gagal menghapus kategori: " + (err.response?.data?.message || err.message));
  }
};

// Assign DPA
const assignDPA = async () => {
  if (!assignment.value.mahasiswa_id || !assignment.value.dpa_id) {
    alert("Harap pilih Mahasiswa dan DPA terlebih dahulu!");
    return;
  }
  
  loadingAssign.value = true;
  const token = localStorage.getItem("access_token");
  
  try {
    await api.post("api/assign-dpa/", assignment.value, { headers: { Authorization: `Bearer ${token}` } });
    assignment.value = { mahasiswa_id: "", dpa_id: "" };
    alert("Plotting DPA berhasil!");
    fetchAllData();
  } catch (err) {
    console.error(err);
    alert("Gagal menghubungkan DPA: " + (err.response?.data?.message || err.message));
  } finally {
    loadingAssign.value = false;
  }
};

// Hapus plotting
const hapusPlotting = async (mahasiswaId, namaMahasiswa) => {
  if (!confirm(`Yakin ingin menghapus plotting DPA untuk mahasiswa ${namaMahasiswa}?`)) return;
  
  const token = localStorage.getItem("access_token");
  try {
    await api.patch(`api/mahasiswa/${mahasiswaId}/`, { dpa_pembimbing: null }, { headers: { Authorization: `Bearer ${token}` } });
    alert("Plotting DPA berhasil dihapus!");
    fetchAllData();
  } catch (err) {
    alert("Gagal menghapus plotting: " + (err.response?.data?.message || err.message));
  }
};

// User Management Functions
const openAddUserModal = () => {
  userForm.value = { id: null, username: "", password: "", full_name: "", email: "", nim_nip: "", no_telp: "", role: "mahasiswa" };
  showAddUserModal.value = true;
  showEditUserModal.value = false;
};

const editUser = (user) => {
  userForm.value = { 
    id: user.id, 
    username: user.username || "", 
    password: "", 
    full_name: user.full_name || "", 
    email: user.email || "", 
    nim_nip: user.nim_nip || "", 
    no_telp: user.no_telp || "", 
    role: user.role || "mahasiswa" 
  };
  showEditUserModal.value = true;
  showAddUserModal.value = false;
};

const closeUserModal = () => {
  showAddUserModal.value = false;
  showEditUserModal.value = false;
  userForm.value = { id: null, username: "", password: "", full_name: "", email: "", nim_nip: "", no_telp: "", role: "mahasiswa" };
};

const createUser = async () => {
  if (!userForm.value.username || !userForm.value.password) {
    alert("Username dan password harus diisi!");
    return;
  }
  
  loadingUser.value = true;
  const token = localStorage.getItem("access_token");
  
  try {
    await api.post("api/users/", userForm.value, { headers: { Authorization: `Bearer ${token}` } });
    alert("User berhasil ditambahkan!");
    closeUserModal();
    await fetchUsers();
  } catch (err) {
    console.error(err);
    alert("Gagal menambahkan user: " + (err.response?.data?.message || err.message));
  } finally {
    loadingUser.value = false;
  }
};

const updateUser = async () => {
  loadingUser.value = true;
  const token = localStorage.getItem("access_token");
  
  try {
    const updateData = { 
      username: userForm.value.username, 
      full_name: userForm.value.full_name, 
      email: userForm.value.email, 
      nim_nip: userForm.value.nim_nip, 
      no_telp: userForm.value.no_telp, 
      role: userForm.value.role 
    };
    if (userForm.value.password && userForm.value.password.trim() !== "") {
      updateData.password = userForm.value.password;
    }
    await api.patch(`api/users/${userForm.value.id}/`, updateData, { headers: { Authorization: `Bearer ${token}` } });
    alert("User berhasil diperbarui!");
    closeUserModal();
    await fetchUsers();
  } catch (err) {
    console.error(err);
    alert("Gagal memperbarui user: " + (err.response?.data?.message || err.message));
  } finally {
    loadingUser.value = false;
  }
};

const hapusUser = async (id, nama) => {
  if (!confirm(`Yakin ingin menghapus user "${nama}"?`)) return;
  
  const token = localStorage.getItem("access_token");
  try {
    await api.delete(`api/users/${id}/`, { headers: { Authorization: `Bearer ${token}` } });
    alert("User berhasil dihapus!");
    await fetchUsers();
  } catch (err) {
    alert("Gagal menghapus user: " + (err.response?.data?.message || err.message));
  }
};

// Update status
const updateStatus = async (id, status) => {
  if (!confirm(`Apakah Anda yakin ingin ${status === 'approved_final' ? 'MENGESAHKAN' : 'MENOLAK'} pengajuan ini?`)) return;
  
  const token = localStorage.getItem("access_token");
  try {
    await api.patch(`api/kegiatan/${id}/`, { status: status }, { headers: { Authorization: `Bearer ${token}` } });
    alert(`Pengajuan berhasil ${status === 'approved_final' ? 'disahkan!' : 'ditolak!'}`);
    fetchAllData();
  } catch (err) {
    console.error(err);
    alert("Gagal mengupdate status: " + (err.response?.data?.message || err.message));
  }
};

// Reject modal functions
const openRejectModal = (id) => {
  pendingRejectId.value = id;
  rejectReason.value = "";
  showRejectModal.value = true;
};

const closeRejectModal = () => {
  showRejectModal.value = false;
  pendingRejectId.value = null;
  rejectReason.value = "";
};

const confirmReject = async () => {
  if (!rejectReason.value.trim()) {
    alert("Alasan penolakan harus diisi!");
    return;
  }
  
  const token = localStorage.getItem("access_token");
  try {
    await api.patch(`api/kegiatan/${pendingRejectId.value}/`, { status: "rejected", komentar_dpa: rejectReason.value }, { headers: { Authorization: `Bearer ${token}` } });
    alert("Pengajuan berhasil ditolak!");
    closeRejectModal();
    fetchAllData();
  } catch (err) {
    console.error(err);
    alert("Gagal menolak pengajuan: " + (err.response?.data?.message || err.message));
  }
};

// Helper functions
const getStatusBadgeClass = (status) => {
  const s = String(status).toLowerCase();
  if (s === "approved_final" || s === "valid") return "bg-green-100 text-green-700";
  if (s === "approved_dpa") return "bg-blue-100 text-blue-700";
  if (s === "rejected" || s === "tolak") return "bg-red-100 text-red-700";
  if (s === "pending") return "bg-amber-100 text-amber-700";
  return "bg-slate-100 text-slate-600";
};

const formatStatusLabel = (status) => {
  const s = String(status).toLowerCase();
  if (s === "approved_final" || s === "valid") return "✅ Disetujui";
  if (s === "approved_dpa") return "🔵 ACC DPA";
  if (s === "rejected" || s === "tolak") return "❌ Ditolak";
  if (s === "pending") return "🕒 Menunggu DPA";
  return status;
};

const formatDate = (date) => {
  if (!date) return "-";
  return new Date(date).toLocaleDateString("id-ID", { day: "numeric", month: "short", year: "numeric" });
};

const handleLogout = () => {
  if (confirm("Apakah Anda yakin ingin keluar?")) {
    localStorage.clear();
    router.push("/login");
  }
};

onMounted(() => {
  fetchAllData();
});
</script>

<style scoped>
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}
.modal-enter-from,
.modal-leave-to {
  opacity: 0;
  transform: scale(0.95);
}

.manage-users-container {
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>