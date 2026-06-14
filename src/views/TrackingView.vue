<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-950 via-slate-900 to-indigo-950 overflow-hidden relative">

  <MyNavbar />

  <!-- Background Effects -->
  <div class="absolute w-96 h-96 bg-purple-600/20 rounded-full blur-3xl top-10 left-10"></div>
  <div class="absolute w-96 h-96 bg-cyan-500/20 rounded-full blur-3xl bottom-10 right-10"></div>

  <main class="relative z-10 max-w-7xl mx-auto px-6 py-10">
        <div class="flex flex-col gap-6">
            
            <!-- Card Form Tambah DO -->
            <div class="main-card rounded-3xl shadow-2xl p-6 md:p-8">
                <div class="flex items-center gap-3 mb-6 border-b border-white/10 pb-4">
    <div class="bg-purple-500/20 text-purple-400 p-3 rounded-xl">
        <i class="fa-solid fa-truck-fast text-xl"></i>
    </div>
    <h2 class="text-2xl font-bold text-white m-0">Tracking DO</h2>
</div>
                
                <form @submit.prevent="submitDO" class="space-y-4">
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
                        <div>
                           <label class="block text-sm font-semibold text-slate-400 mb-1.5 !text-left">Nomor DO:</label>
                            <input type="text" v-model="newDO.nomorDO" disabled class="!w-full !px-4 !py-2.5 !rounded-lg !border !border-gray-300 !bg-gray-100 !-5text-gray00 !outline-none !cursor-not-allowed !m-0 !text-sm !box-border">
                        </div>
                        <div>
                            <label class="block text-sm font-semibold text-slate-400 mb-1.5 !text-left">NIM:</label>
                            <input type="text" v-model="newDO.nim" placeholder="Masukkan NIM" class="!w-full !px-4 !py-2.5 !rounded-lg !border !border-gray-300 !bg-white focus:!ring-2 focus:!ring-blue-500 !outline-none !transition-all !m-0 !text-sm !box-border">
                        </div>
                        <div>
                            <label class="block text-sm font-semibold text-slate-400 mb-1.5 !text-left">Nama:</label>
                            <input type="text" v-model="newDO.nama" placeholder="Nama Lengkap" class="!w-full !px-4 !py-2.5 !rounded-lg !border !border-gray-300 !bg-white focus:!ring-2 focus:!ring-blue-500 !outline-none !transition-all !m-0 !text-sm !box-border">
                        </div>
                    </div>
                
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-5 items-end m-0 mt-4">
                        <div>
                            <label class="block text-sm font-semibold text-slate-400 mb-1.5 !text-left">Ekspedisi:</label>
                            <select v-model="newDO.ekspedisi" class="!w-full !px-4 !py-2.5 !rounded-lg !border !border-gray-300 !bg-white focus:!ring-2 focus:!ring-blue-500 !outline-none !transition-all !cursor-pointer !m-0 !text-sm !box-border">
                                <option disabled value="">Pilih Ekspedisi</option>
                                <option v-for="(exp, i) in pengirimanList" :key="i" :value="exp.nama">{{ exp.nama }}</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-sm font-semibold text-slate-400 mb-1.5 !text-left">Paket Bahan Ajar:</label>
                            <select v-model="newDO.paket" class="!w-full !px-4 !py-2.5 !rounded-lg !border !border-gray-300 !bg-white focus:!ring-2 focus:!ring-blue-500 !outline-none !transition-all !cursor-pointer !m-0 !text-sm !box-border">
                                <option disabled value="">Pilih Paket</option>
                                <option v-for="(p, i) in paketList" :key="i" :value="p.kode">{{ p.kode }} - {{ p.nama }}</option>
                            </select>
                        </div>
                        <div class="w-full">
                       <label class="block text-sm font-semibold text-slate-400 mb-1.5 !text-left">Tanggal Kirim:</label>
                            <input type="date" v-model="newDO.tanggalKirim" class="!w-full !px-4 !py-2.5 !rounded-lg !border !border-gray-300 !bg-white focus:!ring-2 focus:!ring-blue-500 !outline-none !transition-all !cursor-pointer !m-0 !text-sm !box-border">
                        </div>
                    </div>
                
                    <!-- Detail Paket -->
                    <div v-if="selectedPaket" class="mt-6 bg-white/5 border border-white/10 rounded-xl p-5 shadow-inner m-0">
    <h4 class="text-white font-bold mb-3 flex items-center gap-2 m-0">
        <i class="fa-solid fa-box-open text-purple-400"></i> Detail Isi Paket:
    </h4>
    <ol class="list-decimal list-inside text-slate-300 space-y-1 ml-2 text-sm m-0 !text-left">
        <li v-for="(item, i) in selectedPaket.isi" :key="i">{{ item }}</li>
    </ol>
    <div class="mt-4 pt-3 border-t border-white/10">
        <p class="text-slate-200 font-semibold m-0 flex justify-between items-center text-sm">
            Total Harga:
            <span class="text-xl text-cyan-400 font-bold ml-2">Rp {{ selectedPaket.harga.toLocaleString('id-ID') }}</span>
        </p>
    </div>
