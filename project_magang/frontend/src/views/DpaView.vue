<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-50 via-indigo-50/20 to-slate-50 flex font-sans selection:bg-indigo-100 selection:text-indigo-900">
    <!-- SIDEBAR -->
    <aside class="w-72 bg-gradient-to-b from-slate-800 to-slate-900 flex flex-col sticky top-0 h-screen z-40 text-white shadow-2xl">
      <div class="p-6 flex items-center gap-4 border-b border-white/10">
        <!-- Logo STIE SBI -->
       <div class="h-12 w-12 bg-white rounded-xl flex items-center justify-center shadow-lg overflow-hidden">
  <img 
    src="/stie-sbilogo.jpg" 
    alt="STIE SBI Logo" 
    class="h-full w-full object-cover"
    @error="(e) => e.target.src = ''"
  />
</div>
        <div class="flex flex-col">
          <span class="font-bold text-xl tracking-tight">SKPPM DPA</span>
          <span class="text-xs text-indigo-300">STIE SBI Yogyakarta</span>
        </div>
      </div>

      <nav class="flex-1 p-4 space-y-2 overflow-y-auto custom-scroll mt-4">
        <button @click="resetFilter" :class="['w-full flex items-center gap-4 px-5 py-3.5 rounded-xl transition-all duration-200', !selectedMhsNim && !isShowingAll ? 'bg-indigo-600 text-white shadow-lg shadow-indigo-600/30' : 'text-slate-400 hover:bg-slate-700/50 hover:text-white']">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2" /></svg>
          <span class="font-semibold text-sm">Perlu Validasi</span>
          <span v-if="totalBelumFinal > 0" class="ml-auto bg-rose-500 text-white text-xs font-black px-2.5 py-1 rounded-full shadow-sm">{{ totalBelumFinal }}</span>
        </button>

        <button @click="showMhsModal = true" :class="['w-full flex items-center gap-4 px-5 py-3.5 rounded-xl transition-all duration-200', selectedMhsNim ? 'bg-indigo-600 text-white shadow-lg shadow-indigo-600/30' : 'text-slate-400 hover:bg-slate-700/50 hover:text-white']">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" /></svg>
          <span class="font-semibold text-sm">Daftar Mahasiswa</span>
        </button>

        <button @click="showAllData" :class="['w-full flex items-center gap-4 px-5 py-3.5 rounded-xl transition-all duration-200', isShowingAll ? 'bg-indigo-600 text-white shadow-lg shadow-indigo-600/30' : 'text-slate-400 hover:bg-slate-700/50 hover:text-white']">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 7v10c0 2.21 3.582 4 8 4s8-1.79 8-4V7M4 7c0 2.21 3.582 4 8 4s8-1.79 8-4M4 7c0-2.21 3.582-4 8-4s8 1.79 8 4m0 5c0 2.21-3.582 4-8 4s-8-1.79-8-4" /></svg>
          <span class="font-semibold text-sm">Semua Riwayat</span>
        </button>
      </nav>

      <div class="p-5 border-t border-white/10 mt-auto">
        <button @click="handleLogout" class="w-full flex items-center gap-4 px-5 py-3.5 text-rose-400 hover:bg-rose-500/10 rounded-xl transition-all duration-200">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1" /></svg>
          <span class="font-semibold text-sm">Keluar Aplikasi</span>
        </button>
      </div>
    </aside>

    <!-- MAIN CONTENT -->
    <main class="flex-1 p-6 lg:p-10 overflow-y-auto">
      <!-- Header dengan Welcome Banner -->
      <div class="mb-8">
        <div class="bg-gradient-to-r from-indigo-600 via-indigo-700 to-indigo-800 rounded-3xl p-8 text-white shadow-2xl shadow-indigo-200/30 relative overflow-hidden">
          <div class="absolute top-0 right-0 w-64 h-64 bg-white/5 rounded-full -mr-32 -mt-32"></div>
          <div class="absolute bottom-0 left-0 w-48 h-48 bg-white/5 rounded-full -ml-24 -mb-24"></div>
          
          <div class="relative z-10 flex flex-col md:flex-row justify-between items-start md:items-center gap-6">
            <div>
              <div class="flex items-center gap-3 mb-2">
                <div class="h-12 w-12 bg-white/20 rounded-2xl flex items-center justify-center backdrop-blur-sm">
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
                  </svg>
                </div>
                <div>
                  <h1 class="text-2xl lg:text-3xl font-black tracking-tight">Selamat Datang, {{ dosenProfile?.full_name || dosenProfile?.nama || dosenProfile?.username || 'Dosen Pembimbing' }}!</h1>
                  <p class="text-indigo-200 text-sm mt-1">Sistem Kredit Poin Prestasai Mahasiswa - STIE SBI Yogyakarta</p>
                </div>
              </div>
            </div>
            <div class="flex items-center gap-4 bg-white/10 backdrop-blur-sm px-5 py-3 rounded-2xl">
              <div class="text-right">
                <p class="text-sm font-semibold">{{ dosenProfile?.full_name || dosenProfile?.nama || dosenProfile?.username }}</p>
                <p class="text-xs text-indigo-200">{{ dosenProfile?.nim_nip || dosenProfile?.nidn || '-' }}</p>
              </div>
              <div @click="showProfileModal = true" class="h-12 w-12 bg-white rounded-2xl flex items-center justify-center cursor-pointer hover:scale-105 transition-all overflow-hidden shadow-lg">
                <img v-if="dosenProfile?.avatar" :src="dosenProfile.avatar" class="h-full w-full object-cover" />
                <div v-else class="h-full w-full flex items-center justify-center bg-gradient-to-br from-indigo-500 to-indigo-600 text-white font-black text-xl">
                  {{ (dosenProfile?.full_name || dosenProfile?.nama || dosenProfile?.username || 'D').charAt(0).toUpperCase() }}
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Statistik Cards dengan animasi hover -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
        <div class="group bg-white p-6 rounded-2xl shadow-sm hover:shadow-xl transition-all duration-300 border border-slate-100 hover:border-indigo-200">
          <div class="h-14 w-14 bg-gradient-to-br from-blue-500 to-blue-600 rounded-2xl flex items-center justify-center mb-4 shadow-lg shadow-blue-200 group-hover:scale-110 transition-transform">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" /></svg>
          </div>
          <p class="text-slate-500 text-xs font-black uppercase tracking-wider mb-1">Total Mahasiswa</p>
          <h4 class="text-3xl font-black text-slate-800">{{ mhsBimbinganList.length }} <span class="text-base font-medium text-slate-400">Orang</span></h4>
          <div class="mt-3 h-1 w-full bg-slate-100 rounded-full overflow-hidden">
            <div class="h-full w-full bg-blue-500 rounded-full" style="width: 100%"></div>
          </div>
        </div>

        <div class="group bg-white p-6 rounded-2xl shadow-sm hover:shadow-xl transition-all duration-300 border border-slate-100 hover:border-amber-200">
          <div class="h-14 w-14 bg-gradient-to-br from-amber-500 to-amber-600 rounded-2xl flex items-center justify-center mb-4 shadow-lg shadow-amber-200 group-hover:scale-110 transition-transform">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>
          </div>
          <p class="text-slate-500 text-xs font-black uppercase tracking-wider mb-1">Menunggu Validasi</p>
          <h4 class="text-3xl font-black text-slate-800">{{ totalBelumFinal }} <span class="text-base font-medium text-slate-400">Berkas</span></h4>
          <div class="mt-3 h-1 w-full bg-slate-100 rounded-full overflow-hidden">
            <div class="h-full bg-amber-500 rounded-full" :style="{ width: totalBelumFinal > 0 ? '100%' : '0%' }"></div>
          </div>
        </div>

        <div class="group bg-white p-6 rounded-2xl shadow-sm hover:shadow-xl transition-all duration-300 border border-slate-100 hover:border-emerald-200">
          <div class="h-14 w-14 bg-gradient-to-br from-emerald-500 to-emerald-600 rounded-2xl flex items-center justify-center mb-4 shadow-lg shadow-emerald-200 group-hover:scale-110 transition-transform">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>
          </div>
          <p class="text-slate-500 text-xs font-black uppercase tracking-wider mb-1">Disetujui</p>
          <h4 class="text-3xl font-black text-slate-800">{{ pengajuanList.filter(p => p.status === 'approved_final').length }} <span class="text-base font-medium text-slate-400">Berkas</span></h4>
          <div class="mt-3 h-1 w-full bg-slate-100 rounded-full overflow-hidden">
            <div class="h-full bg-emerald-500 rounded-full" :style="{ width: pengajuanList.filter(p => p.status === 'approved_final').length > 0 ? '100%' : '0%' }"></div>
          </div>
        </div>

        <div class="group bg-white p-6 rounded-2xl shadow-sm hover:shadow-xl transition-all duration-300 border border-slate-100 hover:border-rose-200">
          <div class="h-14 w-14 bg-gradient-to-br from-rose-500 to-rose-600 rounded-2xl flex items-center justify-center mb-4 shadow-lg shadow-rose-200 group-hover:scale-110 transition-transform">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2m7-2a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>
          </div>
          <p class="text-slate-500 text-xs font-black uppercase tracking-wider mb-1">Ditolak / Revisi</p>
          <h4 class="text-3xl font-black text-slate-800">{{ pengajuanList.filter(p => p.status === 'rejected').length }} <span class="text-base font-medium text-slate-400">Berkas</span></h4>
          <div class="mt-3 h-1 w-full bg-slate-100 rounded-full overflow-hidden">
            <div class="h-full bg-rose-500 rounded-full" :style="{ width: pengajuanList.filter(p => p.status === 'rejected').length > 0 ? '100%' : '0%' }"></div>
          </div>
        </div>
      </div>

      <!-- Alert Info -->
      <div v-if="totalBelumFinal > 0" class="mb-8 p-5 bg-gradient-to-r from-amber-50 to-amber-100/50 rounded-2xl border-l-4 border-amber-500 flex items-center gap-4">
        <div class="h-10 w-10 bg-amber-500 rounded-xl flex items-center justify-center shadow-md">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9" />
          </svg>
        </div>
        <div>
          <p class="font-bold text-amber-800">Pemberitahuan Validasi</p>
          <p class="text-sm text-amber-700">Terdapat <b>{{ totalBelumFinal }}</b> pengajuan baru yang memerlukan validasi dari Anda. Silakan periksa dan berikan keputusan.</p>
        </div>
      </div>

      <!-- Tabel Data -->
      <div class="bg-white rounded-2xl shadow-lg border border-slate-200 overflow-hidden flex flex-col">
        <div class="p-6 border-b border-slate-200 flex flex-col lg:flex-row justify-between items-start lg:items-center gap-6 bg-gradient-to-r from-slate-50 to-white">
          <h2 class="text-lg lg:text-xl font-bold text-slate-800 flex items-center gap-3">
            <div class="h-2 w-2 bg-indigo-500 rounded-full animate-pulse"></div>
            {{ selectedMhsNim ? `📘 Data Mahasiswa: ${selectedMhsNim}` : (isShowingAll ? '📋 Riwayat Seluruh Pengajuan' : '📌 Daftar Antrean Validasi') }}
          </h2>

          <div class="flex flex-col sm:flex-row gap-3 w-full lg:w-auto">
            <select 
              v-if="isShowingAll"
              v-model="filterStatus"
              class="px-4 py-2.5 bg-white border-2 border-slate-200 rounded-xl text-sm font-semibold text-slate-700 focus:border-indigo-500 outline-none transition-all"
            >
              <option value="all">📋 Semua Status</option>
              <option value="pending">🟡 Menunggu Validasi</option>
              <option value="approved_final">🟢 Disetujui</option>
              <option value="rejected">🔴 Ditolak / Revisi</option>
            </select>

            <div class="relative w-full lg:w-80">
              <div class="absolute inset-y-0 left-4 flex items-center pointer-events-none">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-slate-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                </svg>
              </div>
              <input 
                v-model="searchRiwayat" 
                type="text" 
                placeholder="Cari kegiatan, nama, atau NIM..." 
                class="w-full pl-11 pr-4 py-2.5 bg-white border-2 border-slate-200 rounded-xl text-sm font-medium text-slate-700 focus:border-indigo-500 focus:ring-0 outline-none transition-all" 
              />
            </div>
          </div>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full">
            <thead class="bg-slate-100/80 border-b-2 border-slate-200">
              <tr>
                <th class="px-6 py-4 text-left text-xs font-bold text-slate-500 uppercase tracking-wider">No</th>
                <th class="px-6 py-4 text-left text-xs font-bold text-slate-500 uppercase tracking-wider">Data Mahasiswa</th>
                <th class="px-6 py-4 text-left text-xs font-bold text-slate-500 uppercase tracking-wider">Judul Kegiatan</th>
                <th class="px-6 py-4 text-left text-xs font-bold text-slate-500 uppercase tracking-wider">Status</th>
                <th class="px-6 py-4 text-center text-xs font-bold text-slate-500 uppercase tracking-wider">Aksi</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-100">
              <tr v-for="(item, index) in (isShowingAll ? paginatedFilteredList : paginatedList)" :key="item.id" class="hover:bg-indigo-50/40 transition-colors group">
                <td class="px-6 py-4 text-sm font-bold text-slate-500">{{ (currentPage - 1) * itemsPerPage + index + 1 }}</td>
                <td class="px-6 py-4">
                  <div class="flex items-center gap-3">
                    <div class="h-10 w-10 bg-gradient-to-br from-indigo-100 to-indigo-200 rounded-xl flex items-center justify-center font-bold text-indigo-600">
                      {{ item.mahasiswa_nama?.charAt(0).toUpperCase() }}
                    </div>
                    <div>
                      <p class="font-bold text-slate-800 group-hover:text-indigo-600 transition-colors">{{ item.mahasiswa_nama }}</p>
                      <p class="text-xs font-mono text-slate-500">{{ item.nim || item.mahasiswa_nim }}</p>
                    </div>
                  </div>
                </td>
                <td class="px-6 py-4">
                  <p class="text-sm font-semibold text-slate-700 max-w-xs truncate">{{ item.judul_kegiatan }}</p>
                  <span v-if="item.is_edited_by_dpa" class="inline-flex items-center gap-1 text-xs font-bold text-amber-600 mt-1">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-3 w-3" viewBox="0 0 20 20" fill="currentColor">
                      <path d="M13.586 3.586a2 2 0 112.828 2.828l-.793.793-2.828-2.828.793-.793zM11.379 5.793L3 14.172V17h2.828l8.38-8.379-2.83-2.828z" />
                    </svg>
                    Telah Dikoreksi
                  </span>
                </td>
                <td class="px-6 py-4">
                  <span :class="['px-3 py-1.5 rounded-full text-xs font-bold border shadow-sm inline-flex items-center gap-1', statusClass(item.status)]">
                    <span v-if="item.status === 'pending'" class="w-1.5 h-1.5 bg-amber-500 rounded-full"></span>
                    <span v-else-if="item.status === 'approved_final'" class="w-1.5 h-1.5 bg-emerald-500 rounded-full"></span>
                    <span v-else-if="item.status === 'rejected'" class="w-1.5 h-1.5 bg-rose-500 rounded-full"></span>
                    {{ formatStatusLabel(item.status) }}
                  </span>
                </td>
                <td class="px-6 py-4">
                  <div class="flex gap-2 justify-center">
                    <button @click="openDetail(item)" class="px-3 py-1.5 bg-white border border-slate-200 rounded-lg text-slate-600 font-semibold text-xs hover:bg-indigo-600 hover:text-white hover:border-indigo-600 transition-all shadow-sm">
                      🔍 Periksa
                    </button>
                    <button @click="openEditExisting(item)" class="px-3 py-1.5 bg-amber-50 border border-amber-200 rounded-lg text-amber-600 font-semibold text-xs hover:bg-amber-500 hover:text-white hover:border-amber-500 transition-all shadow-sm">
                      ✏️ Edit
                    </button>
                  </div>
                </td>
              </tr>
              <tr v-if="(isShowingAll ? paginatedFilteredList : paginatedList).length === 0">
                <td colspan="5" class="px-6 py-16 text-center">
                  <div class="text-6xl mb-4 opacity-40">📭</div>
                  <p class="text-slate-500 font-semibold text-base">{{ searchRiwayat ? 'Data yang dicari tidak ditemukan.' : 'Saat ini tidak ada antrean data untuk ditampilkan.' }}</p>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-if="(isShowingAll ? filteredByStatusList : displayList).length > 0" class="p-5 border-t border-slate-200 flex flex-col sm:flex-row justify-between items-center gap-4 bg-slate-50/80">
          <span class="text-sm text-slate-500">
            Menampilkan <strong class="text-slate-700">{{ (currentPage - 1) * itemsPerPage + 1 }}</strong> - 
            <strong class="text-slate-700">{{ Math.min(currentPage * itemsPerPage, (isShowingAll ? filteredByStatusList : displayList).length) }}</strong> 
            dari <strong class="text-slate-700">{{ (isShowingAll ? filteredByStatusList : displayList).length }}</strong> data
          </span>
          <div class="flex gap-2">
            <button @click="currentPage > 1 ? currentPage-- : null" :disabled="currentPage === 1" class="px-5 py-2 bg-white border border-slate-200 rounded-lg text-sm font-semibold text-slate-600 hover:bg-indigo-50 hover:text-indigo-600 hover:border-indigo-200 disabled:opacity-50 disabled:cursor-not-allowed transition-all">
              ← Sebelumnya
            </button>
            <div class="flex gap-1">
              <button 
                v-for="page in Math.min(5, totalPages)" 
                :key="page"
                @click="currentPage = page"
                :class="[
                  'w-9 h-9 rounded-lg text-sm font-semibold transition-all',
                  currentPage === page 
                    ? 'bg-indigo-600 text-white shadow-md' 
                    : 'bg-white border border-slate-200 text-slate-600 hover:bg-indigo-50'
                ]"
              >
                {{ page }}
              </button>
              <span v-if="totalPages > 5" class="px-2 text-slate-400">...</span>
            </div>
            <button @click="currentPage < totalPages ? currentPage++ : null" :disabled="currentPage === totalPages" class="px-5 py-2 bg-white border border-slate-200 rounded-lg text-sm font-semibold text-slate-600 hover:bg-indigo-50 hover:text-indigo-600 hover:border-indigo-200 disabled:opacity-50 disabled:cursor-not-allowed transition-all">
              Selanjutnya →
            </button>
          </div>
        </div>
      </div>
    </main>

    <!-- Modal Detail Pemeriksaan Berkas -->
