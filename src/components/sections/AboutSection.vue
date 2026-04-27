<template>
  <div class="section-container">
    <div class="grid items-center gap-12 lg:grid-cols-2">
      <!-- Image -->
      <div class="relative">
        <div class="absolute -inset-3 rounded-3xl bg-gradient-to-br from-[#547A95]/15 to-[#C2A56D]/15 blur-xl"></div>
        <div class="relative overflow-hidden rounded-3xl border border-[#547A95]/10 shadow-xl">
          <img v-if="sectionState.image" :src="sectionState.image" alt="About"
               class="h-full w-full object-cover" />
          <div v-else class="flex h-80 items-center justify-center bg-gradient-to-br from-[#E8EDF2] to-[#B9CAD8]">
            <i class="fa-solid fa-users text-6xl text-[#547A95]/30"></i>
          </div>
        </div>
      </div>

      <!-- Content -->
      <div>
        <span class="section-kicker">
          <i class="fa-solid fa-info-circle text-[#C2A56D]"></i>
          {{ sectionState.badge }}
        </span>
        <h2 class="section-title mt-4">{{ sectionState.title }}</h2>
        <p class="section-subtitle mt-4 !mx-0 !text-left">{{ sectionState.subtitle }}</p>

        <!-- Attributes -->
        <div v-if="sectionState.attributes.length" class="mt-8 grid grid-cols-1 gap-4 sm:grid-cols-2">
          <div v-for="(attr, i) in sectionState.attributes" :key="i"
               class="flex items-start gap-3 rounded-2xl border border-[#547A95]/10 bg-white/80 p-4">
            <div class="icon-orb flex-shrink-0">
              <i class="fa-solid fa-check text-sm"></i>
            </div>
            <div>
              <div class="font-semibold text-[#2C3947]">{{ attr.title }}</div>
              <div class="mt-1 text-sm text-slate-500">{{ attr.content }}</div>
            </div>
          </div>
        </div>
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
  badge: 'Tentang Kami',
  title: 'Mengapa Memilih Kami?',
  subtitle: 'Kami berkomitmen untuk memberikan layanan terbaik dengan pengalaman bertahun-tahun di industri ini.',
  image: 'https://images.unsplash.com/photo-1521737604893-d14cc237f11d?w=1800&q=80',
  attributes: [
    { title: 'Profesional', content: 'Tim ahli berpengalaman' },
    { title: 'Terpercaya', content: 'Dipercaya oleh ratusan klien' },
    { title: 'Inovatif', content: 'Solusi modern dan terkini' },
    { title: 'Responsif', content: 'Layanan cepat dan tanggap' },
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

  const badgeObj = getItemByTag('about_badge20', source)[0] || {};
  const mainObj = getItemByTag('about_main20', source)[0] || {};
  const attrItems = getItemByTag('about_atribut20', source);

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(mainObj, 'title', 'heading') || baseSection.title,
    subtitle: getField(mainObj, 'content', 'subtitle') || baseSection.subtitle,
    image: getField(mainObj, 'image', 'image') || baseSection.image,
    attributes: attrItems.filter(a => a.title || a.content).length
      ? attrItems.filter(a => a.title || a.content)
      : baseSection.attributes,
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
