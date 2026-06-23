<script setup lang="ts">
import { MapPin, Phone, Mail, Facebook, Twitter, Instagram, Send } from 'lucide-vue-next'
</script>

<template>
  <footer class="bg-primary text-white">
    <!-- Newsletter Bar -->
    <div class="bg-secondary py-10">
      <div class="section-container flex flex-col lg:flex-row justify-between items-center gap-8">
        <div class="text-primary max-w-md">
          <h3 class="text-2xl font-bold mb-2">Subscribe to our Newsletter</h3>
          <p class="text-primary/80">Stay updated with the latest news, offers and eye care tips from our experts.</p>
        </div>
        <form class="flex w-full lg:w-auto max-w-lg gap-2">
          <input type="email" placeholder="Your Email Address" required
            class="flex-grow px-6 py-4 rounded-xl bg-white text-primary outline-none focus:ring-2 focus:ring-primary/20" />
          <button type="submit" class="bg-primary text-white p-4 rounded-xl hover:bg-primary/90 transition-all flex items-center justify-center">
            <Send :size="20" />
          </button>
        </form>
      </div>
    </div>

    <!-- Main Footer -->
    <div class="py-20">
      <div class="section-container grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12">
        <!-- Brand -->
        <div class="space-y-6">
          <div class="flex items-center gap-2">
            <div class="bg-white p-2 rounded-lg">
              <div class="w-8 h-8 rounded-full border-4 border-primary flex items-center justify-center">
                <div class="w-2 h-2 bg-primary rounded-full"></div>
              </div>
            </div>
            <span class="text-2xl font-poppins font-bold">
              Optique
            </span>
          </div>
          <p class="text-slate-400 leading-relaxed">
            Leading the way in personalized eye care. We combine expertise with advanced technology to protect your vision.
          </p>
          <div class="flex gap-4">
            <a href="#" class="w-10 h-10 rounded-full border border-white/10 flex items-center justify-center hover:bg-secondary hover:text-primary transition-all">
              <Facebook :size="18" />
            </a>
            <a href="#" class="w-10 h-10 rounded-full border border-white/10 flex items-center justify-center hover:bg-secondary hover:text-primary transition-all">
              <Twitter :size="18" />
            </a>
            <a href="#" class="w-10 h-10 rounded-full border border-white/10 flex items-center justify-center hover:bg-secondary hover:text-primary transition-all">
              <Instagram :size="18" />
            </a>
          </div>
        </div>

        <!-- Links -->
        <div>
          <h4 class="text-xl font-bold mb-8 border-b border-white/10 pb-4">Useful Links</h4>
          <ul class="space-y-4">
            <li><a href="#about" class="text-slate-400 hover:text-secondary transition-colors">About Us</a></li>
            <li><a href="#services" class="text-slate-400 hover:text-secondary transition-colors">Our Services</a></li>
            <li><a href="#team" class="text-slate-400 hover:text-secondary transition-colors">Our Professionals</a></li>
            <li><a href="#appointment" class="text-slate-400 hover:text-secondary transition-colors">Book Appointment</a></li>
            <li><a href="#news" class="text-slate-400 hover:text-secondary transition-colors">Recent News</a></li>
          </ul>
        </div>

        <!-- Services -->
        <div>
          <h4 class="text-xl font-bold mb-8 border-b border-white/10 pb-4">Our Services</h4>
          <ul class="space-y-4">
            <li><a href="#" class="text-slate-400 hover:text-secondary transition-colors">Eye Examination</a></li>
            <li><a href="#" class="text-slate-400 hover:text-secondary transition-colors">Contact Lens Fitting</a></li>
            <li><a href="#" class="text-slate-400 hover:text-secondary transition-colors">Eye Surgery</a></li>
            <li><a href="#" class="text-slate-400 hover:text-secondary transition-colors">Vision Therapy</a></li>
            <li><a href="#" class="text-slate-400 hover:text-secondary transition-colors">Pediatric Care</a></li>
          </ul>
        </div>

        <!-- Contact Info -->
        <div id="contact">
          <h4 class="text-xl font-bold mb-8 border-b border-white/10 pb-4">Contact Info</h4>
          <ul class="space-y-6">
            <li class="flex gap-4">
              <div class="flex-shrink-0 w-10 h-10 rounded-lg bg-white/5 flex items-center justify-center text-secondary">
                <MapPin :size="20" />
              </div>
              <span class="text-slate-400">123 Vision Street, Suite 500<br>New York, NY 10001</span>
            </li>
            <li class="flex gap-4">
              <div class="flex-shrink-0 w-10 h-10 rounded-lg bg-white/5 flex items-center justify-center text-secondary">
                <Phone :size="20" />
              </div>
              <span class="text-slate-400">+1 234 567 8901</span>
            </li>
            <li class="flex gap-4">
              <div class="flex-shrink-0 w-10 h-10 rounded-lg bg-white/5 flex items-center justify-center text-secondary">
                <Mail :size="20" />
              </div>
              <span class="text-slate-400">support@optique.com</span>
            </li>
          </ul>
        </div>
      </div>
    </div>

    <!-- Bottom Bar -->
    <div class="bg-black/20 py-6 border-t border-white/5">
      <div class="section-container flex flex-col md:flex-row justify-between items-center gap-4 text-slate-500 text-sm">
        <p>&copy; 2024 Optique. All rights reserved.</p>
        <div class="flex gap-6">
          <a href="#" class="hover:text-white transition-colors">Privacy Policy</a>
          <a href="#" class="hover:text-white transition-colors">Terms of Service</a>
        </div>
      </div>
    </div>
  </footer>
</template>
