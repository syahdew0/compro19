<template>
  <footer class="relative overflow-hidden border-t border-[#547A95]/10 bg-[#2C3947] text-white/90">
    <!-- Decorative mesh -->
    <div class="pointer-events-none absolute inset-0">
      <div class="absolute left-0 top-0 h-96 w-96 rounded-full bg-[#547A95]/10 blur-3xl"></div>
      <div class="absolute bottom-0 right-0 h-80 w-80 rounded-full bg-[#C2A56D]/10 blur-3xl"></div>
    </div>

    <div class="relative mx-auto max-w-7xl px-4 py-16 sm:px-6 lg:px-10">
      <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
        <!-- Brand -->
        <div class="lg:col-span-1">
          <h3 class="text-xl font-bold text-white">
            {{ siteInfo?.site_title || 'Company Name' }}
          </h3>
          <p class="mt-3 text-sm leading-relaxed text-white/60">
            {{ siteInfo?.site_description || 'Deskripsi perusahaan Anda di sini.' }}
          </p>
          <!-- Social -->
          <div class="mt-6 flex gap-3">
            <a v-for="social in socials" :key="social.icon" :href="social.url" target="_blank"
               class="flex h-10 w-10 items-center justify-center rounded-full bg-white/10 text-white/70 transition-all hover:bg-[#547A95] hover:text-white">
              <i :class="social.icon" class="text-sm"></i>
            </a>
          </div>
        </div>

        <!-- Footer Menu -->
        <div>
          <h4 class="mb-4 text-sm font-semibold uppercase tracking-wider text-[#C2A56D]">Navigasi</h4>
          <ul class="space-y-3">
            <li v-for="item in footerMenuItems" :key="item.id">
              <router-link v-if="!isExternal(item.path)" :to="item.path"
                           class="text-sm text-white/60 transition-colors hover:text-white">
                {{ item.title }}
              </router-link>
              <a v-else :href="item.path" :target="item.target"
                 class="text-sm text-white/60 transition-colors hover:text-white">
                {{ item.title }}
              </a>
            </li>
          </ul>
        </div>

        <!-- Contact Info -->
        <div>
          <h4 class="mb-4 text-sm font-semibold uppercase tracking-wider text-[#C2A56D]">Kontak</h4>
          <ul class="space-y-3">
            <li v-if="siteInfo?.address" class="flex items-start gap-3 text-sm text-white/60">
              <i class="fa-solid fa-location-dot mt-0.5 text-[#547A95]"></i>
              <span>{{ siteInfo.address }}</span>
            </li>
            <li v-if="siteInfo?.phone" class="flex items-center gap-3 text-sm text-white/60">
              <i class="fa-solid fa-phone text-[#547A95]"></i>
              <a :href="'tel:' + siteInfo.phone" class="hover:text-white">{{ siteInfo.phone }}</a>
            </li>
            <li v-if="siteInfo?.email" class="flex items-center gap-3 text-sm text-white/60">
              <i class="fa-solid fa-envelope text-[#547A95]"></i>
              <a :href="'mailto:' + siteInfo.email" class="hover:text-white">{{ siteInfo.email }}</a>
            </li>
          </ul>
        </div>

        <!-- Quick Links -->
        <div>
          <h4 class="mb-4 text-sm font-semibold uppercase tracking-wider text-[#C2A56D]">Lainnya</h4>
          <ul class="space-y-3">
            <li><router-link to="/blog" class="text-sm text-white/60 hover:text-white">Blog</router-link></li>
            <li><router-link to="/help" class="text-sm text-white/60 hover:text-white">Bantuan</router-link></li>
            <li><router-link to="/contact" class="text-sm text-white/60 hover:text-white">Kontak</router-link></li>
          </ul>
        </div>
      </div>

      <!-- Divider & Copyright -->
      <div class="mt-12 border-t border-white/10 pt-8 text-center text-sm text-white/40">
        <p>&copy; {{ currentYear }} {{ siteInfo?.site_title || 'Company' }}. All rights reserved.</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { ref, onMounted, inject } from 'vue';
import axios from 'axios';
import API_ENDPOINTS from '@/config/api';

/* global defineProps */
defineProps({
  settings: { type: Object, default: () => ({}) },
});

const siteInfo = inject('siteInfo', {});
const footerMenuItems = ref([]);
const currentYear = new Date().getFullYear();

const socials = [
  { icon: 'fa-brands fa-facebook-f', url: '#' },
  { icon: 'fa-brands fa-instagram', url: '#' },
  { icon: 'fa-brands fa-twitter', url: '#' },
  { icon: 'fa-brands fa-youtube', url: '#' },
];

const isExternal = (path) => /^https?:\/\//i.test(path || '');

const fetchFooterMenu = async () => {
  try {
    const response = await axios.get(API_ENDPOINTS.FOOTER_MENU);
    const items = response?.data?.data || response?.data || [];
    if (items.length > 0) {
      footerMenuItems.value = items.map(item => ({
        id: item.id,
        title: item.title || item.label || item.name || 'Tanpa Judul',
        path: item.path || item.url || item.link || '/',
        target: item.target || '_self',
      }));
    }
  } catch (error) {
    console.warn('Failed to fetch footer menu', error);
  }
};

onMounted(() => {
  fetchFooterMenu();
});
</script>
