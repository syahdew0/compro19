<template>
  <div class="section-container">
    <div class="section-head">
      <span class="section-kicker">
        <i class="fa-solid fa-building text-[#C2A56D]"></i>
        {{ sectionState.badge }}
      </span>
      <h2 class="section-title">{{ sectionState.title }}</h2>
      <p class="section-subtitle">{{ sectionState.subtitle }}</p>
    </div>

    <!-- Listing Grid -->
    <div v-if="listings.length" class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
      <router-link v-for="item in listings.slice(0, 6)" :key="item.post_id"
                   :to="'/listing/' + item.post_id"
                   class="card group overflow-hidden">
        <div class="relative h-48 overflow-hidden">
          <img v-if="item.post?.thumbnail_url" :src="item.post.thumbnail_url" :alt="item.post?.title"
               class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-110" />
          <div v-else class="flex h-full items-center justify-center bg-gradient-to-br from-[#E8EDF2] to-[#B9CAD8]">
            <i class="fa-solid fa-image text-4xl text-[#547A95]/30"></i>
          </div>
          <div v-if="item.price" class="absolute top-3 right-3 chip-price">
            {{ formatPrice(item.price) }}
          </div>
        </div>
        <div class="p-5">
          <h3 class="text-lg font-semibold text-[#2C3947] line-clamp-2">
            {{ item.post?.title || 'Tanpa Judul' }}
          </h3>
          <p v-if="item.post?.excerpt" class="mt-2 text-sm text-slate-500 line-clamp-2">
            {{ item.post.excerpt }}
          </p>
          <div v-if="item.kabupaten || item.provinsi" class="mt-3 flex items-center gap-1 text-xs text-slate-400">
            <i class="fa-solid fa-location-dot"></i>
            <span>{{ [item.kabupaten, item.provinsi].filter(Boolean).join(', ') }}</span>
          </div>
        </div>
      </router-link>
    </div>

    <!-- Empty State -->
    <div v-else class="rounded-3xl border border-dashed border-[#547A95]/20 bg-white/60 py-16 text-center">
      <i class="fa-solid fa-building-circle-xmark text-4xl text-[#547A95]/30"></i>
      <p class="mt-4 text-slate-500">Belum ada listing tersedia.</p>
    </div>

    <!-- Button -->
    <div v-if="sectionState.button.title" class="mt-10 text-center">
      <router-link :to="sectionState.button.link || '/listing'" class="btn-primary">
        {{ sectionState.button.title }}
        <i class="fa-solid fa-arrow-right"></i>
      </router-link>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue';
import axios from 'axios';
import API_ENDPOINTS from '@/config/api';

const HOME_PAGE = 'Home';
const HOME_STORAGE_KEY = `customPageData:${HOME_PAGE}`;
const LISTING_TYPE = window.LISTING_TYPE || 1;

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({}),
  },
});

const baseSection = {
  badge: 'Listing Kami',
  title: 'Pilihan Terbaik untuk Anda',
  subtitle: 'Temukan berbagai pilihan listing unggulan yang kami tawarkan.',
  button: { title: 'Lihat Semua Listing', link: '/listing' },
};

const sectionState = ref({ ...baseSection });
const listings = ref([]);

const formatPrice = (price) => {
  if (!price) return '';
  const num = parseInt(String(price).replace(/\D/g, ''));
  if (isNaN(num)) return price;
  return 'Rp ' + num.toLocaleString('id-ID');
};

const getCachedHomeData = () => {
  if (typeof window === 'undefined') return null;
  try {
    const raw = localStorage.getItem(HOME_STORAGE_KEY);
    return raw ? JSON.parse(raw) : null;
  } catch (error) {
    console.warn('Failed to read cached home data', error);
    return null;
  }
};

const parse = (data) => {
  if (!data) return null;
  if (typeof data === 'string') {
    try { return JSON.parse(data); } catch (err) { return null; }
  }
  return data;
};

const getItemByTag = (tag, allData) => {
  const section = allData?.[tag];
  if (!section) return [];
  const parseItem = (item) => parse(item) || {};
  return Array.isArray(section) ? section.map(parseItem) : [parseItem(section)];
};

const applyContentFromProps = () => {
  const cached = getCachedHomeData();
  const source =
    (props.pageData && Object.keys(props.pageData || {}).length && props.pageData) ||
    cached ||
    {};

  const getField = (obj, key1, key2) => (obj ? obj[key1] || obj[key2] || '' : '');

  const badgeObj = getItemByTag('propertyList_badge20', source)[0] || {};
  const mainObj = getItemByTag('propertyList_main20', source)[0] || {};
  const buttonObj = getItemByTag('propertyList_button20', source)[0] || {};

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(mainObj, 'title', 'heading') || baseSection.title,
    subtitle: getField(mainObj, 'content', 'subtitle') || baseSection.subtitle,
    button: {
      title: getField(buttonObj, 'title', 'label') || baseSection.button.title,
      link: getField(buttonObj, 'link', 'Link') || baseSection.button.link,
    },
  };
};

const fetchListings = async () => {
  try {
    const response = await axios.get(API_ENDPOINTS.listings, {
      params: { listing_type: LISTING_TYPE }
    });
    const data = response?.data?.data || response?.data || [];
    listings.value = data.filter(listing => listing.listing_type === LISTING_TYPE);
  } catch (error) {
    console.warn('Failed to fetch listings', error);
  }
};

watch(
  () => props.pageData,
  () => applyContentFromProps(),
  { deep: true, immediate: true }
);

onMounted(() => {
  applyContentFromProps();
  fetchListings();
});
</script>
