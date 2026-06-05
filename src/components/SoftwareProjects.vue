<script setup>
const proyectos = [
  {
    titulo: "NutriTrack",
    rol: "Full Stack Developer",
    descripcion: "SPA para la gestión de expedientes clínicos y consultas. Construí una arquitectura backend con Spring Boot y PostgreSQL incorporando autenticación JWT, e implementé pipelines CI/CD con GitHub Actions para automatizar despliegues.",
    tecnologias: ["Vue 3", "Spring Boot", "PostgreSQL", "GitHub Actions"],
    imagen: "/img/nutritrack-dashboard.png",
    invertir: false
  },
  {
    titulo: "PWA Finanzas Personales",
    rol: "Frontend Developer",
    descripcion: "Aplicación Web Progresiva para la administración de ingresos y gastos personales. Desarrollada bajo un estricto enfoque mobile-first, alcanzando una puntuación superior a 95 en Google Lighthouse e implementando optimizaciones que redujeron la carga inicial en 35%.",
    tecnologias: ["Vue 3", "Tailwind CSS", "PWA", "Mobile First"],
    imagen: "/img/finanzas-mobile.png",
    invertir: true
  },
  {
    titulo: "VIXA - Sitio Corporativo",
    rol: "Frontend Developer & UI",
    descripcion: "Desarrollo y maquetación del sitio web oficial para Vidrios y Procesos. Implementación de una interfaz responsiva orientada a la presencia digital del negocio, integrando una optimización gráfica de la identidad visual.",
    tecnologias: ["Frontend", "UI/UX", "Diseño Web"],
    imagen: "/img/vixa-web.png",
    invertir: false
  }
];
</script>

<template>
  <section id="proyectos" class="bg-slate-950 py-24 px-6 sm:px-12 lg:px-24">
    <div class="max-w-6xl mx-auto">
      <h3 class="text-3xl md:text-4xl font-bold text-slate-100 mb-16 text-center">Proyectos Destacados</h3>

      <div class="space-y-24">
        <div v-for="(proyecto, index) in proyectos" :key="index" 
             class="flex flex-col md:flex-row items-center gap-10 lg:gap-16"
             :class="{ 'md:flex-row-reverse': proyecto.invertir }">
          
          <div class="w-full md:w-1/2">
<div class="relative w-full h-80 lg:h-[400px] rounded-2xl border border-slate-700/50 bg-gradient-to-b from-slate-800 to-slate-900 shadow-2xl flex items-center justify-center p-6 lg:p-10 group transition-all duration-300 hover:border-blue-500/30 hover:shadow-blue-900/20">
  
  <img :src="proyecto.imagen" :alt="proyecto.titulo" class="w-full h-full object-contain drop-shadow-2xl transition-transform duration-500 group-hover:scale-105" />

</div>
          </div>

          <div class="w-full md:w-1/2 flex flex-col justify-center">
            <span class="text-blue-400 font-semibold tracking-wide text-sm mb-2 uppercase">{{ proyecto.rol }}</span>
            <h4 class="text-2xl lg:text-3xl font-bold text-white mb-4">{{ proyecto.titulo }}</h4>
            <p class="text-slate-400 text-base lg:text-lg mb-6 leading-relaxed">
              {{ proyecto.descripcion }}
            </p>
            <div class="flex flex-wrap gap-2">
              <span v-for="tech in proyecto.tecnologias" :key="tech" class="text-sm bg-slate-900 text-slate-300 px-4 py-1.5 rounded-full border border-slate-700 shadow-sm">
                {{ tech }}
              </span>
            </div>
          </div>
          
        </div>
      </div>
    </div>
  </section>
</template>