</div>
                
                    <div class="flex justify-end mt-6">
                      
                        <button type="submit" class="!bg-gradient-to-r !from-purple-600 !to-indigo-600 hover:!from-purple-500 hover:!to-indigo-500 !text-white !font-bold !py-2.5 !px-6 !rounded-lg !shadow-md hover:!shadow-lg !transition-all !flex !items-center !justify-center !gap-2 !border-none !w-full sm:!w-auto !cursor-pointer !m-0 !text-sm">
                            <i class="fa-solid fa-plus"></i> Tambah DO Baru
                        </button>
                    </div>
                </form>
            </div>

            <!-- Card Tabel Tracking -->
            <div class="main-card tracking-table rounded-3xl shadow-2xl overflow-hidden w-full">
                <div class="p-6 border-b borser-white/10 flex items-center gap-3">
                    <i class="fa-solid fa-list-check text-cyan-400 text-xl"></i>
                    <h3 class="text-lg font-bold text-white m-0">Daftar Tracking DO</h3>
                </div>
                
                <div class="overflow-x-auto w-full">
                    <table class="w-full text-sm text-left m-0 border-collapse">
                        <thead>
                            <tr>
                                <!-- Header Table dipaksa berwarna bg-white dan tulisan biru gelap (text-blue-900) -->
                                
    <th class="p-4 font-semibold border-b border-white/10 text-left">Nomor DO</th>
    <th class="p-4 font-semibold border-b border-white/10 text-left">NIM</th>
    <th class="p-4 font-semibold border-b border-white/10 text-left">Nama</th>
    <th class="p-4 font-semibold border-b border-white/10 text-left">Ekspedisi</th>
    <th class="p-4 font-semibold border-b border-white/10 text-left">Paket</th>
    <th class="p-4 font-semibold border-b border-white/10 text-left">Tanggal Kirim</th>
    <th class="p-4 font-semibold border-b border-white/10 text-left">Total</th>
    <th class="p-4 font-semibold border-b border-white/10 text-center">Aksi</th>
