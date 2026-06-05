<script setup>
import HeroSection from './components/HeroSection.vue'
import SoftwareProjects from './components/SoftwareProjects.vue'
import ContactForm from './components/ContactForm.vue'
import FooterSection from './components/FooterSection.vue'
</script>

<template>
  <main class="min-h-screen bg-slate-950 font-sans selection:bg-blue-500 selection:text-white">
    <HeroSection />
    <SoftwareProjects />
    <ContactForm />
    <FooterSection />
  </main>
</template>