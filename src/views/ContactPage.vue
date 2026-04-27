<template>
  <div class="page-shell">
    <!-- Hero -->
    <div class="page-hero">
      <div class="section-container !py-12">
        <span class="section-kicker">
          <i class="fa-solid fa-envelope text-[#C2A56D]"></i>
          Kontak
        </span>
        <h1 class="page-hero-title mt-4">Hubungi Kami</h1>
        <p class="page-hero-subtitle">Kami siap membantu Anda. Kirim pesan atau hubungi langsung.</p>
      </div>
    </div>

    <div class="section-container">
      <div class="grid gap-8 lg:grid-cols-2">
        <!-- Contact Info -->
        <div class="space-y-6">
          <div class="page-panel">
            <h2 class="text-xl font-bold text-[#2C3947]">Informasi Kontak</h2>
            <div class="mt-6 space-y-5">
              <div v-if="siteInfo?.address" class="flex items-start gap-4">
                <div class="icon-orb"><i class="fa-solid fa-location-dot"></i></div>
                <div>
                  <div class="text-sm font-semibold text-[#2C3947]">Alamat</div>
                  <div class="mt-1 text-sm text-slate-500">{{ siteInfo.address }}</div>
                </div>
              </div>
              <div v-if="siteInfo?.phone" class="flex items-start gap-4">
                <div class="icon-orb"><i class="fa-solid fa-phone"></i></div>
                <div>
                  <div class="text-sm font-semibold text-[#2C3947]">Telepon</div>
                  <a :href="'tel:' + siteInfo.phone" class="mt-1 text-sm text-slate-500 hover:text-[#547A95]">
                    {{ siteInfo.phone }}
                  </a>
                </div>
              </div>
              <div v-if="siteInfo?.email" class="flex items-start gap-4">
                <div class="icon-orb"><i class="fa-solid fa-envelope"></i></div>
                <div>
                  <div class="text-sm font-semibold text-[#2C3947]">Email</div>
                  <a :href="'mailto:' + siteInfo.email" class="mt-1 text-sm text-slate-500 hover:text-[#547A95]">
                    {{ siteInfo.email }}
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- Map placeholder -->
          <div class="overflow-hidden rounded-3xl border border-[#547A95]/10 bg-[#E8EDF2] shadow-lg">
            <div class="flex h-60 items-center justify-center">
              <div class="text-center">
                <i class="fa-solid fa-map-location-dot text-4xl text-[#547A95]/30"></i>
                <p class="mt-3 text-sm text-slate-400">Peta Lokasi</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Contact Form -->
        <div class="page-panel">
          <h2 class="text-xl font-bold text-[#2C3947]">Kirim Pesan</h2>
          <p class="mt-2 text-sm text-slate-500">Isi formulir di bawah ini dan kami akan membalas secepatnya.</p>

          <form @submit.prevent class="mt-6 space-y-4">
            <div class="grid gap-4 sm:grid-cols-2">
              <input type="text" placeholder="Nama Depan" class="surface-input" />
              <input type="text" placeholder="Nama Belakang" class="surface-input" />
            </div>
            <input type="email" placeholder="Alamat Email" class="surface-input" />
            <input type="tel" placeholder="No. Telepon" class="surface-input" />
            <select class="surface-select">
              <option value="" disabled selected>Pilih Subjek</option>
              <option>Pertanyaan Umum</option>
              <option>Kerjasama</option>
              <option>Dukungan Teknis</option>
              <option>Lainnya</option>
            </select>
            <textarea placeholder="Tulis pesan Anda..." rows="5" class="surface-input resize-none"></textarea>
            <button type="submit" class="btn-primary w-full justify-center">
              <i class="fa-solid fa-paper-plane"></i>
              Kirim Pesan
            </button>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { inject } from 'vue';

const siteInfo = inject('siteInfo', {});
</script>
