<script setup>
const year = new Date().getFullYear();
</script>

<template>
  <footer class="site-footer">
    <a class="wordmark wordmark--footer" href="#top">
      <img class="wordmark__logo" src="/logo.svg" alt="" />
      <span>techno<span class="wordmark__dash">-</span>braj</span>
    </a>
    <span class="site-footer__line">Technology, made useful.</span>
    <a class="site-footer__top mono" href="#top">BACK TO TOP ↑</a>
    <span class="site-footer__copyright mono">© {{ year }} TECHNO-BRAJ</span>
  </footer>
</template>
