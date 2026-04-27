<template>
  <div class="section-container">
    <div class="section-head">
      <span class="section-kicker">
        <i class="fa-solid fa-cogs text-[#C2A56D]"></i>
        {{ sectionState.badge }}
      </span>
      <h2 class="section-title">{{ sectionState.title }}</h2>
      <p class="section-subtitle">{{ sectionState.subtitle }}</p>
    </div>

    <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
      <div v-for="(item, i) in sectionState.items" :key="i"
           class="card group p-6 text-center">
        <div class="mx-auto flex h-16 w-16 items-center justify-center rounded-2xl bg-gradient-to-br from-[#547A95]/10 to-[#C2A56D]/10 transition-all duration-300 group-hover:from-[#547A95] group-hover:to-[#7494AE]">
          <i :class="item.icon || 'fa-solid fa-gear'"
             class="text-2xl text-[#547A95] transition-colors group-hover:text-white"></i>
        </div>
        <h3 class="mt-5 text-lg font-bold text-[#2C3947]">{{ item.title }}</h3>
        <p class="mt-2 text-sm leading-relaxed text-slate-500">{{ item.content }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue';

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
  badge: 'Layanan Kami',
  title: 'Apa yang Kami Tawarkan',
  subtitle: 'Berbagai layanan profesional yang dirancang untuk memenuhi kebutuhan bisnis Anda.',
  items: [
    { title: 'Konsultasi Bisnis', content: 'Analisis mendalam dan strategi untuk pertumbuhan bisnis Anda.', icon: 'fa-solid fa-chart-line' },
    { title: 'Manajemen Proyek', content: 'Pengelolaan proyek yang efisien dari awal hingga selesai.', icon: 'fa-solid fa-tasks' },
    { title: 'Pemasaran Digital', content: 'Strategi pemasaran digital untuk menjangkau audiens lebih luas.', icon: 'fa-solid fa-bullhorn' },
    { title: 'Pengembangan Web', content: 'Pembuatan website modern dan responsif untuk bisnis Anda.', icon: 'fa-solid fa-code' },
    { title: 'Desain Kreatif', content: 'Desain visual yang menarik untuk brand dan marketing Anda.', icon: 'fa-solid fa-palette' },
    { title: 'Dukungan IT', content: 'Dukungan teknis handal untuk infrastruktur teknologi Anda.', icon: 'fa-solid fa-headset' },
  ],
};

const sectionState = ref({ ...baseSection });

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

  const badgeObj = getItemByTag('service_badge20', source)[0] || {};
  const mainObj = getItemByTag('service_main20', source)[0] || {};
  const serviceItems = getItemByTag('service_item20', source);

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(mainObj, 'title', 'heading') || baseSection.title,
    subtitle: getField(mainObj, 'content', 'subtitle') || baseSection.subtitle,
    items: serviceItems.filter(s => s.title || s.content).length
      ? serviceItems.filter(s => s.title || s.content)
      : baseSection.items,
  };
};

watch(
  () => props.pageData,
  () => applyContentFromProps(),
  { deep: true, immediate: true }
);

onMounted(() => {
  applyContentFromProps();
});
</script>