</tr>
                        </thead>
                        <tbody>
                            <tr v-for="(item, key) in trackingList" :key="key" class="hover:bg-white/5 transition-colors border-b border-white/5">
    <td class="p-4 font-mono text-xs text-slate-300 !text-left">{{ key }}</td>
    <td class="p-4 text-xs text-slate-300 !text-left">{{ item.nim }}</td>
    <td class="p-4 font-medium text-white !text-left">{{ item.nama }}</td>
    <td class="p-4 !text-left"><span class="bg-purple-500/20 text-purple-300 px-2.5 py-1 rounded-lg text-xs font-bold border border-purple-500/30">{{ item.ekspedisi }}</span></td>
    <td class="p-4 text-slate-300 !text-left">{{ item.paket }}</td>
    <td class="p-4 text-slate-300 !text-left">{{ item.tanggalKirim }}</td>
    <td class="p-4 font-semibold text-cyan-300 whitespace-nowrap !text-left">Rp {{ item.total.toLocaleString('id-ID') }}</td>
    <td class="p-4 !text-center">
                                    <!-- Tombol Detail dipaksa berwarna biru khasnya -->
                                   <button @click="showDetail(item, key)" class="!bg-purple-500/20 hover:!bg-purple-500/40 !text-purple-300 !font-semibold !py-2 !px-4 !rounded-lg !inline-flex !items-center !justify-center !gap-2 !transition-colors !text-xs !border !border-purple-500/30 !cursor-pointer !shadow-sm !m-0">
                                        <i class="fa-solid fa-circle-info"></i> Detail
                                    </button>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <!-- MODAL DETAIL TRACKING -->
            <div v-if="selectedDO" class="fixed inset-0 bg-black/50 backdrop-blur-sm flex justify-center items-center z-[1000] p-4" @click.self="closeDetail">
                <div class="backdrop-blur-xl bg-slate-900/80 border border-white/20 p-6 md:p-8 rounded-3xl w-full max-w-lg relative shadow-2xl transform transition-all animate-[fadeIn_0.3s_ease-out] !text-left">
    
   <button @click="closeDetail" class="absolute top-4 right-4 text-slate-400 hover:text-red-400 text-3xl leading-none bg-transparent border-none cursor-pointer transition-colors">&times;</button>
    
    <div class="flex items-center gap-3 border-b border-white/10 pb-3 mb-4">
        <i class="fa-solid fa-route text-purple-400 text-2xl"></i>
        <h3 class="text-xl font-bold text-white m-0">Detail Perjalanan</h3>
    </div>
    
    <div class="bg-white/5 p-4 rounded-xl mb-5 border border-white/10">
        <p class="text-sm text-slate-400 m-0 mb-1">Nomor DO:</p>
        <p class="text-lg font-bold text-cyan-400 m-0 mb-3">{{ selectedDO.nomorDO }}</p>
        
        <div class="grid grid-cols-2 gap-4">
            <div>
                <p class="text-xs text-slate-400 m-0">Penerima:</p>
                <p class="text-sm font-semibold text-white m-0">{{ selectedDO.nama }}</p>
            </div>
            <div>
                <p class="text-xs text-slate-400 m-0">Ekspedisi:</p>
                <p class="text-sm font-semibold text-white m-0">{{ selectedDO.ekspedisi }}</p>
            </div>
        </div>
    </div>
                    
                    <!-- Timeline Perjalanan Modal -->
                    <div class="max-h-[300px] overflow-y-auto pr-2">
                        <div class="relative pl-4 border-l-2 border-gray-200 ml-2 space-y-6 mt-2 mb-2">
                            <div v-for="(p, i) in selectedDO.perjalanan" :key="i" class="relative">
                                <div class="absolute -left-[21px] top-1 w-3 h-3 bg-orange-500 rounded-full border-2 border-white shadow-sm"></div>
                                <span class="text-xs font-bold text-orange-500 block mb-1"><i class="fa-regular fa-clock"></i> {{ p.waktu }}</span>
                                <p class="text-sm text-slate-300 m-0 leading-relaxed">{{ p.keterangan }}</p>
                            </div>
                        </div>
                        <div v-if="!selectedDO.perjalanan || selectedDO.perjalanan.length === 0" class="text-center text-gray-400 py-4 italic text-sm">
                            Belum ada riwayat perjalanan
                        </div>
                    </div>

                </div>
            </div>

        </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from "vue";
import Swal from "sweetalert2";
import dataRaw from "../json/dataBahanAjar.json";
import MyNavbar from "../components/MyNavbar.vue";

const pengirimanList = ref(dataRaw.pengirimanList);
const paketList = ref(dataRaw.paket);

/* trackingList is an OBJECT, so keep it as an object */
const trackingList = ref({});

// Convert tracking array → object
dataRaw.tracking.forEach((entry) => {
  const key = Object.keys(entry)[0];
  trackingList.value[key] = entry[key];
});

/* NEW DO state */
const newDO = ref({
  nomorDO: "",
  nim: "",
  nama: "",
  ekspedisi: "",
  paket: "",

  tanggalKirim: new Date().toISOString().split("T")[0],
  total: 0,
});

// State untuk menyimpan data Modal
const selectedDO = ref(null);

/* COMPUTED — Pilih Paket berdasarkan kode yang dipilih */
const selectedPaket = computed(() => {
  return paketList.value.find((p) => p.kode === newDO.value.paket);
});

/* COMPUTED — auto-generate nomor DO */
const nextNomorDO = computed(() => {
  const year = new Date().getFullYear();
  const existingKeys = Object.keys(trackingList.value);
  const nextSeq = existingKeys.length + 1;
  const nomor = String(nextSeq).padStart(4, "0");
  return `DO${year}-${nomor}`;
});

/* WATCH — update harga */
watch(selectedPaket, (newVal) => {
  if (newVal) newDO.value.total = newVal.harga;
  else newDO.value.total = 0;
});

