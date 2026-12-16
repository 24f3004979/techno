<script setup>
const services = [
  {
    title: "Websites that work",
    description: "Fast, responsive websites that make your business easy to understand and easy to find.",
  },
  {
    title: "Connected foundations",
    description: "Front-end, back-end, and the essential data flow to bring a digital product together.",
  },
  {
    title: "Smarter operations",
    description: "Data controls and internal workflows, with automation or AI where it genuinely helps.",
  },
];
</script>

<template>
  <section class="services section-wrap" id="services" aria-labelledby="services-title">
    <div class="section-label section-label--light"><span class="mono">02</span><span>WHAT WE DO</span></div>
    <div class="services__heading">
      <h2 id="services-title">From first presence<br />to better systems.</h2>
      <p>Start with what you need today. Build toward what you’ll need tomorrow.</p>
    </div>
    <div class="service-list">
      <article v-for="(service, index) in services" :key="service.title" class="service-row">
        <span class="service-row__index mono">{{ String(index + 1).padStart(2, "0") }}</span>
        <h3>{{ service.title }}</h3>
        <p>{{ service.description }}</p>
        <span class="service-row__mark" aria-hidden="true">↗</span>
      </article>
    </div>
  </section>
</template>
