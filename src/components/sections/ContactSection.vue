<template>
  <div class="section-container">
    <div class="grid items-start gap-12 lg:grid-cols-2">
      <!-- Left: Info -->
      <div>
        <span class="section-kicker">
          <i class="fa-solid fa-envelope text-[#C2A56D]"></i>
          {{ sectionState.badge }}
        </span>
        <h2 class="section-title mt-4">{{ sectionState.title }}</h2>
        <p class="section-subtitle mt-4 !mx-0 !text-left">{{ sectionState.subtitle }}</p>

        <!-- Contact Cards -->
        <div v-if="sectionState.contacts.length" class="mt-8 space-y-4">
          <a v-for="(info, i) in sectionState.contacts" :key="i"
             :href="info.link || info.Link || '#'"
             class="flex items-center gap-4 rounded-2xl border border-[#547A95]/10 bg-white/80 p-4 transition-all hover:border-[#547A95]/25 hover:shadow-md">
            <div class="icon-orb">
              <i :class="info.icon || 'fa-solid fa-circle-info'"></i>
            </div>
            <div>
              <div class="text-sm font-semibold text-[#2C3947]">{{ info.title }}</div>
            </div>
          </a>
        </div>
      </div>

      <!-- Right: Quick Form -->
      <div class="rounded-3xl border border-[#547A95]/10 bg-white/90 p-8 shadow-lg">
        <h3 class="text-xl font-bold text-[#2C3947]">Kirim Pesan</h3>
        <p class="mt-2 text-sm text-slate-500">Isi formulir di bawah dan kami akan segera menghubungi Anda.</p>
        <form @submit.prevent class="mt-6 space-y-4">
          <input type="text" placeholder="Nama Lengkap" class="surface-input" />
          <input type="email" placeholder="Email" class="surface-input" />
          <input type="tel" placeholder="No. Telepon" class="surface-input" />
          <textarea placeholder="Pesan Anda..." rows="4" class="surface-input resize-none"></textarea>
          <button type="submit" class="btn-primary w-full justify-center">
            <i class="fa-solid fa-paper-plane"></i>
            Kirim Pesan
          </button>
        </form>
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
  badge: 'Hubungi Kami',
  title: 'Mari Berbicara',
  subtitle: 'Punya pertanyaan atau ingin berdiskusi? Jangan ragu untuk menghubungi kami.',
  contacts: [
    { title: 'info@company.com', icon: 'fa-solid fa-envelope', link: 'mailto:info@company.com' },
    { title: '+62 812 3456 7890', icon: 'fa-solid fa-phone', link: 'tel:+6281234567890' },
    { title: 'Jakarta, Indonesia', icon: 'fa-solid fa-location-dot', link: '#' },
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

  const badgeObj = getItemByTag('contact_home_badge20', source)[0] || {};
  const mainObj = getItemByTag('contact_home_main20', source)[0] || {};
  const contactItems = getItemByTag('contact_home_info20', source);

  sectionState.value = {
    badge: getField(badgeObj, 'title', 'content') || baseSection.badge,
    title: getField(mainObj, 'title', 'heading') || baseSection.title,
    subtitle: getField(mainObj, 'content', 'subtitle') || baseSection.subtitle,
    contacts: contactItems.filter(c => c.title).length
      ? contactItems.filter(c => c.title)
      : baseSection.contacts,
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
