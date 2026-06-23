<script setup lang="ts">
import { Check } from 'lucide-vue-next'

const plans = [
  {
    name: 'Basic',
    price: '39',
    features: ['Eye Examination', 'Standard Glasses', 'Contact Lens Fitting', '1 Year Warranty'],
    highlighted: false
  },
  {
    name: 'Standard',
    price: '69',
    features: ['Comprehensive Exam', 'Designer Glasses', 'Premium Lens Coating', '2 Year Warranty', 'Free Cleaning Kit'],
    highlighted: true
  },
  {
    name: 'Premium',
    price: '99',
    features: ['Advanced Eye Check', 'Brand Name Frames', 'Surgical Consult', 'Lifetime Warranty', 'VIP Support'],
    highlighted: false
  }
]
</script>

<template>
  <section id="pages" class="py-24 bg-white">
    <div class="section-container">
      <div class="text-center mb-16">
        <span class="text-primary font-bold tracking-widest uppercase text-sm mb-4 block">PRICING PLANS</span>
        <h2 class="text-4xl md:text-5xl mb-6">Great Prices We Offer</h2>
        <div class="w-20 h-1 bg-secondary mx-auto"></div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        <div v-for="plan in plans" :key="plan.name" 
          :class="[
            'card p-10 flex flex-col',
            plan.highlighted ? 'border-primary ring-2 ring-primary relative scale-105 z-10 shadow-2xl' : ''
          ]">
          <div v-if="plan.highlighted" class="absolute top-0 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-secondary text-primary px-4 py-1 rounded-full text-sm font-bold">
            Most Popular
          </div>
          
          <div class="mb-8">
            <h3 class="text-2xl mb-2">{{ plan.name }}</h3>
            <div class="flex items-baseline justify-center">
              <span class="text-2xl font-bold text-slate-400">$</span>
              <span class="text-6xl font-bold text-primary">{{ plan.price }}</span>
              <span class="text-slate-400">/mo</span>
            </div>
          </div>

          <ul class="space-y-4 mb-10 flex-grow text-left">
            <li v-for="feature in plan.features" :key="feature" class="flex items-center gap-3">
              <div class="w-5 h-5 bg-primary/10 rounded-full flex items-center justify-center">
                <Check :size="12" class="text-primary" />
              </div>
              <span class="text-slate-600">{{ feature }}</span>
            </li>
          </ul>

          <button :class="[
            'w-full py-3 rounded-lg font-bold transition-all',
            plan.highlighted ? 'bg-primary text-white hover:bg-primary/90 shadow-lg' : 'bg-slate-100 text-slate-800 hover:bg-primary hover:text-white'
          ]">
            Get Started Now
          </button>
        </div>
      </div>
    </div>
  </section>
</template>
