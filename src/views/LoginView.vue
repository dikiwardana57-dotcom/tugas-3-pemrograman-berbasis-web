<template>
  <div
    class="min-h-screen flex items-center justify-center bg-gradient-to-br from-slate-950 via-slate-900 to-indigo-950 overflow-hidden relative px-4"
  >
    <!-- Background Blur -->
    <div
      class="absolute w-96 h-96 bg-purple-600/20 rounded-full blur-3xl top-10 left-10"
    ></div>

    <div
      class="absolute w-96 h-96 bg-cyan-500/20 rounded-full blur-3xl bottom-10 right-10"
    ></div>

    <div
      class="absolute w-72 h-72 bg-fuchsia-500/10 rounded-full blur-3xl top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2"
    ></div>

    <!-- Login Card -->
    <div
      class="relative z-10 w-full max-w-md backdrop-blur-xl bg-white/10 border border-white/20 rounded-3xl shadow-2xl p-8 floating-card"
    >
      <!-- Logo -->
      <div class="text-center mb-8">
       <div class="w-20 h-20 mx-auto">
  <img
    src="../assets/img/ut.png"
    alt="Logo UT"
    class="w-full h-full object-contain rounded-2xl"
  />
</div>

        <h1 class="text-4xl font-bold text-white mt-5">SITTA-UT</h1>

        <p class="text-slate-300 text-sm mt-2">
          Sistem Informasi Tracking & Bahan Ajar
        </p>
      </div>

      <!-- Form -->
      <form @submit.prevent="handleLogin" class="space-y-5">
        <!-- Email -->
        <div>
          <label
            for="email"
            class="block text-sm font-semibold text-slate-300 mb-2"
          >
            Email Akses
          </label>

          <div class="relative">
            <i
              class="fa-solid fa-envelope absolute left-4 top-1/2 -translate-y-1/2 text-cyan-400"
            ></i>

            <input
              id="email"
              type="email"
              v-model="email"
              placeholder="admin@ut.ac.id"
              required
              class="w-full pl-11 pr-4 py-3 rounded-xl bg-slate-800/50 border border-slate-600 text-white placeholder-slate-400 focus:outline-none focus:ring-2 focus:ring-cyan-400 focus:border-cyan-400 transition"
            />
          </div>
        </div>

        <!-- Password -->
        <div>
          <label
            for="password"
            class="block text-sm font-semibold text-slate-300 mb-2"
          >
            Kata Sandi
          </label>

          <div class="relative">
            <i
              class="fa-solid fa-lock absolute left-4 top-1/2 -translate-y-1/2 text-cyan-400"
            ></i>

            <input
              :type="showPassword ? 'text' : 'password'"
              id="password"
              v-model="password"
              placeholder="Masukkan password"
              required
              class="w-full pl-11 pr-12 py-3 rounded-xl bg-slate-800/50 border border-slate-600 text-white placeholder-slate-400 focus:outline-none focus:ring-2 focus:ring-cyan-400 focus:border-cyan-400 transition"
            />

            <button
              type="button"
              @click="showPassword = !showPassword"
              class="absolute right-4 top-1/2 -translate-y-1/2 text-slate-400 hover:text-cyan-400 transition"
            >
              <i
                :class="
                  showPassword
                    ? 'fa-solid fa-eye-slash'
                    : 'fa-solid fa-eye'
                "
              ></i>
            </button>
          </div>

          <div class="flex justify-end mt-2">
            <a
              href="#"
              @click.prevent="showForgotPassword"
              class="text-xs text-cyan-400 hover:text-cyan-300 transition"
            >
              Lupa Password?
            </a>
          </div>
        </div>

        <!-- Button Login -->
        <button
          type="submit"
          class="w-full py-3.5 rounded-xl bg-gradient-to-r from-purple-600 to-cyan-500 text-white font-bold shadow-lg shadow-cyan-500/20 hover:scale-105 transition duration-300"
        >
          <i class="fa-solid fa-right-to-bracket mr-2"></i>
            Login
        </button>
      </form>

      <!-- Divider -->
      <div class="relative my-8">
        <div class="border-t border-slate-600"></div>
      </div>

      <!-- Register -->
      <div class="text-center">
        <p class="text-slate-400 text-sm">
          Belum memiliki akses?

          <a
            href="#"
            @click.prevent="showRegister"
            class="text-cyan-400 font-bold hover:text-cyan-300 ml-1"
          >
            Buat Akun Baru
          </a>
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";
import Swal from "sweetalert2";
import usersData from "../json/users.json";

const router = useRouter();

const email = ref("");
const password = ref("");
const showPassword = ref(false);

const handleLogin = () => {
  const user = usersData.users.find(
    (u) =>
      u.email === email.value &&
      u.password === password.value
  );

  if (user) {
    localStorage.setItem("namaUser", user.nama);

    Swal.fire({
      title: "Login Berhasil!",
      text: `Selamat datang, ${user.nama}`,
      icon: "success",
      confirmButtonColor: "#06b6d4",
      background: "#0f172a",
      color: "#ffffff",
    }).then(() => {
      router.push("/dashboard");
    });
  } else {
    Swal.fire({
      title: "Login Gagal!",
      text: "Email atau password salah.",
      icon: "error",
      confirmButtonColor: "#ef4444",
      background: "#0f172a",
      color: "#ffffff",
    });
  }
};

const showForgotPassword = () => {
  Swal.fire({
    title: "Lupa Password?",
    text: "Silakan hubungi admin UT untuk reset password.",
    icon: "info",
    confirmButtonColor: "#06b6d4",
    background: "#0f172a",
    color: "#ffffff",
  });
};

const showRegister = () => {
  Swal.fire({
    title: "Buat Akun Baru",
    text: "Silakan kunjungi portal MyUT untuk membuat akun baru.",
    icon: "question",
    confirmButtonColor: "#8b5cf6",
    background: "#0f172a",
    color: "#ffffff",
  });
};
</script>

<style scoped>
</style>