<template>
  <section class="hero page-grid" aria-labelledby="hero-title">
    <div class="hero__copy">
      <p class="eyebrow">
        <span class="status-dot"></span> Independent tech partner
        <span class="eyebrow__location">— built around your business</span>
      </p>
      <h1 id="hero-title">Make your next move <span class="highlight">make sense.</span></h1>
      <p class="hero__intro">
        From a sharp first website to the systems behind your business,
        Techno-Braj turns technical needs into practical, well-made work.
      </p>
      <div class="hero__actions">
        <a class="button button--dark" href="#pricing">Explore the packages <span aria-hidden="true">↓</span></a>
        <a class="text-link" href="#approach">How we work <span aria-hidden="true">↘</span></a>
      </div>
      <p class="hero__note"><span class="mono">01 / 04</span> Clear scope. Considered build. Useful tech.</p>
    </div>

    <div class="hero-art" aria-label="A simple diagram showing an idea becoming a useful digital product">
      <div class="hero-art__topline">
        <span class="mono">THE WORK, IN THREE PARTS</span>
        <span class="hero-art__asterisk" aria-hidden="true">✳</span>
      </div>
      <div class="flow">
        <div class="flow-step">
          <span class="flow-step__number mono">01</span>
          <span class="flow-step__name">Understand</span>
          <span class="flow-step__detail">Start with the real need.</span>
        </div>
        <span class="flow__connector" aria-hidden="true"></span>
        <div class="flow-step flow-step--active">
          <span class="flow-step__number mono">02</span>
          <span class="flow-step__name">Build</span>
          <span class="flow-step__detail">Keep it clear and capable.</span>
        </div>
        <span class="flow__connector" aria-hidden="true"></span>
        <div class="flow-step">
          <span class="flow-step__number mono">03</span>
          <span class="flow-step__name">Grow</span>
          <span class="flow-step__detail">Make room for what’s next.</span>
        </div>
      </div>
      <div class="hero-art__footer">
        <span>GOOD TECHNOLOGY<br />SHOULD FEEL OBVIOUS.</span>
        <span class="hero-art__arrow" aria-hidden="true">↗</span>
      </div>
      <span class="hero-art__index mono" aria-hidden="true">TB—001</span>
    </div>
  </section>
  <div class="ticker" aria-label="Technology services">
    <div class="ticker__inner">
      <template v-for="label in ['WEB DESIGN', 'DEVELOPMENT', 'DATA & WORKFLOWS', 'THOUGHTFUL AI']" :key="label">
        <span>{{ label }}</span><b aria-hidden="true">✳</b>
      </template>
      <template v-for="(label, index) in ['WEB DESIGN', 'DEVELOPMENT', 'DATA & WORKFLOWS', 'THOUGHTFUL AI']" :key="`duplicate-${index}`">
        <span aria-hidden="true">{{ label }}</span><b aria-hidden="true">✳</b>
      </template>
    </div>
  </div>
</template>