<transition name="fade">
  <div v-if="showDetailModal" class="fixed inset-0 z-[60] flex items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">
    <div class="bg-white rounded-[3rem] shadow-2xl w-full max-w-6xl max-h-[95vh] overflow-hidden flex flex-col">
      <!-- Header Modal -->
      <div class="p-8 border-b border-slate-100 flex justify-between items-center bg-gradient-to-r from-indigo-600 to-indigo-700">
        <div class="flex items-center gap-5">
          <div class="h-14 w-14 bg-white/20 rounded-2xl flex items-center justify-center text-white backdrop-blur-sm">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
            </svg>
          </div>
          <div>
            <h3 class="text-3xl font-black text-white uppercase tracking-tight">
              PEMERIKSAAN BERKAS
            </h3>
            <p class="text-sm font-bold text-indigo-200 mt-1 uppercase tracking-widest">VERIFIKASI POIN KEGIATAN MAHASISWA</p>
          </div>
        </div>
        <button @click="closeDetail" class="text-white/70 hover:text-white hover:bg-white/20 h-12 w-12 flex items-center justify-center rounded-2xl transition-all">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Body Modal dengan Scroll -->
      <div class="flex-1 overflow-y-auto p-8 bg-gradient-to-br from-slate-50 to-white custom-scroll">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
          
          <!-- KOLOM KIRI: Informasi Mahasiswa & Kegiatan -->
          <div class="space-y-6">
            <!-- Card Profil Mahasiswa -->
            <div class="bg-gradient-to-r from-indigo-50 via-white to-indigo-50 p-6 rounded-2xl border border-indigo-100 shadow-sm">
              <div class="flex items-center gap-5">
                <div class="h-20 w-20 bg-gradient-to-br from-indigo-500 to-indigo-600 rounded-2xl flex items-center justify-center text-white shadow-lg">
                  <span class="font-black text-3xl">{{ selectedItem.mahasiswa_nama?.charAt(0).toUpperCase() }}</span>
                </div>
                <div class="flex-1">
                  <p class="text-xs text-indigo-500 font-black uppercase tracking-wider mb-1">Nama Mahasiswa</p>
                  <p class="text-2xl font-black text-slate-800">{{ selectedItem.mahasiswa_nama }}</p>
                  <div class="flex items-center gap-2 mt-1">
                    <span class="px-3 py-1 bg-indigo-100 text-indigo-700 rounded-lg text-sm font-bold font-mono">{{ selectedItem.nim || selectedItem.mahasiswa_nim }}</span>
                    <span v-if="selectedItem.status === 'pending'" class="px-3 py-1 bg-amber-100 text-amber-700 rounded-lg text-xs font-bold uppercase">Menunggu Validasi</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Informasi Kegiatan -->
            <div class="bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">
              <div class="px-6 py-4 bg-slate-50 border-b border-slate-200">
                <h4 class="text-sm font-black text-slate-500 uppercase tracking-wider flex items-center gap-2">
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-indigo-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
                  </svg>
                  INFORMASI KEGIATAN YANG DIAJUKAN
                </h4>
              </div>
              <div class="p-6 space-y-5">
                <!-- Judul Kegiatan -->
                <div>
                  <label class="text-xs font-black text-slate-400 uppercase tracking-wider mb-2 block">JUDUL KEGIATAN BERDASARKAN SERTIFIKAT</label>
                  <div class="bg-slate-50 rounded-xl p-4 border border-slate-200">
                    <p class="text-base font-bold text-slate-800">{{ selectedItem.judul_kegiatan }}</p>
                  </div>
                </div>

                <!-- Kategori & Poin -->
                <div>
                  <label class="text-xs font-black text-slate-400 uppercase tracking-wider mb-2 block">KOMPONEN PENILAIAN (KATEGORI)</label>
                  <div class="bg-gradient-to-r from-indigo-50 to-indigo-100/30 rounded-xl p-4 border border-indigo-200 flex items-center justify-between">
                    <p class="text-base font-bold text-indigo-800">{{ getNamaKegiatanFromKategori(selectedItem) }}</p>
                    <span class="bg-indigo-600 text-white text-xs font-black uppercase px-4 py-2 rounded-full shadow-md">{{ selectedItem.bobot_poin_kategori || 0 }} POIN</span>
                  </div>
                </div>

                <!-- Tanggal & Durasi -->
                <div class="grid grid-cols-2 gap-4">
                  <div>
                    <label class="text-xs font-black text-slate-400 uppercase tracking-wider mb-2 block">TANGGAL PELAKSANAAN</label>
                    <div class="bg-slate-50 rounded-xl p-3 border border-slate-200">
                      <p class="text-sm font-bold text-slate-700">{{ selectedItem.tanggal_kegiatan || '-' }}</p>
                    </div>
                  </div>
                  <div>
                    <label class="text-xs font-black text-slate-400 uppercase tracking-wider mb-2 block">DURASI KEGIATAN</label>
                    <div class="bg-slate-50 rounded-xl p-3 border border-slate-200">
                      <p class="text-sm font-bold text-slate-700">{{ selectedItem.durasi_kegiatan || hitungDurasiOtomatis(selectedItem) }}</p>
                    </div>
                  </div>
                </div>

                <!-- Link Informasi -->
                <div v-if="selectedItem.informasi_kegiatan && selectedItem.informasi_kegiatan.trim() !== ''">
                  <label class="text-xs font-black text-slate-400 uppercase tracking-wider mb-2 block">LINK INFORMASI KEGIATAN</label>
                  <div class="bg-slate-50 rounded-xl p-4 border border-slate-200">
                    <a :href="selectedItem.informasi_kegiatan" target="_blank" class="text-indigo-600 font-bold text-sm hover:underline break-all flex items-center gap-2">
                      <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13.828 10.172a4 4 0 00-5.656 0l-4 4a4 4 0 105.656 5.656l1.102-1.102m1.858-4.899a4 4 0 005.656 0l4-4a4 4 0 00-5.656-5.656l-1.1 1.1" />
                      </svg>
                      {{ selectedItem.informasi_kegiatan }}
                    </a>
                  </div>
                </div>

                <!-- Catatan Mahasiswa -->
                <div v-if="selectedItem.catatan && selectedItem.catatan.trim() !== ''">
                  <label class="text-xs font-black text-slate-400 uppercase tracking-wider mb-2 block">📝 CATATAN MAHASISWA</label>
                  <div class="bg-amber-50 rounded-xl p-4 border border-amber-200">
                    <p class="text-sm italic text-amber-800">"{{ selectedItem.catatan }}"</p>
                  </div>
                </div>

                <!-- Catatan Revisi DPA (tampil jika status rejected) -->
                <div v-if="selectedItem.status === 'rejected' && selectedItem.komentar_dpa">
                  <label class="text-xs font-black text-rose-500 uppercase tracking-wider mb-2 block">⚠️ CATATAN REVISI DARI DPA</label>
                  <div class="bg-rose-50 rounded-xl p-4 border border-rose-200">
                    <p class="text-sm text-rose-700">{{ selectedItem.komentar_dpa }}</p>
                  </div>
                </div>

                <!-- Input Revisi (untuk DPA) -->
                <div v-if="!isEditMode && selectedItem.status === 'pending'" class="pt-4 border-t border-slate-200">
                  <label class="text-xs font-black text-slate-400 uppercase tracking-wider mb-2 block">
                    CATATAN UNTUK MAHASISWA (jika Ditolak/Revisi)
                    <span class="text-rose-500 ml-1">*Wajib diisi jika menolak</span>
                  </label>
                  <textarea v-model="komentarRevisi" rows="3" placeholder="Tuliskan alasan penolakan atau permintaan revisi di sini..." class="w-full bg-slate-50 border-2 border-slate-200 rounded-xl p-4 text-sm font-medium focus:border-indigo-400 focus:ring-4 focus:ring-indigo-100 outline-none transition-all"></textarea>
                </div>
              </div>
            </div>
          </div>

          <!-- KOLOM KANAN: Pratinjau Sertifikat -->
          <div class="space-y-6">
            <div class="bg-gradient-to-br from-slate-50 to-slate-100 rounded-2xl border-2 border-dashed border-indigo-200 overflow-hidden shadow-sm sticky top-0">
              <div class="px-6 py-4 bg-indigo-50 border-b border-indigo-200">
                <div class="flex justify-between items-center flex-wrap gap-3">
                  <h4 class="text-sm font-black text-indigo-700 uppercase tracking-wider flex items-center gap-2">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
                    </svg>
                    PRATINJAU DOKUMEN SERTIFIKAT
                  </h4>
                  <div class="flex gap-2">
                    <a v-if="selectedItem.bukti_sertifikat" :href="selectedItem.bukti_sertifikat" target="_blank" class="px-4 py-2 bg-white border border-indigo-300 text-indigo-600 text-xs font-black rounded-xl hover:bg-indigo-600 hover:text-white transition-all">
                      🔗 Buka di Tab Baru
                    </a>
                    <button 
                      v-if="selectedItem.bukti_sertifikat"
                      @click="downloadFile(selectedItem.bukti_sertifikat, 'sertifikat')"
                      class="px-4 py-2 bg-indigo-600 text-white text-xs font-black rounded-xl hover:bg-indigo-700 transition-all flex items-center gap-2"
                    >
                      <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
                      </svg>
                      Download Sertifikat
                    </button>
                  </div>
                </div>
              </div>
              
              <!-- Area Preview Dokumen -->
              <div class="p-6 bg-white/50 min-h-[450px] flex items-center justify-center">
                <div v-if="selectedItem.bukti_sertifikat" class="w-full">
                  <img v-if="isImage(selectedItem.bukti_sertifikat)" :src="selectedItem.bukti_sertifikat" class="w-full max-h-[500px] object-contain rounded-xl shadow-lg" />
                  <embed v-else-if="isPdf(selectedItem.bukti_sertifikat)" :src="selectedItem.bukti_sertifikat" type="application/pdf" class="w-full h-[500px] rounded-xl shadow-lg" />
                  <div v-else class="text-center p-12 bg-slate-100 rounded-xl">
                    <div class="text-6xl mb-4">📄</div>
                    <p class="text-slate-500 font-bold text-lg mb-4">File tidak dapat dipratinjau</p>
                    <button 
                      @click="downloadFile(selectedItem.bukti_sertifikat, 'sertifikat')"
                      class="px-6 py-3 bg-indigo-600 text-white rounded-xl text-sm font-bold hover:bg-indigo-700 transition-all"
                    >
                      📥 Download File
                    </button>
                  </div>
                </div>
                <div v-else class="text-center p-12">
                  <div class="text-6xl mb-4 opacity-50">📭</div>
                  <p class="text-slate-400 font-bold text-lg italic">Mahasiswa tidak menyertakan dokumen bukti.</p>
                </div>
              </div>
            </div>

            <!-- Informasi Tambahan Status -->
            <div class="bg-gradient-to-r from-slate-50 to-slate-100 rounded-2xl p-4 border border-slate-200">
              <div class="flex items-center justify-between">
                <div>
                  <p class="text-xs text-slate-400 font-black uppercase">Status Pengajuan</p>
                  <span :class="['mt-1 inline-flex px-4 py-2 rounded-xl text-sm font-bold', statusClass(selectedItem.status)]">
                    {{ formatStatusLabel(selectedItem.status) }}
                  </span>
                </div>
                <div v-if="selectedItem.is_edited_by_dpa" class="flex items-center gap-2 text-amber-600">
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 20 20" fill="currentColor">
                    <path d="M13.586 3.586a2 2 0 112.828 2.828l-.793.793-2.828-2.828.793-.793zM11.379 5.793L3 14.172V17h2.828l8.38-8.379-2.83-2.828z" />
                  </svg>
                  <span class="text-xs font-bold">Telah Dikoreksi DPA</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Footer Modal dengan Tombol Aksi -->
      <div class="p-6 bg-white border-t border-slate-200 flex flex-col sm:flex-row justify-end gap-4 shrink-0">
        <template v-if="selectedItem.status === 'pending' && !isEditMode">
          <button @click="submitTolakRevisi" class="px-8 py-3.5 bg-white border-2 border-rose-300 text-rose-600 font-black rounded-xl hover:bg-rose-50 hover:border-rose-500 transition-all shadow-sm text-sm uppercase tracking-wider flex items-center gap-2">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2m7-2a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
            TOLAK / REVISI
          </button>
          <button @click="updateStatus(selectedItem.id, 'approved_final')" class="px-8 py-3.5 bg-gradient-to-r from-indigo-600 to-indigo-700 text-white font-black rounded-xl hover:from-indigo-700 hover:to-indigo-800 transition-all shadow-lg shadow-indigo-200 text-sm uppercase tracking-wider flex items-center gap-2">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
            </svg>
            ✓ SETUJUI
          </button>
        </template>
        <template v-else>
          <button @click="closeDetail" class="px-8 py-3.5 bg-slate-600 text-white font-black rounded-xl hover:bg-slate-700 transition-all shadow-md text-sm uppercase tracking-wider">
            TUTUP
          </button>
        </template>
      </div>
    </div>
  </div>
