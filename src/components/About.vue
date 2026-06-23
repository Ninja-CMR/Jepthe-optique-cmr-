<script setup lang="ts">
import { CheckCircle2 } from 'lucide-vue-next'
import aboutLeft from '../assets/abiut-left.jpg'
import aboutRight from '../assets/abiut-left1.jpg'

const features = [
  'Modern Eye Examination Technology',
  'Expert Vision Care Professionals',
  'Quality Contact Lenses & Glasses',
  'Advanced Surgical Procedures'
]

const stats = [
  { value: '35+', label: 'Years Experience' },
  { value: '450+', label: 'Happy Clients' },
  { value: '100%', label: 'Success Rate' }
]
</script>

<template>
  <section id="about" class="py-24 bg-light overflow-hidden">
    <div class="section-container">
      <div class="flex flex-col lg:flex-row items-center gap-16">
        <!-- Images -->
        <div class="lg:w-1/2 relative">
          <div class="flex gap-4">
            <div class="mt-12">
              <img :src="aboutLeft" alt="Clinic Interior" class="rounded-2xl shadow-xl w-64 h-80 object-cover" />
            </div>
            <div>
              <img :src="aboutRight" alt="Optician at work" class="rounded-2xl shadow-xl w-64 h-80 object-cover" />
            </div>
          </div>
          <!-- Decorative circle -->
          <div class="absolute -bottom-6 -left-6 w-24 h-24 bg-secondary rounded-full flex items-center justify-center p-4">
             <span class="text-primary font-bold text-center leading-tight">50+ Years</span>
          </div>
        </div>

        <!-- Content -->
        <div class="lg:w-1/2">
          <span class="text-primary font-bold tracking-widest uppercase text-sm mb-4 block">ABOUT OUR CLINIC</span>
          <h2 class="text-4xl md:text-5xl mb-6">We Provide Best Solutions For Your Eyes</h2>
          <p class="text-slate-600 mb-8 text-lg">
            Our clinic is equipped with the latest diagnostic technology and staffed by world-class specialists. We are committed to providing the highest quality eye care tailored to each patient's needs.
          </p>

          <ul class="space-y-4 mb-10">
            <li v-for="feature in features" :key="feature" class="flex items-center gap-3 text-slate-800 font-medium">
              <CheckCircle2 class="text-primary" :size="20" /> {{ feature }}
            </li>
          </ul>

          <a href="#" class="btn-primary inline-block">Read More About Us</a>
        </div>
      </div>
    </div>

    <!-- Experience Banner -->
    <div class="mt-24 py-16 bg-primary relative">
       <div class="absolute inset-0 opacity-10 bg-checkered"></div>
       <div class="section-container relative z-10 flex flex-col md:flex-row justify-around items-center gap-12 text-white">
          <div v-for="stat in stats" :key="stat.label" class="text-center group">
            <div class="text-5xl lg:text-6xl font-bold text-secondary mb-2 transition-transform group-hover:scale-110">{{ stat.value }}</div>
            <div class="text-slate-300 font-medium uppercase tracking-wider">{{ stat.label }}</div>
          </div>
       </div>
    </div>
  </section>
</template>
