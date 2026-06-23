<script setup lang="ts">
import { ref } from 'vue'
import { Plus, Minus, Quote, Star } from 'lucide-vue-next'
import faqImg from '../assets/faq.jpg'

const faqs = ref([
  {
    question: 'How often should I have an eye exam?',
    answer: 'Most adults should have a comprehensive eye exam every 1 to 2 years, depending on their age, risk factors, and whether they currently wear corrective lenses.',
    open: true
  },
  {
    question: 'What are the signs that I need glasses?',
    answer: 'Common signs include blurred vision, frequent headaches, eye strain, squinting, and difficulty seeing at night or while driving.',
    open: false
  },
  {
    question: 'Do you offer pediatric eye care?',
    answer: 'Yes, we specialize in eye care for children of all ages, ensuring their vision develops correctly for school and play.',
    open: false
  }
])

const testimonials = [
  {
    name: 'Robert Fox',
    role: 'Patient',
    text: 'The best eye care experience I have ever had. The staff is professional and the technology is top-notch.',
    rating: 5
  },
  {
    name: 'Jane Cooper',
    role: 'Patient',
    text: 'I love my new designer glasses! The fitting process was so thorough and helpful.',
    rating: 5
  }
]
</script>

<template>
  <section id="news" class="py-24 bg-white">
    <div class="section-container">
      <div class="flex flex-col lg:flex-row gap-16 mb-24">
        <!-- FAQ -->
        <div class="lg:w-1/2">
          <span class="text-primary font-bold tracking-widest uppercase text-sm mb-4 block">QUESTIONS</span>
          <h2 class="text-4xl mb-10">Frequently Asked Questions</h2>
          
          <div class="space-y-4">
            <div v-for="(faq, index) in faqs" :key="index" class="border border-slate-200 rounded-2xl overflow-hidden hover:border-primary transition-colors">
              <button @click="faq.open = !faq.open" class="w-full flex items-center justify-between p-6 text-left font-bold text-lg text-primary">
                {{ faq.question }}
                <Plus v-if="!faq.open" :size="20" />
                <Minus v-else :size="20" />
              </button>
              <div v-show="faq.open" class="p-6 pt-0 text-slate-600 leading-relaxed border-t border-slate-50">
                {{ faq.answer }}
              </div>
            </div>
          </div>
        </div>

        <!-- FAQ Image -->
        <div class="lg:w-1/2">
          <div class="relative group">
            <img :src="faqImg" alt="FAQ Consultation" class="rounded-3xl shadow-xl w-full h-[500px] object-cover" />
            <div class="absolute inset-0 bg-primary/20 rounded-3xl transition-opacity group-hover:opacity-0"></div>
          </div>
        </div>
      </div>

      <!-- Testimonials -->
      <div class="text-center">
        <span class="text-primary font-bold tracking-widest uppercase text-sm mb-4 block">TESTIMONIALS</span>
        <h2 class="text-4xl mb-16">What Our Patients Say</h2>
        
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <div v-for="t in testimonials" :key="t.name" class="bg-light p-10 rounded-3xl text-left relative overflow-hidden group">
            <Quote :size="80" class="absolute -top-4 -right-4 text-primary/5 group-hover:text-primary/10 transition-colors" />
            <div class="flex gap-1 mb-6">
              <Star v-for="i in 5" :key="i" :size="18" fill="currentColor" class="text-secondary" />
            </div>
            <p class="text-lg text-slate-700 mb-8 relative z-10 italic">"{{ t.text }}"</p>
            <div>
              <h4 class="font-bold text-xl">{{ t.name }}</h4>
              <p class="text-slate-500">{{ t.role }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
