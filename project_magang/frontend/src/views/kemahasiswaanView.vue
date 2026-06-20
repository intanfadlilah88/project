<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-900 via-blue-900 to-slate-900">
    <div class="container mx-auto px-4 py-8">
      <!-- Header -->
      <div class="bg-white/95 backdrop-blur-sm rounded-2xl shadow-2xl border border-blue-200 p-6 mb-8">
        <div class="flex items-center justify-between">
          <div class="flex items-center space-x-4">
            <img 
              src="/stie-sbilogo.jpg" 
              alt="STIE SBI Logo" 
              class="w-16 h-16 object-contain rounded-xl shadow-md bg-white p-1"
            />
            <div>
              <h1 class="text-2xl font-bold text-slate-800">Dashboard Monitoring Kemahasiswaan</h1>
              <p class="text-slate-600">Monitoring dan verifikasi berkas mahasiswa</p>
            </div>
          </div>
          <div class="flex gap-3">
            <button 
              @click="exportToExcel" 
              class="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded-lg transition-all duration-200 font-semibold text-sm shadow-md hover:shadow-lg flex items-center gap-2"
            >
              📊 Export Excel
            </button>
            <button 
              @click="logout"
              class="bg-red-600 hover:bg-red-700 text-white px-4 py-2 rounded-lg transition-all duration-200 font-semibold text-sm shadow-md hover:shadow-lg"
            >
              🚪 Logout
            </button>
          </div>
        </div>
      </div>

      <!-- Stats Cards -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
        <div class="bg-gradient-to-br from-blue-500 to-blue-700 rounded-xl shadow-lg p-6 text-white transform hover:scale-105 transition-transform duration-300">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-blue-100 text-sm font-semibold">Total Mahasiswa</p>
              <p class="text-4xl font-bold mt-2">{{ stats.total_mahasiswa }}</p>
            </div>
            <div class="text-5xl opacity-80">👨‍🎓</div>
          </div>
        </div>
        
        <div class="bg-gradient-to-br from-yellow-400 to-yellow-600 rounded-xl shadow-lg p-6 text-white transform hover:scale-105 transition-transform duration-300">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-yellow-100 text-sm font-semibold">Pengajuan Pending</p>
              <p class="text-4xl font-bold mt-2">{{ stats.total_pending }}</p>
            </div>
            <div class="text-5xl opacity-80">⏳</div>
          </div>
        </div>
        
        <div class="bg-gradient-to-br from-green-500 to-green-700 rounded-xl shadow-lg p-6 text-white transform hover:scale-105 transition-transform duration-300">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-green-100 text-sm font-semibold">Berkas Valid</p>
              <p class="text-4xl font-bold mt-2">{{ stats.total_valid }}</p>
            </div>
            <div class="text-5xl opacity-80">✅</div>
          </div>
        </div>
        
        <div class="bg-gradient-to-br from-red-500 to-red-700 rounded-xl shadow-lg p-6 text-white transform hover:scale-105 transition-transform duration-300">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-red-100 text-sm font-semibold">Berkas Ditolak</p>
              <p class="text-4xl font-bold mt-2">{{ stats.total_tolak }}</p>
            </div>
            <div class="text-5xl opacity-80">❌</div>
          </div>
        </div>
      </div>

      <!-- Refresh Button -->
      <div class="flex justify-end mb-4">
        <button 
          @click="refreshData" 
          :disabled="isLoading"
          class="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-lg transition-all duration-200 font-semibold text-sm shadow-md flex items-center gap-2"
        >
          <span :class="{'animate-spin': isLoading}">🔄</span>
          {{ isLoading ? 'Memuat...' : 'Refresh Data' }}
        </button>
      </div>

      <!-- Monitoring Table -->
      <div class="bg-white/95 backdrop-blur-sm rounded-2xl shadow-2xl border border-blue-200 overflow-hidden">
        <div class="p-6 border-b border-slate-200">
          <div class="flex flex-col md:flex-row justify-between items-center gap-4">
            <h2 class="text-xl font-bold text-slate-800">📋 Monitoring Berkas Mahasiswa</h2>
            <div class="relative">
              <input 
                type="text" 
                v-model="searchQuery" 
                placeholder="🔍 Cari NIM, Nama, atau Judul..." 
                class="w-full md:w-80 px-4 py-2 text-sm border-2 border-slate-200 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition-all"
              />
            </div>
          </div>
        </div>
        
        <div class="overflow-x-auto">
          <table class="w-full">
            <thead class="bg-slate-50 border-b-2 border-slate-200">
              <tr>
                <th class="px-6 py-3 text-left text-xs font-semibold text-slate-600 uppercase tracking-wider">No</th>
                <th class="px-6 py-3 text-left text-xs font-semibold text-slate-600 uppercase tracking-wider">NIM</th>
                <th class="px-6 py-3 text-left text-xs font-semibold text-slate-600 uppercase tracking-wider">Nama Mahasiswa</th>
                <th class="px-6 py-3 text-left text-xs font-semibold text-slate-600 uppercase tracking-wider">Prodi</th>
                <th class="px-6 py-3 text-left text-xs font-semibold text-slate-600 uppercase tracking-wider">Judul Kegiatan</th>
                <th class="px-6 py-3 text-left text-xs font-semibold text-slate-600 uppercase tracking-wider">Tgl Pelaksanaan</th>
                <th class="px-6 py-3 text-left text-xs font-semibold text-slate-600 uppercase tracking-wider">Status</th>
                <th class="px-6 py-3 text-center text-xs font-semibold text-slate-600 uppercase tracking-wider">Aksi</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200">
              <tr v-for="(item, index) in filteredKegiatan" :key="item.id" class="hover:bg-slate-50 transition-colors">
                <td class="px-6 py-4 text-sm text-slate-600">{{ index + 1 }}</td>
                <td class="px-6 py-4 text-sm font-mono font-semibold text-slate-700">{{ item.nim || '-' }}</td>
                <td class="px-6 py-4 text-sm text-slate-700">{{ item.mahasiswa_nama || '-' }}</td>
                <td class="px-6 py-4 text-sm text-slate-700">{{ item.prodi || '-' }}</td>
                <td class="px-6 py-4 text-sm text-slate-700">{{ item.judul_kegiatan || '-' }}</td>
                <td class="px-6 py-4 text-sm text-slate-700">{{ formatDate(item.tanggal_kegiatan) }}</td>
                <td class="px-6 py-4">
                  <span :class="getStatusClass(item.status)" class="px-3 py-1 rounded-full text-xs font-semibold">
                    {{ formatStatus(item.status) }}
                  </span>
                </td>
                <td class="px-6 py-4 text-center">
                  <div class="flex gap-2 justify-center">
                    <button 
                      @click="downloadFile(item.id, item.judul_kegiatan)" 
                      :disabled="!item.bukti_sertifikat"
                      class="bg-blue-500 hover:bg-blue-600 text-white px-3 py-2 rounded-lg text-sm font-semibold transition-all disabled:bg-gray-300 disabled:cursor-not-allowed shadow-md hover:shadow-lg"
                      title="Download Berkas"
                    >
                      📥 Berkas
                    </button>
                  </div>
                </td>
              </tr>
              <tr v-if="filteredKegiatan.length === 0 && !isLoading">
                <td colspan="8" class="px-6 py-12 text-center text-slate-500">
                  <div class="text-6xl mb-4">📭</div>
                  <p class="text-lg">Tidak ada data berkas ditemukan</p>
                  <p class="text-sm mt-2">Silakan tambah data pengajuan terlebih dahulu</p>
                </td>
              </tr>
              <tr v-if="isLoading">
                <td colspan="8" class="px-6 py-12 text-center text-slate-500">
                  <div class="flex justify-center items-center gap-2">
                    <div class="w-6 h-6 border-3 border-blue-500 border-t-transparent rounded-full animate-spin"></div>
                    <p class="text-lg">Memuat data...</p>
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';
import { useRouter } from 'vue-router';
import api from '../api/api';
import * as XLSX from 'xlsx';

