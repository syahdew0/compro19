<template>
  <main class="text-slate-900">
    <section id="home" class="ui-band ui-band-hero"><HeroSection :pageData="pageData" /></section>
    <section id="about" class="ui-band ui-band-mint"><AboutSection :pageData="pageData" /></section>
    <section id="properties" class="ui-band ui-band-sand"><CompanyListSection :pageData="pageData" /></section>
    <section id="services" class="ui-band ui-band-mint"><ServicesSection :pageData="pageData" /></section>
    <section id="testimonials" class="ui-band ui-band-sky"><TestimonialsSection :pageData="pageData" /></section>
    <section id="faq" class="ui-band ui-band-mint"><FAQSection :pageData="pageData" /></section>
    <section id="contact" class="ui-band ui-band-sand"><ContactSection :pageData="pageData" /></section>
  </main>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import API_ENDPOINTS from '@/config/api';

import HeroSection from '@/components/sections/HeroSection.vue';
import AboutSection from '@/components/sections/AboutSection.vue';
import CompanyListSection from '@/components/sections/companyListSection.vue';
import ServicesSection from '@/components/sections/ServicesSection.vue';
import TestimonialsSection from '@/components/sections/TestimonialsSection.vue';
import FAQSection from '@/components/sections/FAQSection.vue';
import ContactSection from '@/components/sections/ContactSection.vue';

const HOME_PAGE = 'Home';
const HOME_STORAGE_KEY = `customPageData:${HOME_PAGE}`;

const pageData = ref({});

const fetchPageData = async () => {
  try {
    const response = await axios.get(API_ENDPOINTS.customPages, {
      params: { isFrontend: true, page: HOME_PAGE },
    });

    const raw = response?.data?.data || response?.data || {};
    const parsed = {};

    if (typeof raw === 'object' && !Array.isArray(raw)) {
      Object.entries(raw).forEach(([key, value]) => {
        if (typeof value === 'string') {
          try {
            parsed[key] = JSON.parse(value);
          } catch (err) {
            parsed[key] = value;
          }
        } else {
          parsed[key] = value;
        }
      });
    }

    pageData.value = Object.keys(parsed).length ? parsed : raw;

    // Cache to localStorage
    try {
      localStorage.setItem(HOME_STORAGE_KEY, JSON.stringify(pageData.value));
    } catch (err) {
      console.warn('Failed to cache page data', err);
    }
  } catch (error) {
    console.warn('Failed to fetch page data, using cache', error);
    try {
      const cached = localStorage.getItem(HOME_STORAGE_KEY);
      if (cached) {
        pageData.value = JSON.parse(cached);
      }
    } catch (err) {
      console.warn('No cached data available', err);
    }
  }
};

onMounted(() => {
  fetchPageData();
});
</script>

<style scoped>
.ui-band {
  position: relative;
}

.ui-band-hero {
  background: linear-gradient(135deg, rgba(232,237,242,0.5) 0%, rgba(255,255,255,0.9) 50%, rgba(245,237,218,0.3) 100%);
}

.ui-band-mint {
  background: linear-gradient(180deg, rgba(232,237,242,0.3) 0%, rgba(255,255,255,0.95) 50%, rgba(232,237,242,0.3) 100%);
}

.ui-band-sand {
  background: linear-gradient(180deg, rgba(245,237,218,0.2) 0%, rgba(255,255,255,0.95) 50%, rgba(245,237,218,0.2) 100%);
}

.ui-band-sky {
  background: linear-gradient(180deg, rgba(185,202,216,0.15) 0%, rgba(255,255,255,0.95) 50%, rgba(185,202,216,0.15) 100%);
}
</style>