</transition>

    <!-- Modal Edit Existing (Edit Riwayat) -->
<transition name="fade">
  <div v-if="showEditExistingModal" class="fixed inset-0 z-[70] flex items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">
    <div class="bg-white rounded-[3rem] shadow-2xl w-full max-w-5xl max-h-[90vh] overflow-hidden flex flex-col">
      <!-- Header Modal dengan Gradient Premium -->
      <div class="p-8 border-b border-slate-100 flex justify-between items-center bg-gradient-to-r from-amber-500 to-orange-600">
        <div class="flex items-center gap-5">
          <div class="h-14 w-14 bg-white/20 rounded-2xl flex items-center justify-center text-white backdrop-blur-sm">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />
            </svg>
          </div>
          <div>
            <h3 class="text-3xl font-black text-white uppercase tracking-tight">EDIT & UBAH STATUS</h3>
            <p class="text-sm font-bold text-amber-100 mt-1 uppercase tracking-widest">Untuk Data yang Sudah Tervalidasi</p>
          </div>
        </div>
        <button @click="closeEditExistingModal" class="text-white/70 hover:text-white hover:bg-white/20 h-12 w-12 flex items-center justify-center rounded-2xl transition-all">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Body Modal dengan Scroll -->
      <div class="flex-1 overflow-y-auto p-8 bg-gradient-to-br from-slate-50 to-white custom-scroll">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
          
          <!-- KOLOM KIRI: Form Edit Data -->
          <div class="space-y-6">
            <!-- Card Profil Mahasiswa -->
            <div class="bg-gradient-to-r from-amber-50 via-white to-amber-50 p-6 rounded-2xl border border-amber-100 shadow-sm">
              <div class="flex items-center gap-5">
                <div class="h-20 w-20 bg-gradient-to-br from-amber-500 to-orange-600 rounded-2xl flex items-center justify-center text-white shadow-lg">
                  <span class="font-black text-3xl">{{ selectedEditItem.mahasiswa_nama?.charAt(0).toUpperCase() }}</span>
                </div>
                <div class="flex-1">
                  <p class="text-xs text-amber-600 font-black uppercase tracking-wider mb-1">Data Mahasiswa</p>
                  <p class="text-2xl font-black text-slate-800">{{ selectedEditItem.mahasiswa_nama }}</p>
                  <div class="flex items-center gap-2 mt-1">
                    <span class="px-3 py-1 bg-amber-100 text-amber-700 rounded-lg text-sm font-bold font-mono">{{ selectedEditItem.nim || selectedEditItem.mahasiswa_nim }}</span>
                    <span :class="['px-3 py-1 rounded-lg text-xs font-bold uppercase', statusClass(selectedEditItem.status)]">
                      {{ formatStatusLabel(selectedEditItem.status) }}
                    </span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form Edit -->
            <div class="bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">
              <div class="px-6 py-4 bg-slate-50 border-b border-slate-200">
                <h4 class="text-sm font-black text-slate-500 uppercase tracking-wider flex items-center gap-2">
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-amber-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />
                  </svg>
                  EDIT INFORMASI KEGIATAN
                </h4>
              </div>
              <div class="p-6 space-y-5">
                <!-- Judul Kegiatan -->
                <div>
                <label class="text-xs font-black text-slate-500 uppercase tracking-wider mb-2 block">
                  JUDUL KEGIATAN <span class="text-rose-500 text-[10px] ml-1 lowercase font-semibold italic">(hanya mahasiswa yang dapat mengubah)</span>
                </label>
                <div class="relative">
                  <input v-model="editExistingForm.judul_kegiatan" type="text" disabled readonly class="w-full bg-slate-100 border-2 border-slate-200 rounded-xl px-5 py-4 text-base font-bold text-slate-500 cursor-not-allowed outline-none transition-all opacity-80" />
                  <div class="absolute right-4 top-1/2 -translate-y-1/2 text-slate-400">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                    </svg>
                  </div>
                </div>
              </div>

                <!-- Kategori Kegiatan dengan Grouping Baru -->
                <div>
                  <label class="text-xs font-black text-slate-500 uppercase tracking-wider mb-2 block">
                    KATEGORI KEGIATAN
                  </label>
                  <button 
                    @click="showKategoriModal = true; tempEditMode = true" 
                    type="button" 
                    class="w-full bg-slate-50 border-2 border-slate-200 rounded-xl px-5 py-4 text-left text-sm font-bold hover:border-amber-400 hover:bg-amber-50 transition-all flex justify-between items-center group"
                  >
                    <div class="flex items-center gap-3">
                      <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-slate-400 group-hover:text-amber-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 7h.01M7 3h5c.512 0 1.024.195 1.414.586l5 5a2 2 0 01.586 1.414V19a2 2 0 01-2 2H7a2 2 0 01-2-2V5a2 2 0 012-2z" />
                      </svg>
                      <span :class="editExistingForm.kategori_id ? 'text-slate-800' : 'text-slate-400'">
                        {{ editExistingForm.kategori_name || 'Klik untuk memilih kategori...' }}
                      </span>
                    </div>
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-slate-400 group-hover:text-amber-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
                    </svg>
                  </button>
                </div>

                <!-- Tanggal & Durasi -->
           <div class="grid grid-cols-2 gap-4">
                <div>
                  <label class="text-xs font-black text-slate-500 uppercase tracking-wider mb-2 block">
                    TANGGAL PELAKSANAAN <span class="text-rose-500 text-[10px] ml-1 lowercase font-semibold italic">(tidak dapat diubah)</span>
                  </label>
                  <div class="relative">
                    <input v-model="editExistingForm.tanggal_kegiatan" type="date" disabled readonly class="w-full bg-slate-100 border-2 border-slate-200 rounded-xl px-5 py-4 text-base font-bold text-slate-500 cursor-not-allowed outline-none transition-all opacity-80" />
                    <div class="absolute right-4 top-1/2 -translate-y-1/2 text-slate-400 pointer-events-none">
                      <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
                      </svg>
                    </div>
                  </div>
                </div>
                <div>
                  <label class="text-xs font-black text-slate-500 uppercase tracking-wider mb-2 block">
                    DURASI KEGIATAN <span class="text-rose-500 text-[10px] ml-1 lowercase font-semibold italic">(tidak dapat diubah)</span>
                  </label>
                  <div class="relative">
                    <input v-model="editExistingForm.durasi_kegiatan" type="text" placeholder="Contoh: 2 Hari / 3 Jam" disabled readonly class="w-full bg-slate-100 border-2 border-slate-200 rounded-xl px-5 py-4 text-base font-bold text-slate-500 cursor-not-allowed outline-none transition-all opacity-80" />
                    <div class="absolute right-4 top-1/2 -translate-y-1/2 text-slate-400">
                      <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                      </svg>
                    </div>
                  </div>
                </div>
              </div>

                <!-- Ubah Status Validasi -->
                <div>
                  <label class="text-xs font-black text-slate-500 uppercase tracking-wider mb-2 block">
                    UBAH STATUS VALIDASI
                  </label>
                  <div class="relative">
                    <select 
                      v-model="editExistingForm.status" 
                      class="w-full bg-slate-50 border-2 border-slate-200 rounded-xl px-5 py-4 text-base font-bold focus:border-amber-400 focus:ring-4 focus:ring-amber-100 outline-none transition-all appearance-none cursor-pointer"
                    >
                      <option v-for="status in availableStatuses" :key="status.value" :value="status.value" :class="{
                        'text-amber-600': status.value === 'pending',
                        'text-emerald-600': status.value === 'approved_final',
                        'text-rose-600': status.value === 'rejected'
                      }">
                        {{ status.label }}
                      </option>
                    </select>
                    <div class="absolute right-4 top-1/2 -translate-y-1/2 pointer-events-none">
                      <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-slate-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
                      </svg>
                    </div>
                  </div>
                  <div class="mt-2 flex items-center gap-2">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-amber-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
                    </svg>
                    <p class="text-xs text-slate-500 font-medium">
                      ⚠️ Perubahan status akan langsung mempengaruhi total poin mahasiswa
                    </p>
                  </div>
                </div>

                <!-- Catatan / Komentar -->
                <div class="pt-2">
                  <label class="text-xs font-black text-slate-500 uppercase tracking-wider mb-2 block flex items-center gap-2">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z" />
                    </svg>
                    CATATAN / KOMENTAR UNTUK MAHASISWA
                    <span v-if="editExistingForm.status === 'rejected'" class="text-rose-500 text-xs bg-rose-50 px-2 py-0.5 rounded-full">WAJIB DIISI</span>
                  </label>
                  <textarea 
                    v-model="komentarEditExisting" 
                    rows="4" 
                    placeholder="Tuliskan catatan atau alasan perubahan status di sini (akan terlihat oleh mahasiswa)..."
                    :class="[
                      'w-full border-2 rounded-xl p-4 text-base font-medium focus:ring-4 outline-none transition-all resize-none',
                      editExistingForm.status === 'rejected' && !komentarEditExisting 
                        ? 'bg-rose-50 border-rose-300 focus:ring-rose-100 focus:border-rose-500 placeholder:text-rose-300' 
                        : 'bg-slate-50 border-slate-200 focus:ring-amber-100 focus:border-amber-400'
                    ]"
                  ></textarea>
                  <div v-if="editExistingForm.status === 'rejected'" class="mt-2 flex items-start gap-2 text-rose-500">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 mt-0.5 flex-shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
                    </svg>
                    <p class="text-xs font-bold">Komentar WAJIB diisi karena Anda mengubah status menjadi Ditolak/Revisi</p>
                  </div>
                  <p v-else class="text-xs text-slate-400 mt-2 italic flex items-center gap-1">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-3 w-3" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                    </svg>
                    Komentar akan terlihat oleh mahasiswa sebagai catatan dari DPA
                  </p>
                </div>
              </div>
            </div>
          </div>

          <!-- KOLOM KANAN: Preview Dokumen Sertifikat -->
          <div class="space-y-6">
            <div class="bg-gradient-to-br from-slate-50 to-slate-100 rounded-2xl border-2 border-dashed border-amber-200 overflow-hidden shadow-sm sticky top-0">
              <div class="px-6 py-4 bg-amber-50 border-b border-amber-200">
                <div class="flex justify-between items-center flex-wrap gap-3">
                  <h4 class="text-sm font-black text-amber-700 uppercase tracking-wider flex items-center gap-2">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
                    </svg>
                    DOKUMEN SERTIFIKAT
                  </h4>
                  <div class="flex gap-2">
                    <a 
                      v-if="selectedEditItem.bukti_sertifikat" 
                      :href="selectedEditItem.bukti_sertifikat" 
                      target="_blank" 
                      class="px-4 py-2 bg-white border border-amber-300 text-amber-600 text-xs font-black rounded-xl hover:bg-amber-600 hover:text-white transition-all flex items-center gap-2"
                    >
                      <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
                      </svg>
                      Buka Tab Baru
                    </a>
                    <button 
                      v-if="selectedEditItem.bukti_sertifikat"
                      @click="downloadFile(selectedEditItem.bukti_sertifikat, 'sertifikat')"
                      class="px-4 py-2 bg-amber-600 text-white text-xs font-black rounded-xl hover:bg-amber-700 transition-all flex items-center gap-2"
                    >
                      <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
                      </svg>
                      Download
                    </button>
                  </div>
                </div>
              </div>
              
              <!-- Area Preview Dokumen -->
              <div class="p-6 bg-white/50 min-h-[450px] flex items-center justify-center">
                <div v-if="selectedEditItem.bukti_sertifikat" class="w-full">
                  <img 
                    v-if="isImage(selectedEditItem.bukti_sertifikat)" 
                    :src="selectedEditItem.bukti_sertifikat" 
                    class="w-full max-h-[500px] object-contain rounded-xl shadow-lg" 
                  />
                  <embed 
                    v-else-if="isPdf(selectedEditItem.bukti_sertifikat)" 
                    :src="selectedEditItem.bukti_sertifikat" 
                    type="application/pdf" 
                    class="w-full h-[500px] rounded-xl shadow-lg" 
                  />
                  <div v-else class="text-center p-12 bg-slate-100 rounded-xl">
                    <div class="text-6xl mb-4">📄</div>
                    <p class="text-slate-500 font-bold text-lg mb-4">File tidak dapat dipratinjau</p>
                    <button 
                      @click="downloadFile(selectedEditItem.bukti_sertifikat, 'sertifikat')"
                      class="px-6 py-3 bg-amber-600 text-white rounded-xl text-sm font-bold hover:bg-amber-700 transition-all"
                    >
                      📥 Download File
                    </button>
                  </div>
                </div>
                <div v-else class="text-center p-12">
                  <div class="text-6xl mb-4 opacity-50">📭</div>
                  <p class="text-slate-400 font-bold text-lg italic">Tidak ada dokumen bukti yang dilampirkan</p>
                </div>
              </div>
            </div>

            <!-- Informasi Catatan Revisi Sebelumnya -->
            <div v-if="selectedEditItem.komentar_dpa && selectedEditItem.status === 'rejected'" class="bg-rose-50 rounded-2xl p-5 border border-rose-200">
              <div class="flex items-start gap-3">
                <div class="h-8 w-8 bg-rose-200 rounded-xl flex items-center justify-center flex-shrink-0">
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-rose-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
                  </svg>
                </div>
                <div>
                  <p class="text-xs font-black text-rose-600 uppercase tracking-wider mb-1">Catatan Revisi Sebelumnya</p>
                  <p class="text-sm text-rose-700 italic">"{{ selectedEditItem.komentar_dpa }}"</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Footer Modal dengan Tombol Aksi -->
      <div class="p-6 bg-white border-t border-slate-200 flex justify-end gap-4 shrink-0">
        <button 
          @click="closeEditExistingModal" 
          class="px-8 py-3.5 bg-white border-2 border-slate-300 text-slate-600 font-black rounded-xl hover:bg-slate-50 hover:border-slate-400 transition-all text-sm uppercase tracking-wider flex items-center gap-2"
        >
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
          BATAL
        </button>
        <button 
          @click="saveEditExisting" 
          class="px-8 py-3.5 bg-gradient-to-r from-amber-500 to-orange-600 text-white font-black rounded-xl hover:from-amber-600 hover:to-orange-700 transition-all shadow-lg shadow-amber-200 text-sm uppercase tracking-wider flex items-center gap-2"
        >
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
          </svg>
          SIMPAN PERUBAHAN
        </button>
      </div>
    </div>
  </div>
