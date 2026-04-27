<template>
  <div class="page-shell">
    <!-- Hero -->
    <div class="page-hero">
      <div class="section-container !py-12">
        <span class="section-kicker">
          <i class="fa-solid fa-th-large text-[#C2A56D]"></i>
          Listing
        </span>
        <h1 class="page-hero-title mt-4">Semua Listing</h1>
        <p class="page-hero-subtitle">Temukan berbagai pilihan listing terbaik yang kami tawarkan.</p>
      </div>
    </div>

    <div class="section-container">
      <!-- Filters -->
      <div class="mb-8 flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
        <!-- Categories -->
        <div class="flex flex-wrap gap-2">
          <button v-for="cat in categories" :key="cat.id"
                  @click="selectedCategory = cat.id"
                  class="rounded-full px-4 py-2 text-sm font-medium transition-all"
                  :class="selectedCategory === cat.id
                    ? 'bg-[#547A95] text-white shadow-md'
                    : 'bg-white border border-slate-200 text-slate-600 hover:border-[#547A95]/30 hover:text-[#547A95]'">
            {{ cat.name }}
          </button>
        </div>

        <!-- Sort -->
        <select v-model="sortBy" class="surface-select !w-auto min-w-[180px]">
          <option value="newest">Terbaru</option>
          <option value="impact-high">Dampak Tertinggi</option>
          <option value="duration-fast">Durasi Tercepat</option>
        </select>
      </div>

      <!-- Grid -->
      <div v-if="paginatedListings.length" class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
        <router-link v-for="item in paginatedListings" :key="item.post_id"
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
              {{ stripHtml(item.post.excerpt) }}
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
        <i class="fa-solid fa-search text-4xl text-[#547A95]/30"></i>
        <p class="mt-4 text-slate-500">Tidak ada listing yang ditemukan.</p>
      </div>

      <!-- Pagination -->
      <div v-if="totalPages > 1" class="mt-10 flex items-center justify-center gap-2">
        <button @click="currentPage = Math.max(1, currentPage - 1)"
                :disabled="currentPage === 1"
                class="page-pagination-btn"
                :class="{ 'opacity-50 cursor-not-allowed': currentPage === 1 }">
          <i class="fa-solid fa-chevron-left text-sm"></i>
        </button>
        <button v-for="p in totalPages" :key="p"
                @click="currentPage = p"
                class="page-pagination-btn"
                :class="{ 'page-pagination-btn-active': currentPage === p }">
          {{ p }}
        </button>
        <button @click="currentPage = Math.min(totalPages, currentPage + 1)"
                :disabled="currentPage === totalPages"
                class="page-pagination-btn"
                :class="{ 'opacity-50 cursor-not-allowed': currentPage === totalPages }">
          <i class="fa-solid fa-chevron-right text-sm"></i>
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import axios from 'axios';
import API_ENDPOINTS from '@/config/api';

const LISTING_TYPE = window.LISTING_TYPE || 1;
const LISTING_DISPLAY_IN = window.LISTING_DISPLAY_IN || 8;
const PER_PAGE = 9;

const listings = ref([]);
const categories = ref([]);
const selectedCategory = ref(null);
const sortBy = ref('newest');
const currentPage = ref(1);

const stripHtml = (html) => {
  if (!html) return '';
  return html.replace(/<[^>]*>/g, '').replace(/&nbsp;/g, ' ').trim();
};

const formatPrice = (price) => {
  if (!price) return '';
  const num = parseInt(String(price).replace(/\D/g, ''));
  if (isNaN(num)) return price;
  return 'Rp ' + num.toLocaleString('id-ID');
};

const getValueByTags = (listing, tags) => {
  const values = listing?.values || [];
  const row = values.find(item => tags.includes((item?.tag_name || '').toLowerCase()));
  return row?.value ?? '';
};

const toNumber = (raw) => {
  if (raw === null || raw === undefined) return 0;
  if (typeof raw === 'number') return Number.isFinite(raw) ? raw : 0;
  const normalized = String(raw).replace(',', '.');
  const match = normalized.match(/-?\d+(\.\d+)?/);
  return match ? parseFloat(match[0]) : 0;
};

const getImpactScore = (listing) => {
  const fromTags = getValueByTags(listing, ['impact', 'dampak', 'impact_score', 'dampak_utama', 'hasil']);
  const fromPrice = toNumber(listing?.price);
  return toNumber(fromTags) || fromPrice || 0;
};

const getDurationInDays = (listing) => {
  const durationRaw = getValueByTags(listing, ['durasi', 'duration', 'project_duration', 'lama_proyek']);
  if (!durationRaw) return Number.MAX_SAFE_INTEGER;
  const value = toNumber(durationRaw);
  const text = String(durationRaw).toLowerCase();
  if (!value) return Number.MAX_SAFE_INTEGER;
  if (text.includes('tahun')) return value * 365;
  if (text.includes('minggu')) return value * 7;
  if (text.includes('hari')) return value;
  return value * 30;
};

const filteredListings = computed(() => {
  let result = [...listings.value];

  // Category filter
  if (selectedCategory.value !== null) {
    result = result.filter(listing => {
      const cats = listing.post?.categories || [];
      return cats.some(c => c.id === selectedCategory.value);
    });
  }

  // Sort
  switch (sortBy.value) {
    case 'newest':
      result.sort((a, b) => new Date(b.created_at || 0) - new Date(a.created_at || 0));
      break;
    case 'impact-high':
      result.sort((a, b) => getImpactScore(b) - getImpactScore(a));
      break;
    case 'duration-fast':
      result.sort((a, b) => getDurationInDays(a) - getDurationInDays(b));
      break;
  }

  return result;
});

const totalPages = computed(() => Math.ceil(filteredListings.value.length / PER_PAGE));

const paginatedListings = computed(() => {
  const start = (currentPage.value - 1) * PER_PAGE;
  return filteredListings.value.slice(start, start + PER_PAGE);
});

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

const fetchCategories = async () => {
  try {
    const response = await axios.get(API_ENDPOINTS.listings, {
      params: { listing_type: LISTING_TYPE }
    });
    const data = response.data.data || response.data || [];

    const categoriesMap = {};
    data
      .filter(listing => listing.listing_type === LISTING_TYPE)
      .forEach(listing => {
        (listing.post?.categories || []).forEach(cat => {
          if (cat.display_in === LISTING_DISPLAY_IN) {
            categoriesMap[cat.id] = {
              id: cat.id,
              name: cat.name,
              slug: cat.slug
            };
          }
        });
      });

    categories.value = [
      { id: null, name: 'Semua' },
      ...Object.values(categoriesMap)
    ];
  } catch (error) {
    console.error('Error fetching categories:', error);
  }
};

onMounted(() => {
  fetchListings();
  fetchCategories();
});
</script>
