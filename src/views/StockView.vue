<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-950 via-slate-900 to-indigo-950 overflow-hidden relative">
    <MyNavbar />

    <!-- Background Effects -->
    <div class="absolute w-96 h-96 bg-purple-600/20 rounded-full blur-3xl top-10 left-10 pointer-events-none"></div>
    <div class="absolute w-96 h-96 bg-cyan-500/20 rounded-full blur-3xl bottom-10 right-10 pointer-events-none"></div>

    <main class="relative z-10 max-w-7xl mx-auto px-6 py-10">
      <div class="main-card rounded-3xl shadow-2xl p-6 md:p-8 flex flex-col gap-6">

        <!-- Header & Filter -->
        <div class="flex flex-col lg:flex-row justify-between items-start lg:items-center gap-4">
          <h2 class="text-2xl font-bold text-white flex items-center gap-3">
            <i class="fa-solid fa-layer-group text-cyan-400"></i>
            Informasi Stok Bahan Ajar
          </h2>

          <div class="filter-bar flex flex-wrap items-center gap-2 rounded-2xl p-2.5">
            <span class="text-xs font-semibold text-slate-400 pl-1 flex items-center gap-1.5">
              <i class="fa-solid fa-filter text-cyan-400"></i> Filter:
            </span>

            <select v-model="selectedUpbjj" class="select-dark text-xs rounded-xl px-3 py-2 outline-none cursor-pointer">
              <option value="">Semua UPBJJ</option>
              <option v-for="(u, i) in upbjjList" :key="i">{{ u }}</option>
            </select>

            <select v-model="selectedKategori" :disabled="!selectedUpbjj"
              class="select-dark text-xs rounded-xl px-3 py-2 outline-none cursor-pointer"
              :class="!selectedUpbjj ? 'opacity-40 cursor-not-allowed' : ''">
              <option value="">Semua Kategori</option>
              <option v-for="(k, i) in kategoriListFiltered" :key="i">{{ k }}</option>
            </select>

            <select v-model="sortBy" class="select-dark text-xs rounded-xl px-3 py-2 outline-none cursor-pointer">
              <option value="">Urutkan berdasarkan</option>
              <option value="judul">Judul</option>
              <option value="qty">Jumlah</option>
              <option value="harga">Harga</option>
            </select>

            <button @click="resetFilter" title="Reset Filter" class="btn-reset w-8 h-8 rounded-xl flex items-center justify-center transition-all cursor-pointer">
              <i class="fa-solid fa-arrows-rotate"></i>
            </button>
          </div>
        </div>

        <!-- Checkbox & Tambah -->
        <div class="flex flex-col sm:flex-row justify-between items-center gap-4">
          <label class="flex items-center gap-2 cursor-pointer">
            <input type="checkbox" v-model="isSafety" class="w-4 h-4 rounded cursor-pointer accent-red-500">
            <span class="text-sm font-semibold text-red-400 flex items-center gap-1.5">
              <i class="fa-solid fa-triangle-exclamation"></i>
              Tampilkan stok menipis / kosong
            </span>
          </label>

          <button @click="openAddModal"
            class="bg-gradient-to-r from-purple-600 to-cyan-500 hover:scale-105 text-white text-sm font-bold py-2.5 px-6 rounded-xl shadow-lg transition-all border-none flex items-center gap-2 cursor-pointer w-full sm:w-auto justify-center">
            <i class="fa-solid fa-plus"></i>
            Tambah Bahan Ajar
          </button>
        </div>

        <!-- Tabel -->
        <div class="tbl-wrapper overflow-x-auto rounded-2xl">
          <table class="w-full text-xs text-left" style="min-width: 800px; border-collapse: collapse;">
            <thead>
              <tr class="tbl-head">
                <th class="tbl-th">Kode</th>
                <th class="tbl-th">Judul</th>
                <th class="tbl-th">Kategori</th>
                <th class="tbl-th">UPBJJ</th>
                <th class="tbl-th">Lokasi Rak</th>
                <th class="tbl-th">Harga</th>
                <th class="tbl-th text-center">Jumlah</th>
                <th class="tbl-th text-center">Status</th>
                <th class="tbl-th">Catatan</th>
                <th class="tbl-th text-center">Aksi</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in filteredData" :key="item.kode" class="tbl-row">
                <td class="tbl-td font-mono font-semibold text-purple-400" style="font-size:11px;">{{ item.kode }}</td>
                <td class="tbl-td font-medium text-slate-200">{{ item.judul }}</td>
                <td class="tbl-td">
                  <span class="badge-kat px-2.5 py-1 rounded-full font-semibold" style="font-size:11px;">{{ item.kategori }}</span>
                </td>
                <td class="tbl-td text-slate-300">{{ item.upbjj }}</td>
                <td class="tbl-td text-slate-400">
                  <span class="flex items-center gap-1">
                    <i class="fa-solid fa-location-dot text-slate-500"></i> {{ item.lokasiRak }}
                  </span>
                </td>
                <td class="tbl-td font-semibold text-indigo-300 whitespace-nowrap">
                  Rp {{ item.harga.toLocaleString('id-ID') }}
                </td>
                <td class="tbl-td text-center font-bold text-base"
                  :class="(item.qty <= item.safety || item.qty === 0) ? 'text-red-400' : 'text-slate-200'">
                  {{ item.qty }}
                </td>
                <td class="tbl-td text-center">
                  <span :class="statusKelas(item)" class="px-3 py-1 rounded-full font-bold whitespace-nowrap inline-block" style="font-size:11px;">
                    {{ statusText(item) }}
                  </span>
                </td>
                <td v-html="item.catatanHTML" class="tbl-td text-slate-500 max-w-[130px]" style="font-size:11px;"></td>
                <td class="tbl-td">
                  <div class="flex items-center justify-center gap-1.5">
                    <button @click="editItem(item)" title="Edit" class="btn-edit w-8 h-8 rounded-lg flex items-center justify-center transition-all cursor-pointer">
                      <i class="fa-solid fa-pencil" style="font-size:11px;"></i>
                    </button>
                    <button @click="deleteItem(item)" title="Hapus" class="btn-del w-8 h-8 rounded-lg flex items-center justify-center transition-all cursor-pointer">
                      <i class="fa-solid fa-trash-can" style="font-size:11px;"></i>
                    </button>
                  </div>
                </td>
              </tr>

              <tr v-if="filteredData.length === 0">
                <td colspan="10" class="text-center py-10 text-slate-500 italic">
                  <i class="fa-solid fa-box-open text-2xl mb-2 block text-slate-600"></i>
                  Data bahan ajar tidak ditemukan sesuai filter.
                </td>
              </tr>
            </tbody>
          </table>
        </div>

      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";
