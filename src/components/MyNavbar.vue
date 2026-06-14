<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import { useRouter, useRoute } from 'vue-router';
import Swal from 'sweetalert2';

const router = useRouter();
const route = useRoute(); // Mendapatkan informasi URL halaman saat ini

// State untuk mengontrol buka/tutup dropdown
const isDropdownOpen = ref(false);

const toggleDropdown = () => {
    isDropdownOpen.value = !isDropdownOpen.value;
};

// Logika untuk menutup dropdown jika pengguna klik di luar menu
const closeDropdown = (e) => {
    if (!e.target.closest('#laporanDropdownBtn')) {
        isDropdownOpen.value = false;
    }
};

onMounted(() => {
    document.addEventListener('click', closeDropdown);
});

onUnmounted(() => {
    document.removeEventListener('click', closeDropdown);
});

// Logika Logout
const handleLogout = () => {
    Swal.fire({
        title: 'Yakin ingin logout?',
        text: 'Anda akan keluar dari sistem.',
        icon: 'warning',

        background: '#0f172a',
        color: '#ffffff',

        showCancelButton: true,

        confirmButtonText: 'Logout',
        cancelButtonText: 'Batal',

        confirmButtonColor: '#f97316',
        cancelButtonColor: '#475569',

        customClass: {
            popup: 'dark-swal-popup',
            title: 'dark-swal-title',
            htmlContainer: 'dark-swal-text'
        }
    }).then((result) => {

        if (result.isConfirmed) {

            localStorage.removeItem('namaUser');

            Swal.fire({
                title: 'Logout Berhasil',
                text: 'Anda telah keluar dari sistem.',
                icon: 'success',

                background: '#0f172a',
                color: '#ffffff',

                confirmButtonColor: '#2563eb',

                customClass: {
                    popup: 'dark-swal-popup',
                    title: 'dark-swal-title',
                    htmlContainer: 'dark-swal-text'
                }
            }).then(() => {
                router.push('/login');
            });
        }
    });
};
</script>

<template>
    <nav class="bg-[#1e3a8a] text-white px-6 py-4 flex flex-wrap justify-between items-center relative z-50 shadow-md m-0">
        <!-- Bagian Kiri: Logo -->
        <div class="flex items-center gap-4">
            <router-link to="/dashboard" class="flex items-center gap-3 no-underline">
                <div class="bg-white p-1 rounded-lg shadow-sm">
    <img src="../assets/img/ut.png" alt="Logo UT" class="w-8 h-8 object-contain" />
