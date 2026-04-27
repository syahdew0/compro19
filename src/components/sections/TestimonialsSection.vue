<template>
  <div class="section-container">
    <div class="section-head">
      <span class="section-kicker">
        <i class="fa-solid fa-quote-left text-[#C2A56D]"></i>
        {{ sectionState.badge }}
      </span>
      <h2 class="section-title">{{ sectionState.title }}</h2>
      <p class="section-subtitle">{{ sectionState.subtitle }}</p>
    </div>

    <!-- Testimonials Grid -->
    <div v-if="testimonials.length" class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
      <div v-for="(item, i) in testimonials" :key="i"
           class="card p-6">
        <!-- Stars -->
        <div class="flex gap-1">
          <i v-for="s in 5" :key="s" class="fa-solid fa-star text-sm text-[#C2A56D]"></i>
        </div>
        <!-- Content -->
        <p class="mt-4 text-sm leading-relaxed text-slate-600">
          {{ formatContent(item.content || item.excerpt || '') }}
        </p>
        <!-- Author -->
        <div class="mt-5 flex items-center gap-3 border-t border-slate-100 pt-4">
          <div class="flex h-10 w-10 items-center justify-center rounded-full bg-gradient-to-br from-[#547A95] to-[#7494AE] text-sm font-bold text-white">
            {{ getInitials(item.title || item.author || 'A') }}
          </div>
          <div>
            <div class="text-sm font-semibold text-[#2C3947]">{{ item.title || item.author || 'Anonim' }}</div>
            <div v-if="item.position || item.company" class="text-xs text-slate-400">
              {{ [item.position, item.company].filter(Boolean).join(' • ') }}
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Empty State -->
    <div v-else class="rounded-3xl border border-dashed border-[#547A95]/20 bg-white/60 py-16 text-center">
      <i class="fa-solid fa-comments text-4xl text-[#547A95]/30"></i>
      <p class="mt-4 text-slate-500">Belum ada testimonial.</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue';
import axios from 'axios';
import API_ENDPOINTS from '@/config/api';

const HOME_PAGE = 'Home';
const HOME_STORAGE_KEY = `customPageData:${HOME_PAGE}`;

/* global defineProps */
const props = defineProps({
  pageData: {
    type: Object,
    default: () => ({}),
  },
});

const baseSection = {
  badge: 'Testimonial',
  title: 'Apa Kata Mereka',
  subtitle: 'Dengarkan pengalaman klien yang telah mempercayakan kebutuhannya kepada kami.',
};

const sectionState = ref({ ...baseSection });
const testimonials = ref([]);

const stripHtml = (html) => {
  if (!html) return '';
  return html.replace(/<[^>]*>/g, '').replace(/&nbsp;/g, ' ').trim();
};

const formatContent = (content) => {
  const clean = stripHtml(content);
  if (!clean) return '';
  return clean.startsWith('"') ? clean : `"${clean}"`;
};

const getInitials = (name) => {
  return name.split(' ').map(w => w[0]).join('').toUpperCase().slice(0, 2);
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

  const badgeObj = getItemByTag('testimoni_badge20', source)[0] || {};
  const titleObj = getItemByTag('testimoni_title20', source)[0] || {};

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(titleObj, 'title', 'heading') || baseSection.title,
    subtitle: getField(titleObj, 'content', 'subtitle') || baseSection.subtitle,
  };
};

const fetchTestimonials = async () => {
  try {
    const response = await axios.get(API_ENDPOINTS.testimonials);
    const data = response?.data?.data || response?.data || [];
    testimonials.value = Array.isArray(data) ? data : [];
  } catch (error) {
    console.warn('Failed to fetch testimonials', error);
    testimonials.value = [
      { title: 'Ahmad Prasetyo', content: 'Layanan yang sangat profesional dan memuaskan. Sangat direkomendasikan!', position: 'CEO', company: 'PT Maju Bersama' },
      { title: 'Siti Nurhaliza', content: 'Kualitas yang diberikan melebihi ekspektasi kami. Terima kasih atas kerja kerasnya.', position: 'Manager', company: 'CV Sejahtera' },
      { title: 'Budi Santoso', content: 'Tim yang sangat responsif dan selalu memberikan solusi terbaik.', position: 'Direktur', company: 'PT Indo Karya' },
    ];
  }
};

watch(
  () => props.pageData,
  () => applyContentFromProps(),
  { deep: true, immediate: true }
);

onMounted(() => {
  applyContentFromProps();
  fetchTestimonials();
});
</script>