</transition>

    <!-- Modal Kategori dengan Grouping Berdasarkan Level -> Kegiatan -> Sifat -> Nama Kegiatan -> Peran -->
    <transition name="fade">
      <div v-if="showKategoriModal" class="fixed inset-0 z-[80] flex items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">
        <div class="bg-white rounded-[2rem] shadow-2xl w-full max-w-4xl overflow-hidden flex flex-col max-h-[85vh]">
          <div class="p-6 border-b border-slate-100 flex justify-between items-center bg-gradient-to-r from-indigo-600 to-indigo-700">
            <div class="flex items-center gap-3">
              <div class="h-10 w-10 bg-white/20 rounded-xl flex items-center justify-center">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10" />
                </svg>
              </div>
              <div>
                <h3 class="text-2xl font-black text-white uppercase tracking-tight">Pilih Komponen Penilaian</h3>
                <p class="text-xs text-indigo-200 mt-1">Kelompok: Level → Bidang → Sifat → Nama Kegiatan → Peran</p>
              </div>
            </div>
            <button @click="showKategoriModal = false" class="text-white/70 hover:text-white hover:bg-white/20 h-10 w-10 flex items-center justify-center rounded-xl transition-all">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </button>
          </div>
          
          <div class="p-6 border-b border-slate-100 bg-white">
            <div class="relative">
              <svg xmlns="http://www.w3.org/2000/svg" class="absolute left-4 top-1/2 transform -translate-y-1/2 h-5 w-5 text-slate-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
              </svg>
              <input v-model="searchKategori" type="text" placeholder="Cari berdasarkan level, bidang, sifat, nama kegiatan, atau peran..." class="w-full bg-slate-50 border-2 border-slate-200 rounded-2xl py-4 pl-12 pr-4 text-base font-bold outline-none focus:border-indigo-500 transition-all shadow-sm" />
            </div>
          </div>
          
          <div class="flex-1 overflow-y-auto p-6 custom-scroll bg-gradient-to-br from-slate-50 to-white">
            <div v-if="Object.keys(groupedKategori).length === 0" class="text-center py-12 bg-white rounded-xl border border-slate-200 border-dashed">
              <div class="text-6xl mb-4 opacity-40">🔍</div>
              <p class="text-slate-500 font-bold text-lg">Tidak ada komponen yang ditemukan</p>
              <p class="text-slate-400 text-sm mt-1">Coba gunakan kata kunci pencarian yang berbeda</p>
            </div>
            
            <!-- Grouping berdasarkan Level -->
            <div v-for="(levelItems, levelName) in groupedKategori" :key="levelName" class="mb-8 last:mb-0">
              <div class="sticky top-0 z-10 bg-gradient-to-r from-indigo-50 to-white pt-2 pb-3 rounded-xl mb-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div class="h-10 w-10 bg-gradient-to-br from-indigo-500 to-indigo-600 rounded-xl flex items-center justify-center shadow-md">
                      <span class="text-white font-black text-sm">{{ levelName.charAt(0) }}</span>
                    </div>
                    <h4 class="text-xl font-black text-slate-800 uppercase tracking-tight">
                      Level: {{ levelName }}
                    </h4>
                  </div>
                  <span class="text-xs font-bold bg-indigo-100 text-indigo-700 px-3 py-1.5 rounded-full shadow-sm">
                    {{ levelItems.totalCount }} Kegiatan
                  </span>
                </div>
                <div class="h-px bg-gradient-to-r from-indigo-200 via-transparent to-transparent mt-2"></div>
              </div>
              
              <!-- Grouping berdasarkan Bidang di dalam Level -->
              <div v-for="(bidangItems, bidangName) in levelItems.byBidang" :key="bidangName" class="ml-4 mb-6">
                <div class="flex items-center gap-2 mb-3">
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-emerald-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4" />
                  </svg>
                  <h5 class="text-base font-black text-emerald-700 uppercase tracking-wider">Bidang: {{ bidangName }}</h5>
                  <span class="text-xs font-bold bg-emerald-100 text-emerald-600 px-2 py-0.5 rounded-full">{{ bidangItems.length }} Kegiatan</span>
                </div>
                
                <div class="ml-6 space-y-3">
                  <!-- Grouping berdasarkan Sifat di dalam Bidang -->
                  <div v-for="(sifatItems, sifatName) in groupBySifat(bidangItems)" :key="sifatName" class="mb-4">
                    <div class="flex items-center gap-2 mb-2">
                      <span :class="[
                        'w-2 h-2 rounded-full',
                        sifatName === 'Wajib' ? 'bg-rose-500' : 
                        sifatName === 'Pilihan' ? 'bg-amber-500' : 'bg-slate-400'
                      ]"></span>
                      <h6 class="text-sm font-black text-slate-600 uppercase tracking-wider">Sifat: {{ sifatName }}</h6>
                    </div>
                    
                    <div class="ml-4 space-y-2">
                      <!-- Grouping berdasarkan Nama Kegiatan di dalam Sifat -->
                      <div v-for="(kegiatanItems, kegiatanName) in groupByNamaKegiatan(sifatItems)" :key="kegiatanName" class="mb-3">
                        <div class="flex items-center gap-2 mb-2">
                          <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-indigo-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
                          </svg>
                          <h6 class="text-sm font-black text-indigo-600">{{ kegiatanName }}</h6>
                        </div>
                        
                        <div class="ml-6 space-y-2">
                          <!-- Menampilkan item berdasarkan Peran -->
                          <div 
                            v-for="kat in kegiatanItems" 
                            :key="kat.id"
                            @click="pilihKategori(kat)"
                            class="group bg-white p-4 rounded-xl border-2 border-slate-200 hover:border-indigo-400 hover:shadow-lg transition-all cursor-pointer"
                          >
                            <div class="flex flex-col lg:flex-row justify-between items-start lg:items-center gap-4">
                              <div class="flex-1">
                                <div class="flex flex-wrap gap-2 mb-2">
                                  <span class="inline-flex items-center gap-1 px-2.5 py-1 bg-indigo-50 text-indigo-700 text-xs font-black uppercase tracking-wider rounded-lg">
                                    <svg xmlns="http://www.w3.org/2000/svg" class="h-3 w-3" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
                                    </svg>
                                    Peran: {{ kat.partisipasi || '-' }}
                                  </span>
                                  <span class="inline-flex items-center gap-1 px-2.5 py-1 bg-slate-100 text-slate-600 text-xs font-black uppercase tracking-wider rounded-lg">
                                    <svg xmlns="http://www.w3.org/2000/svg" class="h-3 w-3" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 6l3 1m0 0l-3 9a5.002 5.002 0 006.001 0M6 7l3 9M6 7l6-2m6 2l3-1m-3 1l-3 9a5.002 5.002 0 006.001 0M18 7l3 9m-3-9l-6-2m0-2v2m0 16V5m0 16H9m3 0h3" />
                                    </svg>
                                    Level: {{ kat.level || '-' }}
                                  </span>
                                  <span class="inline-flex items-center gap-1 px-2.5 py-1 bg-amber-50 text-amber-600 text-xs font-black uppercase tracking-wider rounded-lg">
                                    <svg xmlns="http://www.w3.org/2000/svg" class="h-3 w-3" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 7h.01M7 3h5c.512 0 1.024.195 1.414.586l5 5a2 2 0 01.586 1.414V19a2 2 0 01-2 2H7a2 2 0 01-2-2V5a2 2 0 012-2z" />
                                    </svg>
                                    Sifat: {{ kat.sifat || '-' }}
                                  </span>
                                </div>
                                
                                <p class="text-base font-bold text-slate-800 group-hover:text-indigo-600 transition-colors">
                                  {{ kat.nama_kegiatan || kat.kegiatan }}
                                </p>
                              </div>
                              
                              <!-- Poin -->
                              <div class="text-right shrink-0">
                                <div class="flex items-baseline gap-1">
                                  <span class="text-3xl font-black text-indigo-600 group-hover:scale-110 transition-transform inline-block">{{ kat.poin || kat.bobot_poin || 0 }}</span>
                                  <span class="text-xs font-bold text-slate-500 uppercase">POIN</span>
                                </div>
                                <div class="text-xs text-slate-400 mt-1">{{ kat.bidang || '-' }}</div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <div class="p-4 border-t border-slate-100 bg-slate-50 flex justify-end">
            <button @click="showKategoriModal = false" class="px-6 py-2.5 bg-slate-600 text-white font-bold rounded-xl hover:bg-slate-700 transition-all text-sm">
              Tutup
            </button>
          </div>
        </div>
      </div>
    </transition>

    <!-- Modal Mahasiswa -->