</div>
                <span class="font-bold text-xl tracking-wide hidden sm:block text-white hover:text-orange-300 transition-colors">SITTA-UT</span>
            </router-link>
        </div>
        
        <!-- Bagian Kanan: Menu + Logout dikelompokkan -->
        <div class="flex items-center gap-8">
            
            <!-- ========================================== -->
            <!-- TAMPILAN MENU KHUSUS HALAMAN DASHBOARD -->
            <!-- ========================================== -->
            <ul v-if="route.path === '/dashboard' || route.path === '/'" class="hidden md:flex space-x-8 items-center font-medium text-sm m-0 p-0 list-none">
                <li>
                    <router-link to="/monitoring" class="text-white hover:text-orange-300 transition-colors border-b-2 border-transparent hover:border-orange-500 pb-1 no-underline">Monitoring Progress DO</router-link>
                </li>
                <li>
                    <router-link to="/rekap" class="text-white hover:text-orange-300 transition-colors border-b-2 border-transparent hover:border-orange-500 pb-1 no-underline">Rekap Bahan Ajar</router-link>
                </li>
                <li>
                    <router-link to="/histori" class="text-white hover:text-orange-300 transition-colors border-b-2 border-transparent hover:border-orange-500 pb-1 no-underline">Histori Transaksi</router-link>
                </li>
            </ul>

            <!-- ========================================== -->
            <!-- TAMPILAN MENU UNTUK HALAMAN SELAIN DASHBOARD -->
            <!-- ========================================== -->
            <ul v-else class="hidden md:flex space-x-8 items-center font-medium text-sm m-0 p-0 list-none">
                
                <!-- Menu Informasi Bahan Ajar -->
                <li>
                    <router-link to="/stock" 
                        class="transition-colors border-b-2 pb-1 no-underline hover:text-orange-300 hover:border-orange-500"
                        :class="route.path === '/stock' ? 'text-orange-300 border-orange-500' : 'text-white border-transparent'">
                        Informasi Bahan Ajar
                    </router-link>
                </li>
                
                <!-- Menu Tracking Pengiriman -->
                <li>
                    <router-link to="/tracking" 
                        class="transition-colors border-b-2 pb-1 no-underline hover:text-orange-300 hover:border-orange-500"
                        :class="route.path === '/tracking' ? 'text-orange-300 border-orange-500' : 'text-white border-transparent'">
                        Tracking Pengiriman
                    </router-link>
                </li>
                
                <!-- Menu Dropdown Laporan -->
                <li class="relative pb-2 pt-2" id="laporanDropdownBtn" @click="toggleDropdown">
                    <div class="flex items-center gap-1 cursor-pointer transition-colors border-b-2 pb-1 hover:text-orange-300 hover:border-orange-500"
                         :class="(route.path === '/monitoring' || route.path === '/rekap') ? 'text-orange-300 border-orange-500' : 'text-white border-transparent'">
                        <span>Laporan</span>
                        <i class="fa-solid fa-caret-down"></i>
                    </div>
                    
                    <div v-show="isDropdownOpen" class="absolute left-0 mt-2 w-56 bg-white rounded-lg shadow-xl overflow-hidden border border-gray-100 z-50 origin-top transition-transform">
                        <router-link to="/monitoring" class="block px-4 py-3 text-sm text-gray-700 hover:bg-orange-50 hover:text-orange-600 transition-colors border-b border-gray-50 no-underline">Monitoring Progress DO</router-link>
                        <router-link to="/rekap" class="block px-4 py-3 text-sm text-gray-700 hover:bg-orange-50 hover:text-orange-600 transition-colors no-underline">Rekap Bahan Ajar</router-link>
                    </div>
                </li>
                
                <!-- Menu Histori Transaksi -->
                <li>
                    <router-link to="/histori" 
                        class="transition-colors border-b-2 pb-1 no-underline hover:text-orange-300 hover:border-orange-500"
                        :class="route.path === '/histori' ? 'text-orange-300 border-orange-500' : 'text-white border-transparent'">
                        Histori Transaksi
                    </router-link>
                </li>

            </ul>

            <!-- Tombol Logout -->
            <button @click="handleLogout" class="bg-orange-500 hover:bg-orange-600 text-white font-bold py-2 px-5 rounded-lg shadow transition-colors flex items-center gap-2 text-sm cursor-pointer border-none m-0">
                <i class="fa-solid fa-right-from-bracket"></i> Logout
            </button>
        </div>
    </nav>
</template>

<style scoped>
/* Transisi halus ketika dropdown muncul */
.origin-top {
    animation: slideDown 0.2s ease-out;
}

@keyframes slideDown {
    from {
        opacity: 0;
        transform: translateY(10px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}
:deep(.dark-swal-popup) {
    background: linear-gradient(
        135deg,
        rgba(15,23,42,0.98),
        rgba(30,58,138,0.75)
    ) !important;

    border: 1px solid rgba(255,255,255,0.08) !important;

    border-radius: 24px !important;

    backdrop-filter: blur(20px);

    box-shadow:
        0 10px 40px rgba(0,0,0,0.5),
        inset 0 1px 0 rgba(255,255,255,0.05);
}

:deep(.dark-swal-title) {
    color: #ffffff !important;
}

:deep(.dark-swal-text) {
    color: #cbd5e1 !important;
}

:deep(.swal2-icon.swal2-warning) {
    border-color: #f59e0b !important;
    color: #f59e0b !important;
}

:deep(.swal2-icon.swal2-success) {
    border-color: #22c55e !important;
    color: #22c55e !important;
}
</style>