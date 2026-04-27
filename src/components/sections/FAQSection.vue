<template>
  <div class="section-container">
    <div class="section-head">
      <span class="section-kicker">
        <i class="fa-solid fa-circle-question text-[#C2A56D]"></i>
        {{ sectionState.badge }}
      </span>
      <h2 class="section-title">{{ sectionState.title }}</h2>
    </div>

    <div class="mx-auto max-w-3xl space-y-4">
      <div v-for="(item, i) in sectionState.items" :key="i"
           class="rounded-2xl border border-[#547A95]/10 bg-white/90 shadow-sm transition-all duration-300"
           :class="openIndex === i ? 'shadow-md border-[#547A95]/25' : ''">
        <button @click="toggle(i)"
                class="flex w-full items-center justify-between px-6 py-5 text-left">
          <span class="pr-4 text-base font-semibold text-[#2C3947]">{{ item.title }}</span>
          <span class="flex h-8 w-8 flex-shrink-0 items-center justify-center rounded-full transition-all duration-300"
                :class="openIndex === i ? 'bg-[#547A95] text-white rotate-180' : 'bg-[#E8EDF2] text-[#547A95]'">
            <i class="fa-solid fa-chevron-down text-xs"></i>
          </span>
        </button>
        <transition
          enter-active-class="transition-all duration-300 ease-out"
          enter-from-class="max-h-0 opacity-0"
          enter-to-class="max-h-96 opacity-100"
          leave-active-class="transition-all duration-200 ease-in"
          leave-from-class="max-h-96 opacity-100"
          leave-to-class="max-h-0 opacity-0">
          <div v-if="openIndex === i" class="overflow-hidden">
            <div class="px-6 pb-5 text-sm leading-relaxed text-slate-600">
              {{ item.content }}
            </div>
          </div>
        </transition>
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

const openIndex = ref(0);

const baseSection = {
  badge: 'FAQ',
  title: 'Pertanyaan yang Sering Diajukan',
  items: [
    { title: 'Bagaimana cara memulai menggunakan layanan ini?', content: 'Anda bisa menghubungi kami melalui halaman kontak atau langsung mendaftar melalui formulir yang tersedia di website.' },
    { title: 'Apakah ada biaya konsultasi awal?', content: 'Tidak, kami menyediakan konsultasi awal gratis untuk memahami kebutuhan Anda sebelum memberikan penawaran.' },
    { title: 'Berapa lama proses pengerjaannya?', content: 'Waktu pengerjaan bervariasi tergantung kompleksitas proyek. Kami akan memberikan estimasi waktu yang jelas di awal.' },
    { title: 'Apakah ada garansi untuk layanan yang diberikan?', content: 'Ya, kami memberikan garansi untuk setiap layanan yang kami berikan. Detail garansi akan diinformasikan dalam kontrak kerja.' },
    { title: 'Bagaimana cara menghubungi tim support?', content: 'Tim support kami tersedia melalui email, telepon, dan live chat pada jam kerja. Anda juga bisa menggunakan formulir di halaman Kontak.' },
  ],
};

const sectionState = ref({ ...baseSection });

const toggle = (index) => {
  openIndex.value = openIndex.value === index ? -1 : index;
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

  const titleObj = getItemByTag('faq_title20', source)[0] || {};
  const faqItems = getItemByTag('faq_item20', source);

  sectionState.value = {
    badge: getField(titleObj, 'title', 'badge') || baseSection.badge,
    title: getField(titleObj, 'content', 'title') || baseSection.title,
    items: faqItems.filter(f => f.title || f.content).length
      ? faqItems.filter(f => f.title || f.content)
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