<transition name="fade">
  <div v-if="showMhsModal" class="fixed inset-0 z-[60] flex items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">
    <div class="bg-white rounded-[3rem] shadow-2xl w-full max-w-6xl overflow-hidden flex flex-col max-h-[85vh]">
      <!-- Header Modal dengan Gradient Premium -->
      <div class="p-8 border-b border-slate-100 flex justify-between items-center bg-gradient-to-r from-indigo-600 to-indigo-700">
        <div class="flex items-center gap-5">
          <div class="h-14 w-14 bg-white/20 rounded-2xl flex items-center justify-center text-white backdrop-blur-sm">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z" />
            </svg>
          </div>
          <div>
            <h3 class="text-3xl font-black text-white uppercase tracking-tight">DAFTAR MAHASISWA BIMBINGAN</h3>
            <p class="text-sm font-bold text-indigo-200 mt-1 uppercase tracking-widest">Total {{ mhsBimbinganList.length }} Mahasiswa Terdaftar</p>
          </div>
        </div>
        <button @click="showMhsModal = false" class="text-white/70 hover:text-white hover:bg-white/20 h-12 w-12 flex items-center justify-center rounded-2xl transition-all">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      
      <!-- Search Bar -->
      <div class="p-6 border-b bg-white">
        <div class="relative">
          <svg xmlns="http://www.w3.org/2000/svg" class="absolute left-4 top-1/2 transform -translate-y-1/2 h-5 w-5 text-slate-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
          </svg>
          <input 
            v-model="searchMhs" 
            type="text" 
            placeholder="Cari mahasiswa berdasarkan nama atau NIM..." 
            class="w-full pl-12 pr-5 py-4 bg-slate-50 border-2 border-slate-200 rounded-2xl text-base font-bold focus:border-indigo-500 focus:ring-4 focus:ring-indigo-100 outline-none transition-all"
          />
          <div v-if="searchMhs" class="absolute right-4 top-1/2 transform -translate-y-1/2">
            <button @click="searchMhs = ''" class="text-slate-400 hover:text-indigo-600 transition-all">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </button>
          </div>
        </div>
      </div>

      <!-- Tabel Mahasiswa -->
      <div class="overflow-x-auto flex-1">
        <table class="w-full">
          <thead class="bg-indigo-50 sticky top-0">
            <tr>
              <th class="px-6 py-4 text-left text-xs font-black text-indigo-600 uppercase tracking-wider">NO</th>
              <th class="px-6 py-4 text-left text-xs font-black text-indigo-600 uppercase tracking-wider">NIM</th>
              <th class="px-6 py-4 text-left text-xs font-black text-indigo-600 uppercase tracking-wider">NAMA MAHASISWA</th>
              <th class="px-6 py-4 text-center text-xs font-black text-indigo-600 uppercase tracking-wider">TOTAL POIN</th>
              <th class="px-6 py-4 text-center text-xs font-black text-indigo-600 uppercase tracking-wider">ANTREAN VALIDASI</th>
              <th class="px-6 py-4 text-center text-xs font-black text-indigo-600 uppercase tracking-wider">AKSI</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100">
            <tr v-for="(mhs, idx) in paginatedMhsList" :key="mhs.nim" class="hover:bg-indigo-50/40 transition-all duration-200 group">
              <td class="px-6 py-5">
                <span class="text-sm font-black text-slate-400">{{ (mhsCurrentPage - 1) * mhsItemsPerPage + idx + 1 }}</span>
              </td>
              <td class="px-6 py-5">
                <span class="font-mono text-sm font-bold bg-indigo-50 text-indigo-700 px-3 py-1.5 rounded-lg">{{ mhs.nim }}</span>
              </td>
              <td class="px-6 py-5">
                <div class="flex items-center gap-3">
                  <div class="h-12 w-12 bg-gradient-to-br from-indigo-100 to-indigo-200 rounded-xl flex items-center justify-center font-black text-indigo-600 shadow-sm group-hover:scale-110 transition-transform">
                    {{ mhs.nama.charAt(0).toUpperCase() }}
                  </div>
                  <div>
                    <span class="font-black text-slate-800 group-hover:text-indigo-600 transition-colors">{{ mhs.nama }}</span>
                    <div class="flex items-center gap-1 mt-0.5">
                      <svg xmlns="http://www.w3.org/2000/svg" class="h-3 w-3 text-slate-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
                      </svg>
                      <span class="text-xs text-slate-500 font-medium">Mahasiswa Aktif</span>
                    </div>
                  </div>
                </div>
              </td>
              <td class="px-6 py-5 text-center">
                <div class="inline-flex items-center gap-2 px-4 py-2.5 bg-emerald-50 rounded-xl">
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-emerald-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                  </svg>
                  <span class="text-xl font-black text-emerald-700">{{ mhs.totalPoin }}</span>
                  <span class="text-xs font-bold text-emerald-500">POIN</span>
                </div>
              </td>
              <td class="px-6 py-5 text-center">
                <div v-if="mhs.perluFinal > 0" class="inline-flex items-center gap-2 px-4 py-2.5 bg-amber-50 rounded-xl">
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-amber-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                  </svg>
                  <span class="text-xl font-black text-amber-700">{{ mhs.perluFinal }}</span>
                  <span class="text-xs font-bold text-amber-500">BERKAS</span>
                </div>
                <div v-else class="inline-flex items-center gap-1 px-4 py-2.5 bg-slate-100 rounded-xl">
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-slate-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                  </svg>
                  <span class="text-sm font-bold text-slate-500">Tidak Ada</span>
                </div>
              </td>
              <td class="px-6 py-5 text-center">
                <button 
                  @click="selectMahasiswa(mhs.nim)" 
                  class="px-5 py-2.5 bg-gradient-to-r from-indigo-600 to-indigo-700 text-white rounded-xl text-sm font-bold hover:from-indigo-700 hover:to-indigo-800 transition-all shadow-md flex items-center gap-2 mx-auto group/btn"
                >
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 group-hover/btn:scale-110 transition-transform" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
                  </svg>
                  Lihat Data
                </button>
              </td>
            </tr>
            <tr v-if="filteredMhsList.length === 0">
              <td colspan="6" class="px-8 py-24 text-center">
                <div class="flex flex-col items-center justify-center">
                  <div class="text-8xl mb-4 opacity-30">👨‍🎓</div>
                  <p class="text-slate-500 font-bold text-xl mb-2">Tidak ada mahasiswa yang ditemukan</p>
                  <p class="text-slate-400 text-sm">Coba ubah kata kunci pencarian atau periksa kembali Nama/NIM</p>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- Footer Pagination -->
      <div v-if="filteredMhsList.length > 0" class="p-6 border-t border-slate-100 flex flex-col sm:flex-row justify-between items-center gap-4 bg-slate-50">
        <div class="flex items-center gap-3">
          <div class="h-8 w-8 bg-indigo-100 rounded-lg flex items-center justify-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-indigo-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2" />
            </svg>
          </div>
          <span class="text-sm font-bold text-slate-600">
            Menampilkan <strong class="text-indigo-600 text-base">{{ (mhsCurrentPage - 1) * mhsItemsPerPage + 1 }}</strong> - 
            <strong class="text-indigo-600 text-base">{{ Math.min(mhsCurrentPage * mhsItemsPerPage, filteredMhsList.length) }}</strong> 
            dari <strong class="text-indigo-600 text-base">{{ filteredMhsList.length }}</strong> mahasiswa
          </span>
        </div>
        <div class="flex gap-2">
          <button 
            @click="mhsCurrentPage > 1 ? mhsCurrentPage-- : null" 
            :disabled="mhsCurrentPage === 1" 
            class="px-5 py-2.5 bg-white border-2 border-slate-200 rounded-xl text-sm font-black text-slate-600 hover:bg-indigo-50 hover:text-indigo-600 hover:border-indigo-200 disabled:opacity-50 disabled:cursor-not-allowed transition-all flex items-center gap-2"
          >
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
            </svg>
            Sebelumnya
          </button>
          <div class="flex gap-1.5">
            <button 
              v-for="page in mhsTotalPages" 
              :key="page"
              @click="mhsCurrentPage = page"
              :class="[
                'w-10 h-10 rounded-xl text-sm font-black transition-all duration-200',
                mhsCurrentPage === page 
                  ? 'bg-gradient-to-r from-indigo-600 to-indigo-700 text-white shadow-md shadow-indigo-200 scale-105' 
                  : 'bg-white border-2 border-slate-200 text-slate-600 hover:bg-indigo-50 hover:text-indigo-600 hover:border-indigo-200'
              ]"
            >
              {{ page }}
            </button>
          </div>
          <button 
            @click="mhsCurrentPage < mhsTotalPages ? mhsCurrentPage++ : null" 
            :disabled="mhsCurrentPage === mhsTotalPages" 
            class="px-5 py-2.5 bg-white border-2 border-slate-200 rounded-xl text-sm font-black text-slate-600 hover:bg-indigo-50 hover:text-indigo-600 hover:border-indigo-200 disabled:opacity-50 disabled:cursor-not-allowed transition-all flex items-center gap-2"
          >
            Selanjutnya
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
            </svg>
          </button>
        </div>
      </div>
    </div>
  </div>