const router = useRouter();

// State data
const isLoading = ref(true);
const stats = ref({
  total_mahasiswa: 0,
  total_pending: 0,
  total_valid: 0,
  total_tolak: 0
});
const kegiatanList = ref([]);
const searchQuery = ref('');

// Computed untuk pencarian
const filteredKegiatan = computed(() => {
  if (!searchQuery.value) return kegiatanList.value;
  const q = searchQuery.value.toLowerCase();
  return kegiatanList.value.filter(item => 
    (item.nim && item.nim.toLowerCase().includes(q)) || 
    (item.mahasiswa_nama && item.mahasiswa_nama.toLowerCase().includes(q)) ||
    (item.judul_kegiatan && item.judul_kegiatan.toLowerCase().includes(q)) ||
    (item.prodi && item.prodi.toLowerCase().includes(q))
  );
});

// ==================== PERBAIKAN: Gunakan endpoint yang benar ====================

// Fungsi mengambil data dashboard dari endpoint KemahasiswaanDashboardView
const fetchDashboardData = async () => {
  try {
    console.log('Mengambil data dashboard dari /api/kemahasiswaan/dashboard/...');
    const response = await api.get('/api/kemahasiswaan/dashboard/');
    console.log('Dashboard response:', response.data);
    
    if (response.data && response.data.stats) {
      stats.value = {
        total_mahasiswa: response.data.stats.total_mahasiswa || 0,
        total_pending: response.data.stats.total_pending || 0,
        total_valid: response.data.stats.total_valid || 0,
        total_tolak: response.data.stats.total_tolak || 0
      };
      return true;
    }
    return false;
  } catch (error) {
    console.error("Gagal mengambil data statistik:", error);
    console.error("Error detail:", error.response?.status, error.response?.data);
    return false;
  }
};

