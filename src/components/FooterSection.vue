<script setup>
// FooterSection.vue
const anioActual = new Date().getFullYear();
</script>

<template>
  <footer class="bg-slate-950 py-8 px-6 border-t border-slate-900">
    <div class="max-w-6xl mx-auto flex flex-col md:flex-row justify-between items-center gap-4">
      <div class="text-slate-500 text-sm">
        &copy; {{ anioActual }} Carlos Hernández. Todos los derechos reservados.
      </div>
      
      <div class="flex space-x-6 text-sm">
        <a href="https://github.com/carloshr1098" target="_blank" class="text-slate-400 hover:text-blue-400 transition-colors">
          GitHub
        </a>
        <a href="mailto:carloshr1098@gmail.com" class="text-slate-400 hover:text-blue-400 transition-colors">
          carloshr1098@gmail.com
        </a>
      </div>
      
      <div class="text-slate-600 text-xs">
        Construido con Vue 3 & Tailwind CSS
      </div>
    </div>
  </footer>
</template>