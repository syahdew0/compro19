<template>
  <nav class="fixed top-0 left-0 right-0 z-50 transition-all duration-300"
       :class="scrolled ? 'bg-white/95 backdrop-blur-md shadow-lg shadow-[#2C3947]/5 border-b border-[#547A95]/10' : 'bg-transparent'">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-10">
      <div class="flex h-16 items-center justify-between md:h-20">
        <!-- Logo -->
        <router-link to="/" class="flex items-center gap-3">
          <img v-if="logo && !logoError" :src="logo" alt="Logo" class="h-8 w-auto md:h-10"
               @error="logoError = true" />
          <span v-else class="text-xl font-bold text-[#2C3947]">
            {{ props.settings?.site_title || 'Company' }}
          </span>
        </router-link>

        <!-- Desktop Menu -->
        <div class="hidden items-center gap-1 md:flex">
          <template v-for="item in menus" :key="item.id">
            <a v-if="isExternal(item.path)"
               :href="item.path"
               :target="item.target"
               class="rounded-lg px-4 py-2 text-sm font-medium transition-all duration-200"
               :class="scrolled ? 'text-[#2C3947] hover:bg-[#E8EDF2] hover:text-[#547A95]' : 'text-[#2C3947]/80 hover:bg-white/20 hover:text-[#547A95]'">
              {{ item.title }}
            </a>
            <router-link v-else
                         :to="item.path"
                         class="rounded-lg px-4 py-2 text-sm font-medium transition-all duration-200"
                         :class="scrolled ? 'text-[#2C3947] hover:bg-[#E8EDF2] hover:text-[#547A95]' : 'text-[#2C3947]/80 hover:bg-white/20 hover:text-[#547A95]'">
              {{ item.title }}
            </router-link>
          </template>
          <router-link to="/contact"
                       class="ml-2 btn-primary text-sm !px-5 !py-2">
            Hubungi Kami
          </router-link>
        </div>

        <!-- Mobile Toggle -->
        <button @click="mobileOpen = !mobileOpen"
                class="inline-flex items-center justify-center rounded-lg p-2 text-[#2C3947] md:hidden hover:bg-[#E8EDF2]"
                aria-label="Toggle menu">
          <i :class="mobileOpen ? 'fa-solid fa-xmark' : 'fa-solid fa-bars'" class="text-xl"></i>
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="opacity-0 -translate-y-2"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-2">
      <div v-if="mobileOpen"
           class="border-t border-[#547A95]/10 bg-white/98 backdrop-blur-md md:hidden">
        <div class="space-y-1 px-4 py-4">
          <template v-for="item in menus" :key="'m-' + item.id">
            <a v-if="isExternal(item.path)"
               :href="item.path"
               :target="item.target"
               @click="mobileOpen = false"
               class="block rounded-lg px-4 py-3 text-sm font-medium text-[#2C3947] hover:bg-[#E8EDF2] hover:text-[#547A95]">
              {{ item.title }}
            </a>
            <router-link v-else
                         :to="item.path"
                         @click="mobileOpen = false"
                         class="block rounded-lg px-4 py-3 text-sm font-medium text-[#2C3947] hover:bg-[#E8EDF2] hover:text-[#547A95]">
              {{ item.title }}
            </router-link>
          </template>
          <router-link to="/contact"
                       @click="mobileOpen = false"
                       class="mt-2 block btn-primary text-center text-sm">
            Hubungi Kami
          </router-link>
        </div>
      </div>
    </transition>
  </nav>

  <!-- Spacer -->
  <div class="h-16 md:h-20"></div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import axios from 'axios';
import API_ENDPOINTS, { API_URL } from '@/config/api';

/* global defineProps */
const props = defineProps({
  settings: { type: Object, default: () => ({}) },
  menuItems: { type: Array, default: () => [] },
});

const logo = ref('');
const logoError = ref(false);
const mobileOpen = ref(false);
const scrolled = ref(false);
const menus = ref([]);

const defaultMenuItems = [
  { id: 1, title: 'Beranda', path: '/', target: '_self' },
  { id: 2, title: 'Listing', path: '/listing', target: '_self' },
  { id: 3, title: 'Blog', path: '/blog', target: '_self' },
  { id: 4, title: 'Bantuan', path: '/help', target: '_self' },
];

const isExternal = (path) => /^https?:\/\//i.test(path || '');

const joinUrl = (base, path) => {
  if (!base || !path) return path || '';
  return base.replace(/\/+$/, '') + '/' + path.replace(/^\/+/, '');
};

const handleScroll = () => {
  scrolled.value = window.scrollY > 20;
};

const fetchLogo = async () => {
  try {
    const res = await axios.get(API_ENDPOINTS.settingLogo);
    const raw = res?.data?.data || res?.data || {};
    const candidate = raw.logo || raw.icon || raw.value;
    logoError.value = false;
    if (candidate) {
      logo.value = /^https?:\/\//i.test(candidate) ? candidate : joinUrl(API_URL, candidate);
    } else {
      logo.value = '';
    }
  } catch (error) {
    console.warn('Failed to fetch logo, using settings', error);
    logoError.value = false;
    logo.value = props.settings?.logo || '';
  }
};

const fetchMenu = async () => {
  try {
    const menuGroup = window.MENU_GROUP_SLUG || 'main';
    const response = await axios.get(API_ENDPOINTS.menuListByGroup(menuGroup));
    const items = response?.data?.data || response?.data || [];

    if (items.length > 0) {
      menus.value = [...items]
        .sort((a, b) => {
          const orderA = Number.isFinite(Number(a?.order)) ? Number(a.order) : Number.MAX_SAFE_INTEGER;
          const orderB = Number.isFinite(Number(b?.order)) ? Number(b.order) : Number.MAX_SAFE_INTEGER;
          if (orderA !== orderB) return orderA - orderB;
          const idA = Number.isFinite(Number(a?.id)) ? Number(a.id) : Number.MAX_SAFE_INTEGER;
          const idB = Number.isFinite(Number(b?.id)) ? Number(b.id) : Number.MAX_SAFE_INTEGER;
          return idA - idB;
        })
        .map(item => ({
          id: item.id,
          title: item.title || item.label || item.name || 'Tanpa Judul',
          path: item.path || item.url || item.link || '/',
          target: item.target || (item.open_in_new_tab ? '_blank' : '_self'),
          parent_id: item.parent_id || null,
          order: item.order,
        }));
    } else {
      menus.value = defaultMenuItems;
    }
  } catch (error) {
    console.warn('Failed to fetch menu, using defaults', error);
    menus.value = defaultMenuItems;
  }
};

onMounted(() => {
  window.addEventListener('scroll', handleScroll);
  handleScroll();
  fetchLogo();
  fetchMenu();
});

onBeforeUnmount(() => {
  window.removeEventListener('scroll', handleScroll);
});
</script>
