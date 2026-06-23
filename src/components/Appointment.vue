<script setup lang="ts">
import { ref } from 'vue'
import { CheckCircle } from 'lucide-vue-next'
import scheduleImg from '../assets/schedule.jpg'

const form = ref({
  name: '',
  email: '',
  phone: '',
  service: '',
  date: '',
  message: ''
})

const submitted = ref(false)

const handleSubmit = () => {
  // Simulate submission
  submitted.value = true
  setTimeout(() => {
    submitted.value = false
    form.value = { name: '', email: '', phone: '', service: '', date: '', message: '' }
  }, 5000)
}
</script>

<template>
  <section id="appointment" class="py-24 relative overflow-hidden">
    <!-- Background Image with Overlay -->
    <div class="absolute inset-0 z-0">
      <img :src="scheduleImg" alt="Medical Schedule" class="w-full h-full object-cover" />
      <div class="absolute inset-0 bg-primary/90"></div>
    </div>

    <div class="section-container relative z-10">
      <div class="flex flex-col lg:flex-row items-center gap-16">
        <!-- Content -->
        <div class="lg:w-1/2 text-white">
          <span class="text-secondary font-bold tracking-widest uppercase text-sm mb-4 block">BOOKING</span>
          <h2 class="text-4xl md:text-5xl text-white mb-6">Book Appointment for Consultation</h2>
          <p class="text-slate-300 text-lg mb-8">
            Schedule your visit today and experience the best in eye care. Fill out the form and our team will get back to you within 24 hours to confirm your appointment.
          </p>
          
          <div class="flex items-center gap-6 p-6 bg-white/10 rounded-2xl backdrop-blur-md border border-white/20">
            <div class="w-16 h-16 bg-secondary text-primary rounded-full flex items-center justify-center flex-shrink-0">
               <span class="text-2xl font-bold">24/7</span>
            </div>
            <div>
              <h4 class="text-xl font-bold mb-1">Emergency Support</h4>
              <p class="text-slate-300">Available all day for urgent eye care needs.</p>
            </div>
          </div>
        </div>

        <!-- Form -->
        <div class="lg:w-1/2 w-full">
          <div class="bg-white p-8 lg:p-12 rounded-3xl shadow-2xl">
            <div v-if="submitted" class="text-center py-12">
              <CheckCircle :size="64" class="text-green-500 mx-auto mb-4" />
              <h3 class="text-2xl font-bold mb-2">Request Sent!</h3>
              <p class="text-slate-600">Thank you for your request. We will contact you soon.</p>
            </div>
            
            <form v-else @submit.prevent="handleSubmit" class="space-y-6">
              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div>
                  <label class="block text-sm font-semibold text-slate-700 mb-2">Full Name</label>
                  <input v-model="form.name" type="text" placeholder="John Doe" required
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none transition-all" />
                </div>
                <div>
                  <label class="block text-sm font-semibold text-slate-700 mb-2">Email Address</label>
                  <input v-model="form.email" type="email" placeholder="john@example.com" required
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none transition-all" />
                </div>
              </div>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div>
                  <label class="block text-sm font-semibold text-slate-700 mb-2">Phone Number</label>
                  <input v-model="form.phone" type="tel" placeholder="+1 (234) 567-890" required
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none transition-all" />
                </div>
                <div>
                  <label class="block text-sm font-semibold text-slate-700 mb-2">Select Service</label>
                  <select v-model="form.service" required
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none transition-all appearance-none bg-white">
                    <option value="" disabled>Choose a service</option>
                    <option>Eye Examination</option>
                    <option>Contact Lens Fitting</option>
                    <option>Eye Surgery</option>
                    <option>Vision Therapy</option>
                  </select>
                </div>
              </div>

              <div>
                <label class="block text-sm font-semibold text-slate-700 mb-2">Preferred Date</label>
                <input v-model="form.date" type="date" required
                  class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none transition-all" />
              </div>

              <div>
                <label class="block text-sm font-semibold text-slate-700 mb-2">Message (Optional)</label>
                <textarea v-model="form.message" rows="3" placeholder="How can we help you?"
                  class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none transition-all resize-none"></textarea>
              </div>

              <button type="submit" class="btn-primary w-full shadow-lg shadow-secondary/20">
                Book Appointment Now
              </button>
            </form>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
