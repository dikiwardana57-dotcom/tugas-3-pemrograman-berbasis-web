<script setup>
import { ref, onMounted } from "vue";
import MyNavbar from "../components/MyNavbar.vue";

const formattedGreeting = ref("");

onMounted(() => {
  const namaUser = localStorage.getItem("namaUser") || "Admin SITTA";

  const hours = new Date().getHours();

  let message =
    hours < 11
      ? "Selamat Pagi"
      : hours < 15
      ? "Selamat Siang"
      : hours < 19
      ? "Selamat Sore"
      : "Selamat Malam";

  formattedGreeting.value = `
    ${message},
    <span class="text-cyan-400">${namaUser}</span>
    <br>
    <span class="text-xl font-normal text-slate-300">
      Selamat datang di Dashboard SITTA-UT
    </span>
  `;
});
</script>

<template>
  <div
    class="min-h-screen bg-gradient-to-br from-slate-950 via-slate-900 to-indigo-950 overflow-hidden relative"
  >
    <MyNavbar />

```
<!-- Background Effects -->
<div
  class="absolute w-96 h-96 bg-purple-600/20 rounded-full blur-3xl top-10 left-10"
></div>

<div
  class="absolute w-96 h-96 bg-cyan-500/20 rounded-full blur-3xl bottom-10 right-10"
></div>

<main class="relative z-10 max-w-7xl mx-auto px-6 py-10">

  <!-- Welcome Card -->
  <div
    class="backdrop-blur-xl bg-white/10 border border-white/20 rounded-3xl shadow-2xl p-8 mb-8"
  >
    <h1
      class="text-3xl font-bold text-white leading-relaxed"
      v-html="formattedGreeting"
    ></h1>

    
  </div>

  

  <!-- Menu Utama -->
  <div class="grid md:grid-cols-3 gap-6">

    <router-link
      to="/stock"
      class="menu-card group"
    >
      <div
        class="icon-box bg-cyan-500/20 text-cyan-400"
      >
        <i class="fa-solid fa-book"></i>
      </div>

      <h3>
        Informasi Bahan Ajar
      </h3>

      <p>
        Kelola stok dan informasi bahan ajar.
      </p>
    </router-link>

    <router-link
      to="/tracking"
      class="menu-card group"
    >
      <div
        class="icon-box bg-purple-500/20 text-purple-400"
      >
        <i class="fa-solid fa-truck-fast"></i>
      </div>

      <h3>
        Tracking Pengiriman
      </h3>

      <p>
        Pantau status pengiriman bahan ajar.
      </p>
    </router-link>

    <div
      class="menu-card cursor-pointer group"
    >
      <div
        class="icon-box bg-emerald-500/20 text-emerald-400"
      >
        <i class="fa-solid fa-chart-line"></i>
      </div>

      <h3>
        Laporan & Histori
      </h3>

      <p>
        Lihat histori dan laporan aktivitas.
      </p>
    </div>

  </div>
</main>
```

  </div>
</template>

<style scoped>
.menu-card {
  display: block;
  text-decoration: none;
  padding: 28px;
  border-radius: 24px;
  backdrop-filter: blur(20px);
  background: rgba(255,255,255,0.08);
  border: 1px solid rgba(255,255,255,0.15);
  transition: all 0.3s ease;
}

.menu-card:hover {
  transform: translateY(-8px);
  background: rgba(255,255,255,0.12);
  box-shadow: 0 20px 40px rgba(0,0,0,0.3);
}

.menu-card h3 {
  color: white;
  font-size: 1.25rem;
  font-weight: 700;
  margin-top: 18px;
}

.menu-card p {
  color: #94a3b8;
  margin-top: 8px;
}

.icon-box {
  width: 65px;
  height: 65px;
  border-radius: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.4rem;
}
</style>
