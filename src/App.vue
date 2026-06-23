<script setup lang="ts">
import Header from './components/Header.vue'
import Hero from './components/Hero.vue'
import Services from './components/Services.vue'
import About from './components/About.vue'
import Pricing from './components/Pricing.vue'
import Team from './components/Team.vue'
import Appointment from './components/Appointment.vue'
import FAQ from './components/FAQ.vue'
import Footer from './components/Footer.vue'
</script>

<template>
  <div class="min-h-screen flex flex-col">
    <Header />
    <main>
      <Hero />
      <Services />
      <About />
      <Pricing />
      <Team />
      <Appointment />
      <FAQ />
    </main>
    <Footer />
  </div>
</template>

<style>
/* Global smooth scroll and selections */
::selection {
  background-color: #ffde59;
  color: #004b7a;
}
</style>