import Swal from "sweetalert2";
import MyNavbar from '../components/MyNavbar.vue';
import stockData from "../json/dataBahanAjar.json";

const upbjjList = ref(stockData.upbjjList);
const kategoriList = ref(stockData.kategoriList);
const stok = ref([...stockData.stok]);

const selectedUpbjj = ref("");
const selectedKategori = ref("");
const isSafety = ref(false);
const sortBy = ref("");

const kategoriListFiltered = computed(() => {
  if (!selectedUpbjj.value) return [];
  const filtered = stok.value
    .filter((i) => i.upbjj === selectedUpbjj.value)
    .map((i) => i.kategori);
  return [...new Set(filtered)];
});

const filteredData = computed(() => {
  let data = [...stok.value];
  if (selectedUpbjj.value) data = data.filter((i) => i.upbjj === selectedUpbjj.value);
  if (selectedKategori.value) data = data.filter((i) => i.kategori === selectedKategori.value);
  if (isSafety.value) data = data.filter((i) => i.qty <= i.safety || i.qty === 0);
  if (sortBy.value === "judul") data.sort((a, b) => a.judul.localeCompare(b.judul));
  else if (sortBy.value === "qty") data.sort((a, b) => a.qty - b.qty);
  else if (sortBy.value === "harga") data.sort((a, b) => a.harga - b.harga);
  return data;
});

const resetFilter = () => {
  selectedUpbjj.value = "";
  selectedKategori.value = "";
  isSafety.value = false;
  sortBy.value = "";
};

const statusText = (item) => {
  if (item.qty === 0) return "Kosong";
  if (item.qty < item.safety) return "Menipis";
  return "Aman";
};

const statusKelas = (item) => {
  if (item.qty === 0) return "badge-kosong";
  if (item.qty < item.safety) return "badge-menipis";
  return "badge-aman";
};