</transition>

    <!-- Modal Profile -->
    <transition name="fade">
      <div v-if="showProfileModal" class="fixed inset-0 z-[60] flex items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">
        <div class="bg-white rounded-[3rem] shadow-2xl w-full max-w-sm overflow-hidden text-center p-10 relative flex flex-col max-h-[95vh]">
          <button @click="showProfileModal = false" class="absolute top-6 right-6 p-2 text-slate-400 hover:bg-rose-50 hover:text-rose-600 rounded-xl transition-all">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" /></svg>
          </button>
          
          <div class="mt-6 flex justify-center mb-6">
            <div class="h-32 w-32 rounded-3xl overflow-hidden border-4 border-indigo-100 shadow-xl shadow-indigo-200">
              <img v-if="dosenProfile?.avatar" :src="dosenProfile.avatar" class="w-full h-full object-cover" />
              <div v-else class="w-full h-full bg-indigo-600 text-white flex items-center justify-center font-black text-5xl">
                 {{ (dosenProfile?.full_name || dosenProfile?.nama || dosenProfile?.username || 'D').charAt(0).toUpperCase() }}
              </div>
            </div>
          </div>
          <h2 class="text-2xl font-black text-slate-800 uppercase tracking-tight leading-tight">{{ dosenProfile?.full_name || dosenProfile?.nama || dosenProfile?.username }}</h2>
          <p class="text-sm font-bold text-indigo-600 uppercase tracking-widest mt-2">{{ dosenProfile?.nim_nip || dosenProfile?.nidn }}</p>
          <p class="text-base font-bold text-slate-500 mt-1">{{ dosenProfile?.jabatan || 'Dosen Pembimbing' }}</p>

          <div class="mt-8 space-y-5 text-left border-t border-slate-100 pt-8 overflow-y-auto custom-scroll">
            <div>
              <label class="text-xs font-black text-slate-400 uppercase tracking-widest ml-2 mb-2 block">Email Anda</label>
              <input v-model="dosenProfile.email" type="email" class="w-full bg-slate-50 border-2 border-slate-200 rounded-2xl px-5 py-4 text-base font-bold outline-none focus:border-indigo-500 transition-all" />
            </div>
            <div>
              <label class="text-xs font-black text-slate-400 uppercase tracking-widest ml-2 mb-2 block">No. WhatsApp</label>
              <input v-model="dosenProfile.no_telp" type="text" class="w-full bg-slate-50 border-2 border-slate-200 rounded-2xl px-5 py-4 text-base font-bold outline-none focus:border-indigo-500 transition-all" />
            </div>
          </div>

          <div class="mt-8 shrink-0">
            <button @click="updateProfile" class="w-full py-4 bg-indigo-600 text-white font-black rounded-2xl shadow-lg shadow-indigo-200 hover:bg-indigo-700 active:scale-95 transition-all text-sm uppercase tracking-widest">
              Simpan Perubahan
            </button>
          </div>
        </div>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { ref, onMounted, computed, watch } from "vue";
import { useRouter } from "vue-router";
import api from "../api/api";

const router = useRouter();

// STATE UTAMA
const pengajuanList = ref([]);
const mhsBimbinganList = ref([]);
const listKategori = ref([]);
const dosenProfile = ref({ full_name: "", nama: "", username: "", nim_nip: "", nidn: "", jabatan: "", avatar: null, email: "", no_telp: "" });

// UI STATE
const selectedMhsNim = ref(null);
const isShowingAll = ref(false);
const showDetailModal = ref(false);
const showMhsModal = ref(false);
const showProfileModal = ref(false);
const showKategoriModal = ref(false);
const searchKategori = ref("");
const selectedItem = ref({});
const komentarRevisi = ref("");

// STATE UNTUK MODAL MAHASISWA
const searchMhs = ref("");
const mhsCurrentPage = ref(1);
const mhsItemsPerPage = ref(10);

