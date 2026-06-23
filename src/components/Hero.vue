<script setup lang="ts">
import { ChevronRight } from 'lucide-vue-next'
import girlImg from '../assets/girl-img.png'
</script>

<template>
  <section id="home" class="relative hero-pattern overflow-hidden pt-20 lg:pt-32 pb-20 lg:pb-0">
    <!-- Abstract background shapes -->
    <div class="absolute top-0 right-0 w-1/2 h-full bg-primary-light mix-blend-overlay opacity-20 pointer-events-none"></div>
    <div class="absolute -bottom-24 -left-24 w-96 h-96 bg-secondary rounded-full filter blur-3xl opacity-10 pointer-events-none"></div>

    <div class="section-container relative z-10 flex flex-col lg:flex-row items-center gap-12">
      <!-- Text Content -->
      <div class="lg:w-1/2 text-center lg:text-left">
        <span class="inline-block py-1 px-4 bg-secondary/20 text-secondary rounded-full text-sm font-semibold mb-4 border border-secondary/30">
          WE CARE ABOUT YOUR VISION
        </span>
        <h1 class="text-4xl md:text-5xl lg:text-7xl text-white mb-6 leading-tight">
          Obtain <span class="text-secondary tracking-tight">Eye Care</span> Solutions <br class="hidden lg:block"> From Specialists
        </h1>
        <p class="text-slate-300 text-lg mb-10 max-w-xl mx-auto lg:mx-0">
          Providing exceptional eye care services for all ages. Our team of experts is dedicated to ensuring your vision is clear and healthy.
        </p>
        
        <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
          <a href="#appointment" class="btn-primary flex justify-center items-center gap-2">
            Get Appointment <ChevronRight :size="20" />
          </a>
          <a href="#services" class="btn-outline flex justify-center items-center gap-2">
            See All Services
          </a>
        </div>
      </div>

      <!-- Image Content -->
      <div class="lg:w-1/2 relative lg:self-end">
        <div class="relative z-10">
          <img :src="girlImg" alt="Eye Care Professional" class="w-full h-auto max-w-2xl mx-auto drop-shadow-2xl" />
        </div>
        
        <!-- Decoration dots -->
        <div class="absolute -top-10 -right-10 w-40 h-40 bg-checkered opacity-20 hidden lg:block"></div>
      </div>
    </div>
  </section>
</template>