const openAddModal = async () => {
  const upbjjOptions = upbjjList.value.map((u) => `<option value="${u}">${u}</option>`).join("");
  const kategoriOptions = kategoriList.value.map((k) => `<option value="${k}">${k}</option>`).join("");
  const lokasiRakList = ['R1-A1','R1-A2','R1-B1','R1-B2','R1-C1','R1-C2','R2-A1','R2-A2','R2-B1','R2-B2','R2-C1','R2-C2','R3-A1','R3-A2','R3-B1','R3-B2','R3-C1','R3-C2','R4-A1','R4-A2','R4-B1','R4-B2'];
  const lokasiRakOptions = lokasiRakList.map((r) => `<option value="${r}">${r}</option>`).join("");

  const { value: formValues } = await Swal.fire({
    title: "Tambah Bahan Ajar",
    width: 600,
    html: `
      <input id="kode" class="swal2-input" placeholder="Kode">
      <input id="judul" class="swal2-input" placeholder="Judul">
      <select id="kategori" class="swal2-select"><option value="">Pilih Kategori</option>${kategoriOptions}</select>
      <select id="upbjj" class="swal2-select"><option value="">Pilih UPBJJ</option>${upbjjOptions}</select>
      <select id="lokasiRak" class="swal2-select"><option value="">Pilih Lokasi Rak</option>${lokasiRakOptions}</select>
      <input id="harga" class="swal2-input" type="text" placeholder="Harga">
      <input id="qty" class="swal2-input" type="number" placeholder="Jumlah">
      <div style="text-align:left;font-size:13px;color:#666;margin:15px 0 8px 5px;font-weight:600;">Catatan (Opsional):</div>
      <div id="catatanHTML" class="swal2-textarea" contenteditable="true" style="min-height:100px;text-align:left;padding:10px;font-size:14px;overflow-y:auto;cursor:text;margin-top:0;"></div>
    `,
    didOpen: () => {
      document.getElementById('harga').addEventListener('input', function() {
        let value = this.value.replace(/[^0-9]/g, '');
        this.value = value ? parseInt(value, 10).toLocaleString('id-ID') : '';
      });
    },
    showCancelButton: true,
    confirmButtonText: "Simpan",
    cancelButtonText: "Batal",
    preConfirm: () => ({
      kode: document.getElementById("kode").value.trim(),
      judul: document.getElementById("judul").value.trim(),
      kategori: document.getElementById("kategori").value,
      upbjj: document.getElementById("upbjj").value,
      lokasiRak: document.getElementById("lokasiRak").value,
      harga: Number(document.getElementById("harga").value.replace(/\./g, '')),
      qty: Number(document.getElementById("qty").value),
      catatanHTML: document.getElementById("catatanHTML").innerHTML.trim(),
      safety: 10,
    }),
  });

  if (formValues) {
    if (!formValues.kode || !formValues.judul) {
      Swal.fire("Gagal", "Semua field wajib diisi!", "error"); return;
    }
    if (stok.value.some((i) => i.kode === formValues.kode)) {
      Swal.fire("Gagal", "Kode sudah terdaftar!", "error"); return;
    }
    stok.value.push(formValues);
    Swal.fire("Berhasil", "Data bahan ajar ditambahkan!", "success");
  }
};

const editItem = async (item) => {
  const upbjjOptions = upbjjList.value.map((u) => `<option value="${u}" ${u === item.upbjj ? "selected" : ""}>${u}</option>`).join("");
  const kategoriOptions = kategoriList.value.map((k) => `<option value="${k}" ${k === item.kategori ? "selected" : ""}>${k}</option>`).join("");
  const lokasiRakList = ['R1-A1','R1-A2','R1-B1','R1-B2','R1-C1','R1-C2','R2-A1','R2-A2','R2-B1','R2-B2','R2-C1','R2-C2','R3-A1','R3-A2','R3-B1','R3-B2','R3-C1','R3-C2','R4-A1','R4-A2','R4-B1','R4-B2'];
  if (item.lokasiRak && !lokasiRakList.includes(item.lokasiRak)) lokasiRakList.push(item.lokasiRak);
  const lokasiRakOptions = lokasiRakList.map((r) => `<option value="${r}" ${r === item.lokasiRak ? "selected" : ""}>${r}</option>`).join("");

  const { value: formValues } = await Swal.fire({
    title: "Edit Data Bahan Ajar",
    width: 600,
    html: `
      <input id="judul" class="swal2-input" value="${item.judul}">
      <select id="kategori" class="swal2-select">${kategoriOptions}</select>
      <select id="upbjj" class="swal2-select">${upbjjOptions}</select>
      <select id="lokasiRak" class="swal2-select">${lokasiRakOptions}</select>
      <input id="harga" class="swal2-input" type="text" value="${item.harga ? item.harga.toLocaleString('id-ID') : ''}">
      <input id="qty" class="swal2-input" type="number" value="${item.qty}">
      <div style="text-align:left;font-size:13px;color:#666;margin:15px 0 8px 5px;font-weight:600;">Catatan:</div>
      <div id="catatanHTML" class="swal2-textarea" contenteditable="true" style="min-height:100px;text-align:left;padding:10px;font-size:14px;overflow-y:auto;cursor:text;margin-top:0;">${item.catatanHTML || ""}</div>
    `,
    didOpen: () => {
      document.getElementById('harga').addEventListener('input', function() {
        let value = this.value.replace(/[^0-9]/g, '');
        this.value = value ? parseInt(value, 10).toLocaleString('id-ID') : '';
      });
    },
    showCancelButton: true,
    confirmButtonText: "Simpan Perubahan",
    cancelButtonText: "Batal",
    preConfirm: () => ({
      judul: document.getElementById("judul").value.trim(),
      kategori: document.getElementById("kategori").value,
      upbjj: document.getElementById("upbjj").value,
      lokasiRak: document.getElementById("lokasiRak").value,
      harga: Number(document.getElementById("harga").value.replace(/\./g, '')),
      qty: Number(document.getElementById("qty").value),
      catatanHTML: document.getElementById("catatanHTML").innerHTML.trim(),
    }),
  });

  if (formValues) {
    Object.assign(item, formValues);
    Swal.fire("Berhasil", "Data diperbarui!", "success");
  }
};

