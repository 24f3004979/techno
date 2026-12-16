<script setup>
import { ref } from "vue";
import ApproachSection from "./components/ApproachSection.vue";
import HeroSection from "./components/HeroSection.vue";
import NextStep from "./components/NextStep.vue";
import PricingSection from "./components/PricingSection.vue";
import ServicesSection from "./components/ServicesSection.vue";
import SiteFooter from "./components/SiteFooter.vue";
import SiteHeader from "./components/SiteHeader.vue";

const theme = ref(document.documentElement.dataset.theme === "dark" ? "dark" : "light");

const applyTheme = (value) => {
  document.documentElement.dataset.theme = value;
  document.querySelector('meta[name="theme-color"]')?.setAttribute(
    "content",
    value === "dark" ? "#151b18" : "#f2f0e9",
  );
};

applyTheme(theme.value);

const toggleTheme = () => {
  theme.value = theme.value === "light" ? "dark" : "light";
  applyTheme(theme.value);
  window.localStorage.setItem("techno-braj-theme", theme.value);
};
</script>

<template>
  <div class="min-h-screen">
    <SiteHeader :theme="theme" @toggle-theme="toggleTheme" />
    <main id="top">
      <HeroSection />
      <ApproachSection />
      <ServicesSection />
      <PricingSection />
      <NextStep />
    </main>
    <SiteFooter />
  </div>
</template>