// STATE UNTUK EDIT MODE (KOREKSI)
const isEditMode = ref(false);
const editForm = ref({
  judul_kegiatan: "",
  kategori_id: null,
  kategori_name: "",
  tanggal_kegiatan: "",
  durasi_kegiatan: "",
  bobot_poin_kategori: 0
});

// STATE UNTUK EDIT RIWAYAT
const showEditExistingModal = ref(false);
const selectedEditItem = ref({});
const tempEditMode = ref(false);
const komentarEditExisting = ref("");
const editExistingForm = ref({
  judul_kegiatan: "",
  kategori_id: null,
  kategori_name: "",
  tanggal_kegiatan: "",
  durasi_kegiatan: "",
  bobot_poin_kategori: 0,
  status: ""
});

// DAFTAR STATUS
const availableStatuses = [
  { value: 'pending', label: 'Menunggu Validasi', color: 'amber' },
  { value: 'approved_final', label: 'Disetujui', color: 'emerald' },
  { value: 'rejected', label: 'Ditolak / Revisi', color: 'rose' }
];

// FILTER STATUS UNTUK TABEL UTAMA
const filterStatus = ref("all");
const searchRiwayat = ref("");
const currentPage = ref(1);
const itemsPerPage = ref(10);

// FUNGSI DOWNLOAD FILE
const downloadFile = async (url, fileName) => {
  if (!url) {
    alert("Tidak ada file yang dapat diunduh.");
    return;
  }

  try {
    let fileUrl = url;
    
    if (!url.startsWith('http://') && !url.startsWith('https://')) {
      fileUrl = `${window.location.origin}${url}`;
    }
    
    const response = await fetch(fileUrl, {
      headers: {
        'Authorization': `Bearer ${localStorage.getItem('access_token')}`
      }
    });
    
    if (!response.ok) {
      throw new Error(`Gagal mengunduh: ${response.statusText}`);
    }
    
    const blob = await response.blob();
    const blobUrl = window.URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = blobUrl;
    
    let finalFileName = fileName;
    if (fileName === 'sertifikat') {
      const extension = url.split('.').pop().split('?')[0];
      const validExtensions = ['jpg', 'jpeg', 'png', 'gif', 'webp', 'pdf', 'doc', 'docx'];
      if (validExtensions.includes(extension.toLowerCase())) {
        finalFileName = `sertifikat_${selectedItem.value.mahasiswa_nama || 'mahasiswa'}_${Date.now()}.${extension}`;
      } else {
        finalFileName = `sertifikat_${selectedItem.value.mahasiswa_nama || 'mahasiswa'}_${Date.now()}.file`;
      }
    } else if (fileName === 'link_kegiatan') {
      finalFileName = `link_kegiatan_${selectedItem.value.mahasiswa_nama || 'mahasiswa'}_${Date.now()}.html`;
    }
    
    link.download = finalFileName;
    link.click();
    window.URL.revokeObjectURL(blobUrl);
    
    alert(`✅ File berhasil diunduh sebagai ${finalFileName}`);
  } catch (error) {
    console.error('Download error:', error);
    
    if (confirm(`Gagal mengunduh file secara langsung. Buka di tab baru untuk menyimpan manual?`)) {
      let fileUrl = url;
      if (!url.startsWith('http://') && !url.startsWith('https://')) {
        fileUrl = `${window.location.origin}${url}`;
      }
      window.open(fileUrl, '_blank');
    } else {
      alert(`Gagal mengunduh file: ${error.message}`);
    }
  }
};

// ========== COMPUTED UNTUK MODAL MAHASISWA ==========
const filteredMhsList = computed(() => {
  let list = mhsBimbinganList.value;
  if (searchMhs.value) {
    const q = searchMhs.value.toLowerCase();
    list = list.filter(m => 
      m.nama.toLowerCase().includes(q) || 
      m.nim.toLowerCase().includes(q)
    );
  }
  return list;
});

const mhsTotalPages = computed(() => Math.ceil(filteredMhsList.value.length / mhsItemsPerPage.value) || 1);

const paginatedMhsList = computed(() => {
  const start = (mhsCurrentPage.value - 1) * mhsItemsPerPage.value;
  const end = start + mhsItemsPerPage.value;
  return filteredMhsList.value.slice(start, end);
});

// ========== COMPUTED UNTUK TABEL UTAMA ==========
const displayList = computed(() => {
  let list = pengajuanList.value;

  if (selectedMhsNim.value) {
    list = list.filter(p => (p.nim || p.mahasiswa_nim) === selectedMhsNim.value);
  } else if (!isShowingAll.value) {
    list = list.filter(p => p.status === 'pending');
  }

  if (searchRiwayat.value) {
    const q = searchRiwayat.value.toLowerCase();
    list = list.filter(p => 
      (p.judul_kegiatan || '').toLowerCase().includes(q) ||
      (p.mahasiswa_nama || '').toLowerCase().includes(q) ||
      (p.nim || p.mahasiswa_nim || '').toLowerCase().includes(q) ||
      (p.kategori_name || p.nama_kategori || '').toLowerCase().includes(q)
    );
  }
  
  return list;
});

const filteredByStatusList = computed(() => {
  let list = displayList.value;
  if (filterStatus.value !== "all") {
    list = list.filter(p => p.status === filterStatus.value);
  }
  return list;
});

const totalPages = computed(() => Math.ceil((isShowingAll ? filteredByStatusList.value : displayList.value).length / itemsPerPage.value) || 1);

const paginatedList = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage.value;
  const end = start + itemsPerPage.value;
  return displayList.value.slice(start, end);
});

const paginatedFilteredList = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage.value;
  const end = start + itemsPerPage.value;
  return filteredByStatusList.value.slice(start, end);
});

const totalBelumFinal = computed(() => {
  return pengajuanList.value.filter(p => p.status === 'pending').length;
});

// WATCHERS
watch([selectedMhsNim, isShowingAll, searchRiwayat, filterStatus], () => {
  currentPage.value = 1;
});

watch(searchMhs, () => {
  mhsCurrentPage.value = 1;
});

// HELPER FUNCTIONS
const getKategoriData = (item) => {
  const kategoriId = item.kategori || item.kategori_id;
  if (kategoriId && listKategori.value.length > 0) {
    return listKategori.value.find(k => k.id === kategoriId) || item;
  }
  return item;
};

const getNamaKegiatanFromKategori = (item) => {
  if (item.kategori_name) return item.kategori_name;
  if (item.nama_kategori) return item.nama_kategori;
  const k = getKategoriData(item);
  return k.nama_kegiatan || k.kegiatan || "Tidak ada kategori";
};

const isImage = (url) => /\.(jpeg|jpg|gif|png|webp)$/i.test(url);
const isPdf = (url) => /\.pdf$/i.test(url);

const statusClass = (status) => {
  const s = String(status).toLowerCase();
  if (s === 'approved_final' || s === 'valid') return 'bg-emerald-50 text-emerald-700 border-emerald-200';
  if (s === 'rejected' || s === 'tolak') return 'bg-rose-50 text-rose-700 border-rose-200';
  if (s === 'pending') return 'bg-amber-50 text-amber-700 border-amber-200';
  return 'bg-slate-100 text-slate-600 border-slate-200';
};

const formatStatusLabel = (status) => {
  const s = String(status).toLowerCase();
  if (s === 'approved_final' || s === 'valid') return 'DISETUJUI';
  if (s === 'rejected' || s === 'tolak') return 'DITOLAK';
  if (s === 'pending') return 'MENUNGGU';
  return s.toUpperCase();
};

// Filtered Kategori untuk pencarian
const filteredKategori = computed(() => {
  if (!searchKategori.value) return listKategori.value;
  const q = searchKategori.value.toLowerCase();
  return listKategori.value.filter(k => 
    (k.level || '').toLowerCase().includes(q) ||
    (k.bidang || '').toLowerCase().includes(q) ||
    (k.sifat || '').toLowerCase().includes(q) ||
    (k.nama_kegiatan || k.kegiatan || '').toLowerCase().includes(q) ||
    (k.partisipasi || '').toLowerCase().includes(q)
  );
});

// Helper function untuk grouping by sifat
const groupBySifat = (items) => {
  const groups = {
    'Wajib': [],
    'Pilihan': [],
    'Lainnya': []
  };
  
  items.forEach(item => {
    const sifat = (item.sifat || '').toLowerCase();
    if (sifat === 'wajib' || sifat.includes('wajib')) {
      groups['Wajib'].push(item);
    } else if (sifat === 'pilihan' || sifat.includes('pilihan')) {
      groups['Pilihan'].push(item);
    } else {
      groups['Lainnya'].push(item);
    }
  });
  
  // Hanya return group yang tidak kosong
  const result = {};
  for (const key in groups) {
    if (groups[key].length > 0) {
      result[key] = groups[key];
    }
  }
  return result;
};

// Helper function untuk grouping by nama kegiatan
const groupByNamaKegiatan = (items) => {
  const groups = {};
  
  items.forEach(item => {
    const nama = item.nama_kegiatan || item.kegiatan || 'Tidak Bernama';
    if (!groups[nama]) {
      groups[nama] = [];
    }
    groups[nama].push(item);
  });
  
  // Sorting berdasarkan nama kegiatan
  const sortedGroups = {};
  Object.keys(groups).sort().forEach(key => {
    sortedGroups[key] = groups[key];
  });
  
  return sortedGroups;
};

// GROUPING UTAMA: Level -> Bidang -> Sifat -> Nama Kegiatan -> Peran
const groupedKategori = computed(() => {
  const groups = {};
  
  filteredKategori.value.forEach(kat => {
    const level = kat.level || 'Tidak Ada Level';
    if (!groups[level]) {
      groups[level] = {
        byBidang: {}
      };
    }
    
    const bidang = kat.bidang || 'Tidak Ada Bidang';
    if (!groups[level].byBidang[bidang]) {
      groups[level].byBidang[bidang] = [];
    }
    
    groups[level].byBidang[bidang].push(kat);
  });
  
  // Sorting untuk setiap level
  const sortedGroups = {};
  Object.keys(groups).sort().forEach(level => {
    sortedGroups[level] = {
      byBidang: {},
      totalCount: 0
    };
    
    // Sorting bidang
    Object.keys(groups[level].byBidang).sort().forEach(bidang => {
      // Sort items dalam bidang berdasarkan Sifat -> Nama Kegiatan -> Peran
      const sortedItems = [...groups[level].byBidang[bidang]].sort((a, b) => {
        // 1. Sort berdasarkan Sifat
        const sifatA = a.sifat || '';
        const sifatB = b.sifat || '';
        if (sifatA !== sifatB) return sifatA.localeCompare(sifatB);
        
        // 2. Sort berdasarkan Nama Kegiatan
        const namaA = a.nama_kegiatan || a.kegiatan || '';
        const namaB = b.nama_kegiatan || b.kegiatan || '';
        if (namaA !== namaB) return namaA.localeCompare(namaB);
        
        // 3. Sort berdasarkan Peran
        const peranA = a.partisipasi || '';
        const peranB = b.partisipasi || '';
        return peranA.localeCompare(peranB);
      });
      
      sortedGroups[level].byBidang[bidang] = sortedItems;
      sortedGroups[level].totalCount += sortedItems.length;
    });
  });
  
  return sortedGroups;
});

