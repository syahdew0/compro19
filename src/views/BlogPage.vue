<template>
  <div class="page-shell">
    <!-- Hero -->
    <div class="page-hero">
      <div class="section-container !py-12">
        <span class="section-kicker">
          <i class="fa-solid fa-newspaper text-[#C2A56D]"></i>
          Blog
        </span>
        <h1 class="page-hero-title mt-4">Blog & Artikel</h1>
        <p class="page-hero-subtitle">Baca artikel terbaru dan insight dari tim kami.</p>
      </div>
    </div>

    <div class="section-container">
      <!-- Posts Grid -->
      <div v-if="posts.length" class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
        <article v-for="post in posts" :key="post.id"
                 class="card group overflow-hidden">
          <div class="relative h-48 overflow-hidden">
            <img v-if="post.thumbnail_url" :src="post.thumbnail_url" :alt="post.title"
                 class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-110" />
            <div v-else class="flex h-full items-center justify-center bg-gradient-to-br from-[#E8EDF2] to-[#B9CAD8]">
              <i class="fa-solid fa-file-alt text-4xl text-[#547A95]/30"></i>
            </div>
          </div>
          <div class="p-5">
            <div class="flex items-center gap-2 text-xs text-slate-400">
              <i class="fa-solid fa-calendar"></i>
              <span>{{ formatDate(post.created_at) }}</span>
            </div>
            <h3 class="mt-2 text-lg font-semibold text-[#2C3947] line-clamp-2">{{ post.title }}</h3>
            <p v-if="post.excerpt" class="mt-2 text-sm text-slate-500 line-clamp-3">
              {{ stripHtml(post.excerpt) }}
            </p>
            <div class="mt-4">
              <span class="text-sm font-medium text-[#547A95] group-hover:underline">
                Baca Selengkapnya <i class="fa-solid fa-arrow-right ml-1"></i>
              </span>
            </div>
          </div>
        </article>
      </div>

      <!-- Empty -->
      <div v-else-if="!loading" class="rounded-3xl border border-dashed border-[#547A95]/20 bg-white/60 py-16 text-center">
        <i class="fa-solid fa-newspaper text-4xl text-[#547A95]/30"></i>
        <p class="mt-4 text-slate-500">Belum ada artikel.</p>
      </div>

      <!-- Loading -->
      <div v-if="loading" class="flex items-center justify-center py-20">
        <div class="h-10 w-10 animate-spin rounded-full border-4 border-[#E8EDF2] border-t-[#547A95]"></div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import API_ENDPOINTS from '@/config/api';

const posts = ref([]);
const loading = ref(true);

const stripHtml = (html) => {
  if (!html) return '';
  return html.replace(/<[^>]*>/g, '').replace(/&nbsp;/g, ' ').trim();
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

const fetchPosts = async () => {
  loading.value = true;
  try {
    const response = await axios.get(API_ENDPOINTS.allPosts());
    const data = response?.data?.data || response?.data || [];
    posts.value = Array.isArray(data) ? data : [];
  } catch (error) {
    console.warn('Failed to fetch posts', error);
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  fetchPosts();
});
</script>
