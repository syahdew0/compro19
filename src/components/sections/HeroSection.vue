<template>
  <div class="section-container">
    <div class="grid items-center gap-12 lg:grid-cols-2">
      <!-- Left: Content -->
      <div class="order-2 lg:order-1">
        <span class="section-kicker">
          <i class="fa-solid fa-star text-[#C2A56D]"></i>
          {{ sectionState.badge }}
        </span>
        <h1 class="mt-6 text-4xl font-extrabold leading-tight text-[#2C3947] sm:text-5xl lg:text-6xl">
          {{ sectionState.title }}
          <span v-if="sectionState.highlight" class="text-gradient"> {{ sectionState.highlight }}</span>
        </h1>
        <p class="mt-6 max-w-xl text-lg leading-relaxed text-slate-600">
          {{ sectionState.subtitle }}
        </p>

        <!-- Buttons -->
        <div class="mt-8 flex flex-wrap gap-4">
          <a v-if="sectionState.primaryBtn.title"
             :href="sectionState.primaryBtn.link || '#'"
             class="btn-primary text-base">
            {{ sectionState.primaryBtn.title }}
            <i class="fa-solid fa-arrow-right"></i>
          </a>
          <a v-if="sectionState.secondaryBtn.title"
             :href="sectionState.secondaryBtn.link || '#'"
             class="btn-secondary text-base">
            {{ sectionState.secondaryBtn.title }}
          </a>
        </div>

        <!-- Attributes -->
        <div v-if="sectionState.attributes.length" class="mt-10 grid grid-cols-2 gap-4 sm:grid-cols-3">
          <div v-for="(attr, i) in sectionState.attributes" :key="i"
               class="rounded-2xl border border-[#547A95]/10 bg-white/80 px-4 py-3 text-center shadow-sm">
            <div class="text-2xl font-bold text-[#547A95]">{{ attr.title }}</div>
            <div class="mt-1 text-xs text-slate-500">{{ attr.content }}</div>
          </div>
        </div>
      </div>

      <!-- Right: Image -->
      <div class="order-1 lg:order-2">
        <div class="relative">
          <div class="absolute -inset-4 rounded-3xl bg-gradient-to-br from-[#547A95]/20 to-[#C2A56D]/20 blur-2xl"></div>
          <div class="relative overflow-hidden rounded-3xl border border-[#547A95]/10 bg-white shadow-2xl shadow-[#2C3947]/10">
            <img v-if="sectionState.image" :src="sectionState.image" :alt="sectionState.imageTitle || 'Hero'"
                 class="h-full w-full object-cover" />
            <div v-else class="flex h-80 items-center justify-center bg-gradient-to-br from-[#E8EDF2] to-[#B9CAD8]">
              <i class="fa-solid fa-building text-6xl text-[#547A95]/30"></i>
            </div>
            <div v-if="sectionState.imageTitle"
                 class="absolute bottom-4 left-4 right-4 rounded-2xl bg-white/90 px-4 py-3 backdrop-blur-sm">
              <p class="text-sm font-semibold text-[#2C3947]">{{ sectionState.imageTitle }}</p>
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
  badge: 'Selamat Datang',
  title: 'Solusi Terbaik untuk',
  highlight: 'Bisnis Anda',
  subtitle: 'Kami menyediakan layanan profesional dan berkualitas tinggi untuk membantu pertumbuhan bisnis Anda.',
  primaryBtn: { title: 'Mulai Sekarang', link: '#' },
  secondaryBtn: { title: 'Konsultasi Gratis', link: '#' },
  image: '',
  imageTitle: '',
  attributes: [],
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

  const badgeObj = getItemByTag('home_badge20', source)[0] || {};
  const mainObj = getItemByTag('home_main20', source)[0] || {};
  const primaryBtnObj = getItemByTag('home_buttonDaftar20', source)[0] || {};
  const secondaryBtnObj = getItemByTag('home_buttonKonsul20', source)[0] || {};
  const imageTitleObj = getItemByTag('home_image_title20', source)[0] || {};
  const attrItems = getItemByTag('home_atribut20', source);

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(mainObj, 'title', 'heading') || baseSection.title,
    highlight: getField(mainObj, 'highlight', 'highlight') || baseSection.highlight,
    subtitle: getField(mainObj, 'content', 'subtitle') || baseSection.subtitle,
    primaryBtn: {
      title: getField(primaryBtnObj, 'title', 'label') || baseSection.primaryBtn.title,
      link: getField(primaryBtnObj, 'link', 'Link') || baseSection.primaryBtn.link,
    },
    secondaryBtn: {
      title: getField(secondaryBtnObj, 'title', 'label') || baseSection.secondaryBtn.title,
      link: getField(secondaryBtnObj, 'link', 'Link') || baseSection.secondaryBtn.link,
    },
    image: getField(imageTitleObj, 'image', 'image') || baseSection.image,
    imageTitle: getField(imageTitleObj, 'title', 'title') || baseSection.imageTitle,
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

<style scoped>
.ui-band-hero {
  background: linear-gradient(135deg, rgba(232,237,242,0.6) 0%, rgba(255,255,255,0.8) 50%, rgba(245,237,218,0.4) 100%);
}
</style>