const deleteItem = (item) => {
  Swal.fire({
    title: "Hapus?",
    text: `Data ${item.judul} akan dihapus!`,
    icon: "warning",
    showCancelButton: true,
    confirmButtonText: "Ya, hapus!",
    cancelButtonText: "Batal",
  }).then((result) => {
    if (result.isConfirmed) {
      stok.value = stok.value.filter((i) => i.kode !== item.kode);
      Swal.fire("Terhapus!", "Data telah dihapus.", "success");
    }
  });
};
</script>

<style scoped>
/* Container utama */
.main-card {
  backdrop-filter: blur(20px);
  background: rgba(255, 255, 255, 0.07);
  border: 1px solid rgba(255, 255, 255, 0.12);
}

/* Filter bar */
.filter-bar {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.10);
}

/* Select dropdown */
.select-dark {
  background: rgba(15, 23, 42, 0.7);
  border: 1px solid rgba(255, 255, 255, 0.15);
  color: #e2e8f0;
}

/* Tombol reset */
.btn-reset {
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.15);
  color: #94a3b8;
}
.btn-reset:hover {
  background: rgba(255, 255, 255, 0.15);
  color: #22d3ee;
}


/* TABLE DARK GLASS */

.tbl-wrapper {
  overflow: hidden;
  border-radius: 20px;
  border: 1px solid rgba(255,255,255,0.12);
  background: rgba(15,23,42,0.45);
  backdrop-filter: blur(20px);
}

.tbl-wrapper table {
  width: 100%;
  background: transparent !important;
}

.tbl-head {
  background: rgba(37, 99, 235, 0.75);
  backdrop-filter: blur(12px);
}

.tbl-th {
  padding: 15px;
  color: #cbd5e1;
  font-weight: 700;
  border-bottom: 1px solid rgba(255,255,255,0.1);
  white-space: nowrap;
}

tbody {
  background: transparent !important;
}

.tbl-row {
  background: transparent !important;
}

.tbl-row:nth-child(even) {
  background: rgba(255,255,255,0.02) !important;
}

.tbl-td {
  padding: 14px;
  color: #e2e8f0;
  border-bottom: 1px solid rgba(255,255,255,0.05);
  background: transparent !important;
}

.tbl-row:hover {
  background: rgba(255,255,255,0.05) !important;
}

.tbl-row:hover .tbl-td {
  background: transparent !important;
}

.tbl-row:last-child .tbl-td {
  border-bottom: none;
}

/* Badge kategori */
.badge-kat {
  background: rgba(255, 255, 255, 0.10);
  border: 1px solid rgba(255, 255, 255, 0.18);
  color: #cbd5e1;
}

/* Badge status */
.badge-aman {
  background: rgba(16, 185, 129, 0.15);
  border: 1px solid rgba(16, 185, 129, 0.30);
  color: #34d399;
}
.badge-menipis {
  background: rgba(251, 191, 36, 0.15);
  border: 1px solid rgba(251, 191, 36, 0.30);
  color: #fbbf24;
}
.badge-kosong {
  background: rgba(239, 68, 68, 0.15);
  border: 1px solid rgba(239, 68, 68, 0.30);
  color: #f87171;
}

/* Tombol aksi */
.btn-edit {
  background: rgba(251, 191, 36, 0.15);
  border: 1px solid rgba(251, 191, 36, 0.30);
  color: #fbbf24;
}
.btn-edit:hover {
  background: rgba(251, 191, 36, 0.25);
}
.btn-del {
  background: rgba(239, 68, 68, 0.15);
  border: 1px solid rgba(239, 68, 68, 0.30);
  color: #f87171;
}
.btn-del:hover {
  background: rgba(239, 68, 68, 0.25);
}

/* Animasi tabel */
table {
  animation: fadeIn 0.5s ease-in-out;
}
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to   { opacity: 1; transform: translateY(0); }
}
</style>