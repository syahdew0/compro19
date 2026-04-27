<template>
  <div class="page-shell">
    <!-- Hero -->
    <div class="page-hero">
      <div class="section-container !py-12">
        <span class="section-kicker">
          <i class="fa-solid fa-life-ring text-[#C2A56D]"></i>
          Bantuan
        </span>
        <h1 class="page-hero-title mt-4">Pusat Bantuan</h1>
        <p class="page-hero-subtitle">Temukan jawaban untuk pertanyaan Anda di sini.</p>
      </div>
    </div>

    <div class="section-container">
      <!-- Search -->
      <div class="mx-auto mb-10 max-w-2xl">
        <div class="relative">
          <input v-model="searchQuery" type="text" placeholder="Cari pertanyaan..."
                 class="surface-input !pl-12 !pr-4" />
          <i class="fa-solid fa-search absolute left-4 top-1/2 -translate-y-1/2 text-slate-400"></i>
        </div>
      </div>

      <!-- FAQ Sections -->
      <div class="mx-auto max-w-3xl space-y-4">
        <div v-for="(item, i) in filteredFAQs" :key="i"
             class="rounded-2xl border border-[#547A95]/10 bg-white/90 shadow-sm transition-all duration-300"
             :class="openIndex === i ? 'shadow-md border-[#547A95]/25' : ''">
          <button @click="toggle(i)"
                  class="flex w-full items-center justify-between px-6 py-5 text-left">
            <span class="pr-4 text-base font-semibold text-[#2C3947]">{{ item.question }}</span>
            <span class="flex h-8 w-8 flex-shrink-0 items-center justify-center rounded-full transition-all duration-300"
                  :class="openIndex === i ? 'bg-[#547A95] text-white rotate-180' : 'bg-[#E8EDF2] text-[#547A95]'">
              <i class="fa-solid fa-chevron-down text-xs"></i>
            </span>
          </button>
          <transition
            enter-active-class="transition-all duration-300 ease-out"
            enter-from-class="max-h-0 opacity-0"
            enter-to-class="max-h-96 opacity-100"
            leave-active-class="transition-all duration-200 ease-in"
            leave-from-class="max-h-96 opacity-100"
            leave-to-class="max-h-0 opacity-0">
            <div v-if="openIndex === i" class="overflow-hidden">
              <div class="px-6 pb-5 text-sm leading-relaxed text-slate-600">
                {{ item.answer }}
              </div>
            </div>
          </transition>
        </div>
      </div>

      <!-- Empty -->
      <div v-if="filteredFAQs.length === 0" class="mt-8 rounded-3xl border border-dashed border-[#547A95]/20 bg-white/60 py-16 text-center">
        <i class="fa-solid fa-search text-4xl text-[#547A95]/30"></i>
        <p class="mt-4 text-slate-500">Tidak ditemukan pertanyaan yang cocok.</p>
      </div>

      <!-- CTA -->
      <div class="mt-16 rounded-3xl bg-gradient-to-r from-[#547A95] to-[#7494AE] p-10 text-center text-white shadow-xl">
        <h2 class="text-2xl font-bold">Masih butuh bantuan?</h2>
        <p class="mt-3 text-white/80">Hubungi tim kami untuk mendapatkan bantuan lebih lanjut.</p>
        <router-link to="/contact" class="mt-6 inline-flex items-center gap-2 rounded-full bg-white px-6 py-3 font-semibold text-[#547A95] shadow-lg transition-all hover:-translate-y-0.5 hover:shadow-xl">
          <i class="fa-solid fa-envelope"></i>
          Hubungi Kami
        </router-link>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const searchQuery = ref('');
const openIndex = ref(0);

const helpFAQs = [
  { question: 'Bagaimana cara mendaftar akun?', answer: 'Klik tombol "Daftar" di halaman utama, isi formulir pendaftaran, dan verifikasi email Anda untuk mengaktifkan akun.' },
  { question: 'Bagaimana cara menghubungi customer support?', answer: 'Anda bisa menghubungi kami melalui email, telepon, atau live chat yang tersedia di halaman Kontak.' },
  { question: 'Apakah layanan ini berbayar?', answer: 'Kami menyediakan paket gratis dan berbayar. Silakan cek halaman pricing untuk detail lebih lanjut.' },
  { question: 'Bagaimana kebijakan pengembalian dana?', answer: 'Pengembalian dana dapat diajukan dalam 30 hari setelah pembelian jika layanan tidak sesuai ekspektasi.' },
  { question: 'Bagaimana cara mengubah informasi profil?', answer: 'Login ke akun Anda, masuk ke menu Settings atau Pengaturan, dan perbarui informasi yang diinginkan.' },
  { question: 'Apakah data saya aman?', answer: 'Ya, kami menggunakan enkripsi SSL dan mematuhi standar keamanan data untuk melindungi informasi Anda.' },
];

const filteredFAQs = computed(() => {
  if (!searchQuery.value.trim()) return helpFAQs;
  const q = searchQuery.value.toLowerCase();
  return helpFAQs.filter(
    f => f.question.toLowerCase().includes(q) || f.answer.toLowerCase().includes(q)
  );
});

const toggle = (index) => {
  openIndex.value = openIndex.value === index ? -1 : index;
};
</script>
