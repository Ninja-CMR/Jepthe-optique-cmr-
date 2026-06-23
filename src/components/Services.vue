<script setup lang="ts">
import { Scan, Eye, Activity, Scissors, ArrowRight } from 'lucide-vue-next'

const services = [
  {
    icon: Scan,
    title: 'Eye Exam',
    desc: 'Comprehensive eye examinations using state-of-the-art technology to ensure early detection of any vision issues.'
  },
  {
    icon: Eye,
    title: 'Contact Lens',
    desc: 'Expert fitting and guidance for all types of contact lenses to provide comfort and clear vision all day long.'
  },
  {
    icon: Scissors,
    title: 'Eye Surgery',
    desc: 'Specialized eye surgery solutions performed by experienced professionals for critical eye conditions.'
  },
  {
    icon: Activity,
    title: 'Vision Therapy',
    desc: 'Non-surgical treatments to improve vision skills, eye coordination, and overall visual performance.'
  }
]
</script>

<template>
  <section id="services" class="py-24 bg-white">
    <div class="section-container">
      <div class="text-center mb-16">
        <span class="text-primary font-bold tracking-widest uppercase text-sm mb-4 block">OUR SERVICES</span>
        <h2 class="text-4xl md:text-5xl mb-6">We Provide Best Services</h2>
        <div class="w-20 h-1 bg-secondary mx-auto"></div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
        <div v-for="service in services" :key="service.title" class="card text-center flex flex-col items-center">
          <div class="w-20 h-20 bg-primary/5 rounded-full flex items-center justify-center mb-6 group-hover:bg-primary transition-colors">
            <component :is="service.icon" :size="36" class="text-primary group-hover:text-white" />
          </div>
          <h3 class="text-xl mb-4 transition-colors group-hover:text-primary">{{ service.title }}</h3>
          <p class="text-slate-500 mb-6 flex-grow">{{ service.desc }}</p>
          <a href="#" class="flex items-center gap-2 text-primary font-bold hover:gap-4 transition-all">
            Read More <ArrowRight :size="16" />
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
@reference "../style.css";

.card:hover .text-primary {
  @apply text-white;
}
.card:hover h3 {
  @apply text-primary;
}
</style>
