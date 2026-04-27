<template>
  <div class="page-shell">
    <!-- Hero -->
    <div class="page-hero">
      <div class="section-container !py-12">
        <router-link to="/listing" class="section-kicker mb-4 inline-flex">
          <i class="fa-solid fa-arrow-left"></i>
          Kembali ke Listing
        </router-link>
        <h1 class="page-hero-title mt-4">{{ listing?.post?.title || 'Detail Listing' }}</h1>
        <p v-if="listing?.kabupaten || listing?.provinsi" class="page-hero-subtitle flex items-center gap-2">
          <i class="fa-solid fa-location-dot text-[#C2A56D]"></i>
          {{ [listing?.kabupaten, listing?.kecamatan, listing?.provinsi].filter(Boolean).join(', ') }}
        </p>
      </div>
    </div>

    <div class="section-container">
      <div v-if="listing" class="grid gap-8 lg:grid-cols-3">
        <!-- Main Content -->
        <div class="lg:col-span-2 space-y-8">
          <!-- Gallery -->
          <div v-if="gallery.length" class="space-y-3">
            <div class="overflow-hidden rounded-3xl border border-[#547A95]/10 shadow-lg">
              <img :src="gallery[activeImage]" :alt="listing.post?.title"
                   class="h-80 w-full object-cover sm:h-96" />
            </div>
            <div v-if="gallery.length > 1" class="flex gap-2 overflow-x-auto pb-2">
              <button v-for="(img, i) in gallery" :key="i"
                      @click="activeImage = i"
                      class="flex-shrink-0 overflow-hidden rounded-xl border-2 transition-all"
                      :class="activeImage === i ? 'border-[#547A95] shadow-md' : 'border-transparent opacity-60 hover:opacity-100'">
                <img :src="img" :alt="'Gallery ' + (i + 1)" class="h-16 w-20 object-cover" />
              </button>
            </div>
          </div>

          <!-- Thumbnail fallback -->
          <div v-else-if="listing.post?.thumbnail_url" class="overflow-hidden rounded-3xl border border-[#547A95]/10 shadow-lg">
            <img :src="listing.post.thumbnail_url" :alt="listing.post?.title"
                 class="h-80 w-full object-cover sm:h-96" />
          </div>

          <!-- Content -->
          <div class="page-panel">
            <h2 class="text-xl font-bold text-[#2C3947]">Deskripsi</h2>
            <div class="mt-4 prose prose-slate max-w-none text-slate-600"
                 v-html="listing.post?.content || '<p>Tidak ada deskripsi.</p>'"></div>
          </div>

          <!-- Values/Specs -->
          <div v-if="listing.values && listing.values.length" class="page-panel">
            <h2 class="text-xl font-bold text-[#2C3947]">Spesifikasi</h2>
            <div class="mt-4 grid grid-cols-2 gap-4 sm:grid-cols-3">
              <div v-for="(val, i) in listing.values" :key="i"
                   class="rounded-xl border border-[#547A95]/10 bg-[#E8EDF2]/30 p-3 text-center">
                <div class="text-xs text-slate-400 uppercase">{{ val.tag_name }}</div>
                <div class="mt-1 text-sm font-semibold text-[#2C3947]">{{ val.value }}</div>
              </div>
            </div>
          </div>
        </div>

        <!-- Sidebar -->
        <div class="space-y-6">
          <!-- Price Card -->
          <div class="page-panel text-center">
            <div v-if="listing.price" class="text-3xl font-bold text-[#547A95]">
              {{ formatPrice(listing.price) }}
            </div>
            <div v-if="listing.listingType?.name" class="mt-2 text-sm text-slate-500">
              Tipe: {{ listing.listingType.name }}
            </div>
            <a href="#" class="btn-primary mt-6 w-full justify-center">
              <i class="fa-solid fa-phone"></i>
              Hubungi Kami
            </a>
            <a href="#" class="btn-secondary mt-3 w-full justify-center">
              <i class="fa-brands fa-whatsapp"></i>
              WhatsApp
            </a>
          </div>

          <!-- Categories -->
          <div v-if="listing.post?.categories?.length" class="page-panel">
            <h3 class="text-sm font-semibold text-[#2C3947]">Kategori</h3>
            <div class="mt-3 flex flex-wrap gap-2">
              <span v-for="cat in listing.post.categories" :key="cat.id"
                    class="rounded-full border border-[#547A95]/15 bg-[#E8EDF2]/50 px-3 py-1 text-xs font-medium text-[#547A95]">
                {{ cat.name }}
              </span>
            </div>
          </div>

          <!-- Date -->
          <div class="page-panel">
            <h3 class="text-sm font-semibold text-[#2C3947]">Tanggal</h3>
            <p class="mt-2 text-sm text-slate-500">
              <i class="fa-solid fa-calendar-alt mr-1 text-[#C2A56D]"></i>
              {{ formatDate(listing.created_at) }}
            </p>
          </div>
        </div>
      </div>

      <!-- Loading -->
      <div v-else class="flex items-center justify-center py-20">
        <div class="h-10 w-10 animate-spin rounded-full border-4 border-[#E8EDF2] border-t-[#547A95]"></div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { useRoute } from 'vue-router';
import axios from 'axios';
import API_ENDPOINTS from '@/config/api';

const route = useRoute();
const listing = ref(null);
const gallery = ref([]);
const activeImage = ref(0);

const formatPrice = (price) => {
  if (!price) return '';
  const num = parseInt(String(price).replace(/\D/g, ''));
  if (isNaN(num)) return price;
  return 'Rp ' + num.toLocaleString('id-ID');
};

const formatDate = (dateStr) => {
  if (!dateStr) return '-';
  try {
    return new Date(dateStr).toLocaleDateString('id-ID', {
      year: 'numeric', month: 'long', day: 'numeric',
    });
  } catch (err) {
    return dateStr;
  }
};

const normalizeGallery = (raw) => {
  if (!raw) return [];
  if (Array.isArray(raw)) {
    return raw.filter(Boolean).map(item => (typeof item === 'string' ? item : item?.url || item?.src || '')).filter(Boolean);
  }
  if (typeof raw === 'string') {
    try {
      const parsed = JSON.parse(raw);
      if (Array.isArray(parsed)) return normalizeGallery(parsed);
    } catch (err) {
      // treat as single URL / comma-separated list
    }
    return raw.split(',').map(v => v.trim()).filter(Boolean);
  }
  return [];
};

const fetchListing = async () => {
  try {
    const postId = route.params.id;
    const response = await axios.get(API_ENDPOINTS.listingDetail(postId));
    const data = response?.data?.data || response?.data || null;
    listing.value = data;

    if (data) {
      gallery.value = normalizeGallery(data.post?.gallery);
    }
  } catch (error) {
    console.warn('Failed to fetch listing detail', error);
  }
};

onMounted(() => {
  fetchListing();
});
</script>