// Fungsi mengambil list kegiatan dari endpoint KemahasiswaanKegiatanView
const fetchKegiatan = async () => {
  try {
    console.log('Mengambil data kegiatan dari /api/kemahasiswaan/kegiatan/...');
    const response = await api.get('/api/kemahasiswaan/kegiatan/');
    console.log('Kegiatan response:', response.data);
    
    if (response.data && Array.isArray(response.data)) {
      kegiatanList.value = response.data.map(item => ({
        id: item.id,
        nim: item.nim || '-',
        mahasiswa_nama: item.mahasiswa_nama || '-',
        prodi: item.prodi || '-',
        judul_kegiatan: item.judul_kegiatan || '-',
        status: item.status || 'pending',
        bukti_sertifikat: item.bukti_sertifikat || null,
        tanggal_kegiatan: item.tanggal_pelaksanaan || null,
        durasi_kegiatan: item.durasi || '-',
        created_at: item.created_at || null
      }));
      console.log('Data kegiatan berhasil dimuat:', kegiatanList.value.length, 'items');
      return true;
    }
    return false;
  } catch (error) {
    console.error("Gagal mengambil data kegiatan:", error);
    console.error("Error detail:", error.response?.status, error.response?.data);
    return false;
  }
};

// Fungsi untuk memuat data
const loadData = async () => {
  isLoading.value = true;
  console.log('Memuat data dari backend...');
  
  // Cek token sebelum load data
  const token = localStorage.getItem('access_token');
  console.log('Token saat loadData:', token ? 'Ada' : 'Tidak ada');
  
  if (!token) {
    console.error('Token tidak ditemukan, redirect ke login');
    router.push('/login');
    return;
  }
  
  // Set header Authorization
  api.defaults.headers.common['Authorization'] = `Bearer ${token}`;
  
  await Promise.all([
    fetchDashboardData(),
    fetchKegiatan()
  ]);
  
  isLoading.value = false;
  console.log('Selesai memuat data');
};

// Refresh data
const refreshData = () => {
  loadData();
};

// Format tanggal helper
const formatDate = (date) => {
  if (!date) return '-';
  try {
    const d = new Date(date);
    if (isNaN(d.getTime())) return '-';
    return d.toLocaleDateString('id-ID', {
      day: '2-digit',
      month: 'long',
      year: 'numeric'
    });
  } catch (e) {
    return '-';
  }
};

// Export ke Excel
const exportToExcel = () => {
  if (filteredKegiatan.value.length === 0) {
    alert('Tidak ada data untuk diexport');
    return;
  }

  const excelData = filteredKegiatan.value.map((item, index) => ({
    'No': index + 1,
    'NIM': item.nim || '-',
    'Nama Mahasiswa': item.mahasiswa_nama || '-',
    'Program Studi': item.prodi || '-',
    'Judul Kegiatan': item.judul_kegiatan || '-',
    'Tanggal Pelaksanaan': formatDate(item.tanggal_kegiatan),
    'Durasi': item.durasi_kegiatan || '-',
    'Tanggal Pengajuan': formatDate(item.created_at),
    'Status': formatStatus(item.status)
  }));

  const summaryData = [
    { 'No': '', 'NIM': '', 'Nama Mahasiswa': '', 'Program Studi': '', 'Judul Kegiatan': '', 'Tanggal Pelaksanaan': '', 'Durasi': '', 'Tanggal Pengajuan': '', 'Status': '' },
    { 'No': 'SUMMARY', 'NIM': '', 'Nama Mahasiswa': '', 'Program Studi': '', 'Judul Kegiatan': '', 'Tanggal Pelaksanaan': '', 'Durasi': '', 'Tanggal Pengajuan': '', 'Status': '' },
    { 'No': 'Total Mahasiswa:', 'NIM': stats.value.total_mahasiswa, 'Nama Mahasiswa': '', 'Program Studi': '', 'Judul Kegiatan': '', 'Tanggal Pelaksanaan': '', 'Durasi': '', 'Tanggal Pengajuan': '', 'Status': '' },
    { 'No': 'Pengajuan Pending:', 'NIM': stats.value.total_pending, 'Nama Mahasiswa': '', 'Program Studi': '', 'Judul Kegiatan': '', 'Tanggal Pelaksanaan': '', 'Durasi': '', 'Tanggal Pengajuan': '', 'Status': '' },
    { 'No': 'Berkas Valid:', 'NIM': stats.value.total_valid, 'Nama Mahasiswa': '', 'Program Studi': '', 'Judul Kegiatan': '', 'Tanggal Pelaksanaan': '', 'Durasi': '', 'Tanggal Pengajuan': '', 'Status': '' },
    { 'No': 'Berkas Ditolak:', 'NIM': stats.value.total_tolak, 'Nama Mahasiswa': '', 'Program Studi': '', 'Judul Kegiatan': '', 'Tanggal Pelaksanaan': '', 'Durasi': '', 'Tanggal Pengajuan': '', 'Status': '' }
  ];

  const finalData = [...excelData, ...summaryData];
  const ws = XLSX.utils.json_to_sheet(finalData);
  
  ws['!cols'] = [
    { wch: 5 }, { wch: 15 }, { wch: 25 }, { wch: 15 }, 
    { wch: 40 }, { wch: 15 }, { wch: 10 }, { wch: 15 }, { wch: 15 }
  ];

  const wb = XLSX.utils.book_new();
  XLSX.utils.book_append_sheet(wb, ws, 'Monitoring Kemahasiswaan');
  
  const fileName = `Monitoring_Kemahasiswaan_${new Date().toISOString().slice(0, 19).replace(/:/g, '-')}.xlsx`;
  XLSX.writeFile(wb, fileName);
  
  alert('✅ Data berhasil diexport ke Excel!');
};

