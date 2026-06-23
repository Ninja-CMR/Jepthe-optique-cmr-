<script setup lang="ts">
import { Facebook, Twitter, Instagram } from 'lucide-vue-next'
import team1 from '../assets/team-1-1.jpg'
import team2 from '../assets/team-img-2.jpg'
import team3 from '../assets/team-3-1.jpg'

const specialists = [
  {
    name: 'Dr. James Wilson',
    role: 'Senior Optometrist',
    image: team1
  },
  {
    name: 'Dr. Sarah Johnson',
    role: 'Ophthalmologist',
    image: team2
  },
  {
    name: 'Dr. Michael Chen',
    role: 'Vision Therapist',
    image: team3
  }
]
</script>

<template>
  <section id="team" class="py-24 bg-light">
    <div class="section-container">
      <div class="text-center mb-16">
        <span class="text-primary font-bold tracking-widest uppercase text-sm mb-4 block">OUR EXPERTS</span>
        <h2 class="text-4xl md:text-5xl mb-6">Meet Our Professionals</h2>
        <div class="w-20 h-1 bg-secondary mx-auto"></div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-12">
        <div v-for="member in specialists" :key="member.name" class="group">
          <div class="relative overflow-hidden rounded-2xl aspect-[4/5] mb-6">
            <img :src="member.image" :alt="member.name" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-500 group-hover:scale-110" />
            
            <!-- Social Overlays -->
            <div class="absolute bottom-0 left-0 right-0 p-6 translate-y-full group-hover:translate-y-0 transition-transform duration-500 bg-gradient-to-t from-primary/90 to-transparent">
              <div class="flex justify-center gap-4">
                <a href="#" class="w-10 h-10 bg-white/20 hover:bg-secondary text-white hover:text-primary rounded-full flex items-center justify-center backdrop-blur-sm transition-colors">
                  <Facebook :size="18" />
                </a>
                <a href="#" class="w-10 h-10 bg-white/20 hover:bg-secondary text-white hover:text-primary rounded-full flex items-center justify-center backdrop-blur-sm transition-colors">
                  <Twitter :size="18" />
                </a>
                <a href="#" class="w-10 h-10 bg-white/20 hover:bg-secondary text-white hover:text-primary rounded-full flex items-center justify-center backdrop-blur-sm transition-colors">
                  <Instagram :size="18" />
                </a>
              </div>
            </div>
          </div>
          
          <div class="text-center">
            <h3 class="text-2xl mb-1 group-hover:text-primary transition-colors">{{ member.name }}</h3>
            <p class="text-slate-500 font-medium">{{ member.role }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