const pilihKategori = (kat) => {
  if (tempEditMode.value) {
    editExistingForm.value.kategori_id = kat.id;
    editExistingForm.value.kategori_name = `${kat.nama_kegiatan || kat.kegiatan} (${kat.poin || kat.bobot_poin || 0} Poin)`;
    editExistingForm.value.bobot_poin_kategori = kat.poin || kat.bobot_poin || 0;
    tempEditMode.value = false;
  } else {
    editForm.value.kategori_id = kat.id;
    editForm.value.kategori_name = `${kat.nama_kegiatan || kat.kegiatan} (${kat.poin || kat.bobot_poin || 0} Poin)`;
    editForm.value.bobot_poin_kategori = kat.poin || kat.bobot_poin || 0;
  }
  showKategoriModal.value = false;
};

// API CALLS
const fetchDosenProfile = async () => {
  try {
    const res = await api.get("api/users/me/");
    dosenProfile.value = res.data;
  } catch (err) {
    if (err.response?.status === 401) router.push("/login");
  }
};

const updateProfile = async () => {
  try {
    await api.patch("api/users/me/", { 
      email: dosenProfile.value.email, 
      no_telp: dosenProfile.value.no_telp 
    });
    alert("Profil berhasil diperbarui!");
    showProfileModal.value = false;
  } catch (err) {
    console.error("Gagal update profil", err);
    alert("Terjadi kesalahan saat memperbarui profil.");
  }
};

const fetchKategori = async () => {
  try {
    const res = await api.get("api/kategori/");
    listKategori.value = res.data;
  } catch (err) {
    console.error("Gagal memuat daftar kategori", err);
  }
};

const fetchPengajuan = async () => {
  try {
    const res = await api.get("api/kegiatan/");
    const allData = res.data;
    pengajuanList.value = allData;
    
    const map = new Map();
    allData.forEach((item) => {
      const nim = item.nim || item.mahasiswa_nim;
      if (!nim) return;
      
      const poin = Number(item.bobot_poin_kategori) || 0;
      if (!map.has(nim)) {
        map.set(nim, {
          nama: item.mahasiswa_nama,
          nim,
          totalPoin: item.status === 'approved_final' ? poin : 0,
          perluFinal: item.status === 'pending' ? 1 : 0
        });
      } else {
        const m = map.get(nim);
        if (item.status === 'approved_final') m.totalPoin += poin;
        if (item.status === 'pending') m.perluFinal += 1;
      }
    });
    mhsBimbinganList.value = Array.from(map.values());
  } catch (err) {
    if (err.response?.status === 401) router.push("/login");
  }
};

// ACTIONS DETAIL & EDIT
const openDetail = (item) => {
  selectedItem.value = { ...item };
  komentarRevisi.value = item.komentar_dpa || "";
  isEditMode.value = false;
  showDetailModal.value = true;
};

const closeDetail = () => {
  showDetailModal.value = false;
  isEditMode.value = false;
};

const toggleEditMode = () => {
  if (!isEditMode.value) {
    editForm.value = {
      judul_kegiatan: selectedItem.value.judul_kegiatan,
      kategori_id: selectedItem.value.kategori || selectedItem.value.kategori_id,
      kategori_name: getNamaKegiatanFromKategori(selectedItem.value),
      tanggal_kegiatan: selectedItem.value.tanggal_kegiatan,
      durasi_kegiatan: selectedItem.value.durasi_kegiatan,
      bobot_poin_kategori: selectedItem.value.bobot_poin_kategori
    };
  }
  isEditMode.value = !isEditMode.value;
};

const submitPerbaikanData = async () => {
  if (!confirm("Simpan perubahan data ini dan setujui pengajuan?")) return;
  
  try {
    const payload = {
      judul_kegiatan: editForm.value.judul_kegiatan,
      kategori_id: editForm.value.kategori_id,
      tanggal_kegiatan: editForm.value.tanggal_kegiatan,
      durasi_kegiatan: editForm.value.durasi_kegiatan,
      is_edited_by_dpa: true,
      status: 'approved_final'
    };

    if (komentarRevisi.value) payload.komentar_dpa = komentarRevisi.value;

    await api.patch(`api/kegiatan/${selectedItem.value.id}/`, payload);
    alert("✅ Data berhasil diperbaiki dan disetujui!");
    
    showDetailModal.value = false;
    isEditMode.value = false;
    await fetchPengajuan();
  } catch (err) {
    console.error(err);
    alert("Terjadi kesalahan saat menyimpan perubahan data.");
  }
};

const submitTolakRevisi = async () => {
  if (!komentarRevisi.value || komentarRevisi.value.trim() === '') {
    alert("Mohon sertakan alasan penolakan pada kolom 'Catatan Tambahan untuk Mahasiswa'.");
    return;
  }
  if (!confirm("Tolak pengajuan ini? Mahasiswa akan diminta untuk melakukan revisi berdasarkan catatan Anda.")) return;

  try {
    await api.patch(`api/kegiatan/${selectedItem.value.id}/`, {
      status: 'rejected',
      komentar_dpa: komentarRevisi.value
    });
    alert("Pengajuan berhasil ditolak.");
    showDetailModal.value = false;
    await fetchPengajuan();
  } catch (err) {
    alert("Terjadi kesalahan sistem saat memperbarui status.");
  }
};

const updateStatus = async (id, statusBaru) => {
  if (!confirm(`Setujui pengajuan ini? Poin akan ditambahkan ke total poin mahasiswa.`)) return;
  try {
    const payload = { status: statusBaru };
    if (komentarRevisi.value) {
      payload.komentar_dpa = komentarRevisi.value;
    }
    await api.patch(`api/kegiatan/${id}/`, payload);
    alert("✅ Pengajuan telah disetujui!");
    showDetailModal.value = false;
    await fetchPengajuan();
  } catch (err) {
    console.error(err);
    alert("Gagal memperbarui status.");
  }
};

const openEditExisting = (item) => {
  selectedEditItem.value = { ...item };
  komentarEditExisting.value = item.komentar_dpa || "";
  
  editExistingForm.value = {
    judul_kegiatan: item.judul_kegiatan || "",
    kategori_id: item.kategori || item.kategori_id,
    kategori_name: getNamaKegiatanFromKategori(item),
    tanggal_kegiatan: item.tanggal_kegiatan || "",
    durasi_kegiatan: item.durasi_kegiatan || "",
    bobot_poin_kategori: item.bobot_poin_kategori || 0,
    status: item.status || "pending"
  };
  showEditExistingModal.value = true;
};

const closeEditExistingModal = () => {
  showEditExistingModal.value = false;
  komentarEditExisting.value = "";
  tempEditMode.value = false;
};

const saveEditExisting = async () => {
  if (editExistingForm.value.status === 'rejected') {
    if (!komentarEditExisting.value || komentarEditExisting.value.trim() === '') {
      alert("⚠️ PERINGATAN: Anda mengubah status menjadi DITOLAK/REVISI.\n\nWajib mengisi alasan penolakan/revisi pada kolom komentar!");
      return;
    }
  }
  
  if (!confirm("Apakah Anda yakin ingin mengubah data pengajuan ini?\n\nPerubahan akan langsung tercatat dalam sistem.")) return;
  
  try {
    const payload = {
      status: editExistingForm.value.status,
      is_edited_by_dpa: true
    };
    
    if (komentarEditExisting.value && komentarEditExisting.value.trim()) {
      payload.komentar_dpa = komentarEditExisting.value;
    }
    
    if (editExistingForm.value.judul_kegiatan !== selectedEditItem.value.judul_kegiatan && 
        editExistingForm.value.judul_kegiatan.trim() !== '') {
      payload.judul_kegiatan = editExistingForm.value.judul_kegiatan.trim();
    }
    
    if (editExistingForm.value.kategori_id !== (selectedEditItem.value.kategori || selectedEditItem.value.kategori_id)) {
      payload.kategori_id = editExistingForm.value.kategori_id;
    }
    
    if (editExistingForm.value.tanggal_kegiatan !== selectedEditItem.value.tanggal_kegiatan && 
        editExistingForm.value.tanggal_kegiatan) {
      payload.tanggal_kegiatan = editExistingForm.value.tanggal_kegiatan;
    }
    
    if (editExistingForm.value.durasi_kegiatan !== selectedEditItem.value.durasi_kegiatan) {
      payload.durasi_kegiatan = editExistingForm.value.durasi_kegiatan || "-";
    }
    
    const response = await api.patch(`api/kegiatan/${selectedEditItem.value.id}/`, payload);
    
    if (response.status === 200) {
      let msg = "✅ Data pengajuan berhasil diperbarui!";
      if (editExistingForm.value.status === 'rejected') {
        msg = "✅ Pengajuan ditolak. Mahasiswa akan menerima notifikasi beserta alasan penolakan.";
      }
      alert(msg);
      closeEditExistingModal();
      await fetchPengajuan();
    }
  } catch (err) {
    console.error("Error:", err.response?.data);
    
    if (err.response?.status === 400) {
      const errorData = err.response.data;
      let errorMessage = "Validasi gagal:\n";
      for (const [key, value] of Object.entries(errorData)) {
        errorMessage += `• ${key}: ${Array.isArray(value) ? value.join(', ') : value}\n`;
      }
      alert(errorMessage);
    } else if (err.response?.status === 401) {
      alert("Sesi berakhir. Silakan login kembali.");
      router.push("/login");
    } else {
      alert("Terjadi kesalahan. Silakan coba lagi.");
    }
  }
};

const selectMahasiswa = (nim) => { 
  selectedMhsNim.value = nim; 
  isShowingAll.value = false; 
  showMhsModal.value = false; 
  searchRiwayat.value = ""; 
  filterStatus.value = "all";
};

const showAllData = () => { 
  selectedMhsNim.value = null; 
  isShowingAll.value = true; 
  showMhsModal.value = false; 
  searchRiwayat.value = ""; 
  filterStatus.value = "all";
};

const resetFilter = () => { 
  selectedMhsNim.value = null; 
  isShowingAll.value = false; 
  showMhsModal.value = false; 
  searchRiwayat.value = ""; 
  filterStatus.value = "all";
};

const handleLogout = () => { 
  if(confirm("Apakah Anda yakin ingin keluar dari sistem?")) { 
    localStorage.removeItem('access_token'); 
    router.push("/login"); 
  } 
}; 

const hitungDurasiOtomatis = (item) => {
  if (item.durasi_kegiatan && item.durasi_kegiatan !== '-') {
    return item.durasi_kegiatan;
  }
  if (item.jam_mulai && item.jam_selesai) {
    return 'Dihitung dalam Jam';
  }
  return '1 Hari'; 
};

onMounted(() => { 
  fetchDosenProfile(); 
  fetchKategori();
  fetchPengajuan(); 
});
</script>

<style scoped>
.fade-enter-active, .fade-leave-active { transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1); }
.fade-enter-from, .fade-leave-to { opacity: 0; transform: scale(0.95) translateY(10px); }

.custom-scroll::-webkit-scrollbar { width: 6px; }
.custom-scroll::-webkit-scrollbar-track { background: transparent; }
.custom-scroll::-webkit-scrollbar-thumb { background: #475569; border-radius: 10px; }
.custom-scroll::-webkit-scrollbar-thumb:hover { background: #1e293b; }
</style>