/* METHODS */
const submitDO = () => {
  if (
    !newDO.value.nim ||
    !newDO.value.nama ||
    !newDO.value.ekspedisi ||
    !newDO.value.paket
  ) {
    Swal.fire({
      icon: "warning",
      title: "Data Belum Lengkap",
      text: "Lengkapi semua kolom sebelum menyimpan.",
      confirmButtonColor: "#f97316"
    });
    return;
  }

  const nomor = nextNomorDO.value;
  newDO.value.nomorDO = nomor;

  const newData = {
    nim: newDO.value.nim,
    nama: newDO.value.nama,
    status: "Dalam Proses",
    ekspedisi: newDO.value.ekspedisi,
    tanggalKirim:
      newDO.value.tanggalKirim || new Date().toISOString().split("T")[0],
    paket: newDO.value.paket,
    total: newDO.value.total,
    perjalanan: [
      {
        waktu: new Date().toLocaleString("id-ID"),
        keterangan: "Data DO dibuat dan menunggu pengiriman",
      },
    ],
  };

  trackingList.value[nomor] = newData;

  Swal.fire({
    icon: "success",
    title: "Data Berhasil Disimpan",
    html: `
        <p>Nomor DO: <b>${nomor}</b></p>
        <p>Nama: <b>${newDO.value.nama}</b></p>
        <p>Paket: <b>${newDO.value.paket}</b></p>
      `,
    confirmButtonText: "Oke",
    confirmButtonColor: "#1e3a8a",
  });

  // Reset form
  newDO.value = {
    nomorDO: nextNomorDO.value,
    nim: "",
    nama: "",
    ekspedisi: "",
    paket: "",
    tanggalKirim: new Date().toISOString().split("T")[0],
    total: 0,
  };
};

// Metode Modal
const showDetail = (item, key) => {
    let nomor = typeof key === 'string' ? key : Object.keys(trackingList.value).find(k => trackingList.value[k] === item);
    selectedDO.value = { ...item, nomorDO: nomor };
};

const closeDetail = () => {
    selectedDO.value = null;
};

onMounted(() => {
  newDO.value.nomorDO = nextNomorDO.value;
});
</script>

<style scoped>
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: scale(.95);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.main-card{
  backdrop-filter:blur(20px);
  background:linear-gradient(
    135deg,
    rgba(30,41,59,.90),
    rgba(30,58,138,.45)
  );
  border:1px solid rgba(255,255,255,.08);
  box-shadow:
    0 10px 30px rgba(0,0,0,.35),
    inset 0 1px 0 rgba(255,255,255,.05);
}

.main-card h2,
.main-card h3,
.main-card h4{
  color:white;
}

.main-card label{
  color:#cbd5e1;
}

.main-card input,
.main-card select{
  background:rgba(15,23,42,.85)!important;
  border:1px solid rgba(255,255,255,.08)!important;
  color:white!important;
  border-radius:12px!important;
}

.main-card input::placeholder{
  color:#64748b;
}

.main-card input:disabled{
  background:rgba(30,41,59,.85)!important;
  color:#94a3b8!important;
}

.main-card input:focus,
.main-card select:focus{
  border-color:#8b5cf6!important;
  box-shadow:0 0 0 3px rgba(139,92,246,.15);
}

input[type="date"]::-webkit-calendar-picker-indicator{
  filter:invert(1);
}

select option{
  background:#0f172a;
  color:white;
}

.main-card table{
  width:100%;
  border-collapse:collapse;
}

.main-card thead{
  background:linear-gradient(
    90deg,
    rgba(37,99,235,.95),
    rgba(29,78,216,.95)
  );
}

.main-card th{
  color:white!important;
}

.main-card td{
  color:#e2e8f0!important;
}

.main-card tbody tr{
  background:rgba(15,23,42,.35);
}

.main-card tbody tr:nth-child(even){
  background:rgba(30,41,59,.45);
}

.main-card tbody tr:hover{
  background:rgba(59,130,246,.12);
}

.text-gray-700{
  color:#cbd5e1!important;
}

.text-gray-600{
  color:#cbd5e1!important;
}

.text-gray-500{
  color:#94a3b8!important;
}

.border-gray-200{
  border-color:rgba(255,255,255,.12)!important;
}

.bg-orange-500{
  background:#22d3ee!important;
}

.text-orange-500{
  color:#22d3ee!important;
}

::-webkit-scrollbar{
  width:8px;
}

::-webkit-scrollbar-thumb{
  background:rgba(255,255,255,.15);
  border-radius:999px;
}
.tracking-table {
  background: rgba(15, 23, 42, 0.85) !important;
}

.tracking-table .overflow-x-auto {
  background: transparent !important;
}

.tracking-table table {
  background: transparent !important;
}

.tracking-table thead,
.tracking-table tbody,
.tracking-table tr,
.tracking-table th,
.tracking-table td {
  background-color: transparent !important;
}

.tracking-table thead tr {
  background: linear-gradient(
    90deg,
    rgba(37,99,235,.95),
    rgba(29,78,216,.95)
  ) !important;
}

.tracking-table tbody tr:nth-child(odd) {
  background: rgba(15,23,42,.45) !important;
}

.tracking-table tbody tr:nth-child(even) {
  background: rgba(30,41,59,.55) !important;
}

.tracking-table tbody tr:hover {
  background: rgba(59,130,246,.15) !important;
}

.tracking-table th {
  color: white !important;
}

.tracking-table td {
  color: #e2e8f0 !important;
}
</style>

