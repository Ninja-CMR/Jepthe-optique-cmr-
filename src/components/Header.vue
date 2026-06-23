<script setup lang="ts">
import { Phone, Mail, Facebook, Twitter, Instagram, Search, Calendar } from 'lucide-vue-next'
</script>

<template>
  <header class="w-full">
    <!-- Top Bar -->
    <div class="bg-primary text-white py-2 hidden lg:block">
      <div class="section-container flex justify-between items-center text-sm">
        <div class="flex gap-6">
          <a href="tel:+1234567890" class="flex items-center gap-2 hover:text-secondary transition-colors">
            <Phone :size="16" /> +123 456 7890
          </a>
          <a href="mailto:info@optique.com" class="flex items-center gap-2 hover:text-secondary transition-colors">
            <Mail :size="16" /> info@optique.com
          </a>
        </div>
        <div class="flex items-center gap-4">
          <span class="mr-2">Follow Us:</span>
          <div class="flex gap-3">
            <a href="#" class="hover:text-secondary transition-colors"><Facebook :size="16" /></a>
            <a href="#" class="hover:text-secondary transition-colors"><Twitter :size="16" /></a>
            <a href="#" class="hover:text-secondary transition-colors"><Instagram :size="16" /></a>
          </div>
        </div>
      </div>
    </div>

    <!-- Main Navbar -->
    <nav class="bg-white border-b border-slate-100 sticky top-0 z-50 shadow-sm">
      <div class="section-container py-4 flex justify-between items-center">
        <!-- Logo -->
        <div class="flex items-center gap-2">
          <div class="bg-primary p-2 rounded-lg">
            <div class="w-8 h-8 rounded-full border-4 border-secondary flex items-center justify-center">
              <div class="w-2 h-2 bg-secondary rounded-full"></div>
            </div>
          </div>
          <span class="text-2xl font-poppins font-bold bg-gradient-to-r from-primary to-primary bg-clip-text text-transparent">
            Optique
          </span>
        </div>

        <!-- Menu -->
        <div class="hidden md:flex items-center gap-8 font-medium">
          <a href="#home" class="text-primary hover:text-primary/80 transition-colors">Home</a>
          <a href="#about" class="hover:text-primary transition-colors">About</a>
          <a href="#services" class="hover:text-primary transition-colors">Services</a>
          <a href="#pages" class="hover:text-primary transition-colors">Pages</a>
          <a href="#news" class="hover:text-primary transition-colors">News</a>
          <a href="#contact" class="hover:text-primary transition-colors">Contact</a>
        </div>

        <!-- Call to Action -->
        <div class="flex items-center gap-4">
          <button class="p-2 hover:bg-slate-100 rounded-full transition-colors hidden sm:block">
            <Search :size="20" class="text-slate-600" />
          </button>
          <a href="#appointment" class="btn-primary flex items-center gap-2 text-xs sm:text-sm lg:text-base px-3 py-2 sm:px-6 sm:py-3 lg:px-8 whitespace-nowrap">
            <Calendar :size="16" class="sm:w-4.5 sm:h-4.5" /> 
            <span class="hidden sm:inline">Get Appointment</span>
            <span class="sm:hidden">Appointment</span>
          </a>
        </div>
      </div>
    </nav>
  </header>
</template>
