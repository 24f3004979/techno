<script setup>
import { ref } from "vue";

defineProps({
  theme: {
    type: String,
    required: true,
  },
});

defineEmits(["toggle-theme"]);

const isMenuOpen = ref(false);

const closeMenu = () => {
  isMenuOpen.value = false;
};
</script>

<template>
  <header class="site-header">
    <a class="wordmark" href="#top" aria-label="Techno-Braj home" @click="closeMenu">
      <img class="wordmark__logo" src="/logo.svg" alt="" />
    </a>
    <div class="header-controls">
      <button
        class="theme-toggle"
        type="button"
        :aria-label="theme === 'dark' ? 'Switch to light mode' : 'Switch to dark mode'"
        :aria-pressed="theme === 'dark'"
        @click="$emit('toggle-theme')"
      >
        <span class="theme-toggle__icon" aria-hidden="true">{{ theme === "dark" ? "☼" : "☾" }}</span>
        <span>{{ theme === "dark" ? "Light" : "Dark" }}</span>
      </button>
      <button
        class="menu-toggle"
        type="button"
        :aria-expanded="isMenuOpen"
        aria-controls="primary-nav"
        @click="isMenuOpen = !isMenuOpen"
      >
        <span class="menu-toggle__label">{{ isMenuOpen ? "Close" : "Menu" }}</span>
        <span class="menu-toggle__icon" aria-hidden="true"><i></i><i></i></span>
      </button>
      <nav
        id="primary-nav"
        class="site-nav"
        :class="{ 'is-open': isMenuOpen }"
        aria-label="Main navigation"
      >
        <a href="#approach" @click="closeMenu">Approach</a>
        <a href="#services" @click="closeMenu">Services</a>
        <a href="#pricing" @click="closeMenu">Pricing</a>
        <a class="nav-cta" href="#pricing" @click="closeMenu">
          Find your starting point <span aria-hidden="true">↗</span>
        </a>
      </nav>
    </div>
  </header>
</template>