// Download file berkas
const downloadFile = async (id, title) => {
  if (!id) {
    alert('❌ ID kegiatan tidak ditemukan');
    return;
  }
  
  try {
    const response = await api({
      url: `/api/download-berkas/${id}/`,
      method: 'GET',
      responseType: 'blob',
    });
    
    if (response.data.size === 0) {
      throw new Error('File kosong');
    }
    
    const blob = new Blob([response.data]);
    const url = window.URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    const fileName = `Berkas_${(title || 'kegiatan').replace(/\s+/g, '_')}.pdf`;
    link.setAttribute('download', fileName);
    document.body.appendChild(link);
    link.click();
    link.remove();
    window.URL.revokeObjectURL(url);
    
    alert('✅ Berkas berhasil diunduh!');
  } catch (error) {
    console.error("Download error:", error);
    alert('❌ Gagal mengunduh berkas. File mungkin tidak tersedia.');
  }
};

// Logout
const logout = () => {
  localStorage.removeItem('access_token');
  localStorage.removeItem('refresh_token');
  localStorage.removeItem('user_role');
  localStorage.removeItem('user_name');
  localStorage.removeItem('user_nim_nip');
  
  delete api.defaults.headers.common['Authorization'];
  
  router.push('/login');
};

// Helper status
const getStatusClass = (status) => {
  const statusMap = {
    'pending': 'bg-yellow-100 text-yellow-800',
    'approved_dpa': 'bg-blue-100 text-blue-800',
    'approved_final': 'bg-green-100 text-green-800',
    'rejected': 'bg-red-100 text-red-800',
    'revisi': 'bg-orange-100 text-orange-800'
  };
  return statusMap[status] || 'bg-gray-100 text-gray-800';
};

const formatStatus = (status) => {
  const statusMap = {
    'pending': 'PENDING',
    'approved_dpa': 'DISETUJUI DPA',
    'approved_final': 'DISETUJUI FINAL',
    'rejected': 'DITOLAK',
    'revisi': 'REVISI'
  };
  return statusMap[status] || (status || 'UNKNOWN').toUpperCase();
};

// Lifecycle hook
onMounted(() => {
  const token = localStorage.getItem('access_token');
  const role = localStorage.getItem('user_role');
  
  console.log('=== ON MOUNTED ===');
  console.log('Token:', token ? 'ADA' : 'TIDAK ADA');
  console.log('User Role:', role);
  
  if (!token) {
    console.error('Token tidak ditemukan! Redirect ke login...');
    router.push('/login');
    return;
  }
  
  if (role !== 'kemahasiswaan') {
    console.error('Role bukan kemahasiswaan! Role saat ini:', role);
    router.push('/login');
    return;
  }
  
  api.defaults.headers.common['Authorization'] = `Bearer ${token}`;
  loadData();
});
</script>

<style scoped>
.transform {
  transition: all 0.3s ease;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.animate-spin {
  animation: spin 1s linear infinite;
}

::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 10px;
}

::-webkit-scrollbar-thumb {
  background: #888;
  border-radius: 10px;
}

::-webkit-scrollbar-thumb:hover {
  background: #555;
}
</style>