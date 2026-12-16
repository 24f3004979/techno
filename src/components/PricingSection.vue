<script setup>
const packages = [
  {
    eyebrow: "01 / GET ONLINE",
    symbol: "↗",
    name: "Static website",
    description: "A polished, fast-loading home for your business and the information customers need.",
    price: "5,000",
    priceNote: "one-time",
    features: [
      "Business information and key pages",
      "Responsive, static build",
      "Simple, focused design",
    ],
    link: "A simple start",
  },
  {
    eyebrow: "02 / STAY CURRENT",
    symbol: "✳",
    name: "Website + announcements",
    description: "A static website, with a monthly update option to keep your announcements fresh.",
    price: "5,000",
    priceNote: "website build",
    addon: {
      price: "+ ₹500 / month",
      description: "Up to 10 announcement updates per month",
    },
    features: [
      "Everything in Static website",
      "Announcement update service",
      "Updates handled for you",
    ],
    link: "Keep things fresh",
    featured: true,
  },
  {
    eyebrow: "03 / CONNECT THE PIECES",
    symbol: "⌘",
    name: "End-to-end foundation",
    description: "A connected front-end and back-end for your essential product and data flow.",
    price: "30,000",
    priceNote: "one-time",
    features: [
      "Front-end and back-end build",
      "Basic data flow",
      "Foundational implementation",
    ],
    link: "Build the foundation",
  },
  {
    eyebrow: "04 / BUILD FOR WHAT’S NEXT",
    symbol: "✳",
    name: "Ultimate",
    description: "A broader digital system, designed around your operations and future growth.",
    price: "2 lakh",
    priceNote: "starting price",
    features: [
      "Front-end, back-end, and data control",
      "Internal workflow automation",
      "AI / ML support where it fits",
      "Dedicated developer support for 6 months",
    ],
    link: "Plan a bigger build",
    ultimate: true,
  },
];
</script>

<template>
  <section class="pricing section-wrap" id="pricing" aria-labelledby="pricing-title">
    <div class="pricing__intro">
      <div class="section-label"><span class="mono">03</span><span>WAYS TO WORK TOGETHER</span></div>
      <h2 id="pricing-title">A clear place<br />to <span>start.</span></h2>
      <p>Transparent starting prices, matched to the size of the job. We’ll agree the scope before work begins.</p>
      <span class="pricing__currency mono">ALL PRICES IN INR · ₹</span>
    </div>
    <div class="price-cards">
      <article
        v-for="item in packages"
        :key="item.name"
        class="price-card"
        :class="{
          'price-card--feature': item.featured,
          'price-card--ultimate': item.ultimate,
        }"
      >
        <div class="price-card__top">
          <span class="mono">{{ item.eyebrow }}</span>
          <span class="price-card__symbol" aria-hidden="true">{{ item.symbol }}</span>
        </div>
        <h3>{{ item.name }}</h3>
        <p class="price-card__description">{{ item.description }}</p>
        <p class="price-card__price"><span>₹</span>{{ item.price }} <small>{{ item.priceNote }}</small></p>
        <div v-if="item.addon" class="price-card__addon">
          <strong>{{ item.addon.price }}</strong><span>{{ item.addon.description }}</span>
        </div>
        <ul>
          <li v-for="feature in item.features" :key="feature">{{ feature }}</li>
        </ul>
        <a class="price-card__link" href="#next-step">{{ item.link }} <span aria-hidden="true">↘</span></a>
      </article>
    </div>
    <p class="pricing__fineprint">Final scope, timelines, and any ongoing support are agreed before the project starts.</p>
  </section>
</template>
