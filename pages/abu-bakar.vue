<template>
  <div class="antialiased">
    <canvas id="hero-canvas"></canvas>

    <div class="content-container">
      <!-- Header -->
      <header class="fixed top-0 left-0 right-0 z-50">
        <div class="container mx-auto px-6 py-4">
          <div class="glass-card flex justify-between items-center px-6 py-3">
            <a href="#" class="text-xl font-bold text-white">Abu Bakar</a>
            <nav class="hidden md:flex space-x-8">
              <a href="#about" class="hover:text-amber-400 transition-colors">About</a>
              <a href="#experience" class="hover:text-amber-400 transition-colors">Experience</a>
              <a href="#projects" class="hover:text-amber-400 transition-colors">Projects</a>
              <a href="#skills" class="hover:text-amber-400 transition-colors">Skills</a>
              <a href="#contact" class="hover:text-amber-400 transition-colors">Contact</a>
            </nav>
            <button @click="mobileMenuOpen = !mobileMenuOpen" class="md:hidden text-white focus:outline-none">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
            </button>
          </div>
        </div>
        <!-- Mobile Menu -->
        <div v-if="mobileMenuOpen" class="md:hidden px-6 pb-4 mt-2">
            <div class="glass-card p-4">
                <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-center hover:text-amber-400 transition-colors">About</a>
                <a href="#experience" @click="mobileMenuOpen = false" class="block py-2 text-center hover:text-amber-400 transition-colors">Experience</a>
                <a href="#projects" @click="mobileMenuOpen = false" class="block py-2 text-center hover:text-amber-400 transition-colors">Projects</a>
                <a href="#skills" @click="mobileMenuOpen = false" class="block py-2 text-center hover:text-amber-400 transition-colors">Skills</a>
                <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-center hover:text-amber-400 transition-colors">Contact</a>
            </div>
        </div>
      </header>

      <main class="container mx-auto px-6">
        <!-- Hero Section -->
        <section id="hero" class="min-h-screen flex flex-col items-center justify-center text-center">
          <h1 class="text-4xl md:text-6xl font-extrabold text-slate-100 leading-tight">
            Performance Marketer & <br/> <span class="brand-gradient-text">Growth Strategist</span>
          </h1>
          <p class="mt-6 text-lg md:text-xl max-w-3xl text-amber-100/80">
            I architect data-driven marketing campaigns that scale revenue and maximize ROI.
          </p>
          <div class="mt-10">
            <a href="#projects" class="px-8 py-4 rounded-md brand-gradient-bg text-white font-semibold glow-button transition-shadow duration-300 hover:shadow-amber-400/50">
              Explore My Work
            </a>
          </div>
        </section>

        <!-- About Me Section -->
        <section id="about" class="py-24 md:py-32 scroll-animate" ref="aboutSection">
          <div class="glass-card p-8 md:p-12">
            <div class="grid md:grid-cols-3 gap-12 items-center">
              <div class="md:col-span-1 flex justify-center">
                <img 
                  src="https://placehold.co/400x400/0D0D1A/FF7A00?text=Avatar" 
                  alt="Your Friend's Name" 
                  class="rounded-full w-48 h-48 md:w-64 md:h-64 object-cover border-4 border-amber-500/50 shadow-2xl shadow-amber-500/20"
                  onerror="this.onerror=null;this.src='https://placehold.co/400x400/0D0D1A/FFFFFF?text=Avatar';"
                >
              </div>
              <div class="md:col-span-2">
                <h2 class="text-3xl font-bold brand-gradient-text mb-4">I build growth engines.</h2>
                <div class="space-y-4 text-slate-300">
                  <p>
                    As a performance marketer, I don't just run ads—I engineer scalable systems for customer acquisition. My approach combines strategic foresight with analytical precision.
                  </p>
                  <p>
                    I specialize in dissecting the entire marketing funnel, from attribution modeling and tech stack integration to campaign optimization and data analysis. I thrive on translating complex data into clear, actionable strategies that drive revenue and systematically cut acquisition costs.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Experience Section -->
        <section id="experience" class="py-24 md:py-32 scroll-animate" ref="experienceSection">
             <h2 class="text-3xl font-bold brand-gradient-text mb-16 text-center">Professional Journey</h2>
             <div class="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
                <div class="md:col-span-2">
                    <h3 class="text-2xl font-bold text-slate-100 mb-8">Professional Experience</h3>
                    <div class="relative pl-8 timeline">
                        <div v-for="job in experience" :key="job.title" class="relative mb-12">
                            <div class="timeline-dot"></div>
                            <div class="glass-card p-6">
                                 <p class="text-sm text-amber-400 font-medium">{{ job.period }}</p>
                                <h4 class="text-xl font-semibold text-slate-100 mt-1">{{ job.title }}</h4>
                                <p class="text-slate-400">{{ job.company }}</p>
                                <ul class="mt-3 text-slate-300 list-disc list-inside text-sm space-y-1">
                                    <li v-for="item in job.duties" :key="item">{{ item }}</li>
                                </ul>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="md:col-span-1 space-y-8">
                    <div>
                        <h3 class="text-2xl font-bold text-slate-100 mb-6">Education</h3>
                        <div class="glass-card p-6">
                            <h4 class="font-semibold text-amber-400">Master of Business Administration</h4>
                            <p class="text-sm">Sample University (2024-2026)</p>
                            <hr class="my-3 border-slate-700">
                            <h4 class="font-semibold text-amber-400">Bachelor of Science</h4>
                            <p class="text-sm">Another University (2019-2023)</p>
                        </div>
                    </div>
                </div>
             </div>
        </section>
        
        <!-- Projects Section -->
        <section id="projects" class="py-24 md:py-32 scroll-animate" ref="projectsSection">
            <h2 class="text-3xl font-bold brand-gradient-text mb-12 text-center">Strategic Impact Showcase</h2>
            <div class="grid md:grid-cols-2 gap-8">
                <div v-for="project in projects" :key="project.title" class="glass-card p-8 flex flex-col">
                    <h3 class="text-2xl font-bold text-slate-100">{{ project.title }}</h3>
                    <p class="text-amber-300 mt-1">Industry: {{ project.industry }}</p>
                    <p class="mt-4 text-sm flex-grow">{{ project.description }}</p>
                    <div class="mt-6 pt-4 border-t border-amber-500/20">
                        <p class="font-bold text-lg text-white">Result: <span class="brand-gradient-text">{{ project.result }}</span></p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Skills Section -->
        <section id="skills" class="py-24 md:py-32 scroll-animate" ref="skillsSection">
          <div class="text-center">
            <h2 class="text-3xl font-bold brand-gradient-text mb-12">My Toolbox & Skills</h2>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-8">
            <div v-for="skill in skills" :key="skill.name" class="glass-card p-6 text-center">
              <h3 class="font-semibold text-white">{{ skill.name }}</h3>
            </div>
          </div>
        </section>

        <!-- Contact Section -->
        <section id="contact" class="py-24 md:py-32 text-center scroll-animate" ref="contactSection">
             <div class="glass-card max-w-3xl mx-auto p-8 md:p-12">
                 <h2 class="text-3xl font-bold brand-gradient-text mb-4">Let's Build Together</h2>
                 <p class="max-w-2xl mx-auto text-lg text-amber-100/80">
                    I'm always open to discussing new projects, challenging problems, or opportunities to collaborate with ambitious teams.
                </p>
                <div class="mt-8">
                    <a href="mailto:abubakar@email.com" class="inline-block px-10 py-4 rounded-md brand-gradient-bg text-white font-bold text-lg glow-button transition-shadow duration-300 hover:shadow-amber-400/50">
                       Get In Touch
                    </a>
                    <div class="flex justify-center space-x-6 mt-8">
                        <a href="#" target="_blank" rel="noopener noreferrer" class="text-slate-400 hover:text-amber-400 transition-colors">
                            <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path fill-rule="evenodd" d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z" clip-rule="evenodd"/></svg>
                            <span class="sr-only">LinkedIn</span>
                        </a>
                    </div>
                </div>
             </div>
        </section>
      </main>

      <footer class="text-center py-8 border-t border-slate-800/50 content-container">
        <p class="text-slate-500">&copy; 2025 Your Friend's Name. Crafted with code and strategy.</p>
      </footer>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import * as THREE from 'three';

const mobileMenuOpen = ref(false)

// Refs for scroll animations
const aboutSection = ref(null);
const experienceSection = ref(null);
const projectsSection = ref(null);
const skillsSection = ref(null);
const contactSection = ref(null);

// --- PORTFOLIO DATA ---
const skills = ref([
  { name: 'Google Ads' }, { name: 'Facebook/IG Ads' }, { name: 'Google Analytics 4' },
  { name: 'Data Analysis' }, { name: 'A/B Testing' }, { name: 'CRO' },
  { name: 'LinkedIn Ads' }, { name: 'Budget Management' },
])

const experience = ref([
    {
        period: '2021 - Present',
        title: 'Performance Marketing Manager',
        company: 'US-Based Digital Agency (Remote)',
        duties: [
            'Managed a portfolio of 6-8 accounts with monthly ad spends from $20k to $80k.',
            'Led growth strategy across e-commerce, B2B, and healthcare verticals.',
            'Consistently delivered revenue growth while improving acquisition costs.'
        ]
    }
]);

const projects = ref([
  {
    title: 'High-Ticket B2B Lead Generation',
    industry: 'B2B Manufacturing',
    description: 'Engineered a full-funnel strategy for a European B2B client. Implemented advanced attribution and granular targeting to overcome a long sales cycle.',
    result: '110% Increase in Qualified Inquiries & a 34% CPL Reduction.'
  },
  {
    title: 'E-commerce Revenue Scaling',
    industry: 'US E-commerce',
    description: 'Led a multi-platform scaling initiative for a US-based e-commerce brand, focusing on profitable growth and ROAS optimization.',
    result: '4x Revenue Growth & Doubled ROAS from 1.8 to 3.6.'
  }
])

onMounted(() => {
  // --- Scroll Animations ---
  const sections = [aboutSection, experienceSection, projectsSection, skillsSection, contactSection];
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible');
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.1 });
  sections.forEach(sec => {
    if (sec.value) observer.observe(sec.value);
  });

  // --- Three.js Animation ---
  let scene, camera, renderer, points;
  let mouseX = 0, mouseY = 0;
  let windowHalfX = window.innerWidth / 2;
  let windowHalfY = window.innerHeight / 2;

  function init() {
      scene = new THREE.Scene();
      camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 1, 10000);
      camera.position.z = 1000;

      renderer = new THREE.WebGLRenderer({
          canvas: document.getElementById("hero-canvas"),
          alpha: true
      });
      renderer.setSize(window.innerWidth, window.innerHeight);

      const numParticles = 5000;
      const positions = new Float32Array(numParticles * 3);
      const colors = new Float32Array(numParticles * 3);
      
      const color1 = new THREE.Color(getComputedStyle(document.documentElement).getPropertyValue('--color-primary').trim());
      const color2 = new THREE.Color(getComputedStyle(document.documentElement).getPropertyValue('--color-secondary').trim());

      for (let i = 0; i < positions.length; i += 3) {
          positions[i] = Math.random() * 2000 - 1000;
          positions[i + 1] = Math.random() * 2000 - 1000;
          positions[i + 2] = Math.random() * 2000 - 1000;

          const mixedColor = color1.clone().lerp(color2, Math.random());
          colors[i] = mixedColor.r;
          colors[i + 1] = mixedColor.g;
          colors[i + 2] = mixedColor.b;
      }

      const geometry = new THREE.BufferGeometry();
      geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
      geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));

      const material = new THREE.PointsMaterial({
          size: 2,
          vertexColors: true,
          blending: THREE.AdditiveBlending,
          transparent: true,
          opacity: 0.8
      });

      points = new THREE.Points(geometry, material);
      scene.add(points);

      document.addEventListener('mousemove', onDocumentMouseMove, false);
      window.addEventListener("resize", onWindowResize, false);
      animate();
  }

  function onWindowResize() {
      windowHalfX = window.innerWidth / 2;
      windowHalfY = window.innerHeight / 2;
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
  }

  function onDocumentMouseMove(event) {
      mouseX = (event.clientX - windowHalfX) / 2;
      mouseY = (event.clientY - windowHalfY) / 2;
  }

  function animate() {
      requestAnimationFrame(animate);
      const time = Date.now() * 0.00005;
      camera.position.x += (mouseX - camera.position.x) * 0.05;
      camera.position.y += (-mouseY - camera.position.y) * 0.05;
      camera.lookAt(scene.position);
      if (points) {
        points.rotation.x = time * 0.25;
        points.rotation.y = time * 0.5;
      }
      renderer.render(scene, camera);
  }

  init();
});
</script>

<style>
:root {
    --color-primary: #FF7A00;
    --color-secondary: #FFB800;
    --color-background: #0D0D1A;
    --color-surface: rgba(20, 20, 40, 0.6);
    --color-border: rgba(255, 122, 0, 0.3);
}
html {
  scroll-behavior: smooth;
}
body {
    font-family: 'Inter', sans-serif;
    background-color: var(--color-background);
    color: #E0E0E0;
}
#hero-canvas {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 1;
}
.content-container {
    position: relative;
    z-index: 2;
}
.glass-card {
    background: var(--color-surface);
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    border: 1px solid var(--color-border);
    border-radius: 1rem;
    box-shadow: 0 0 50px rgba(255, 122, 0, 0.1);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.glass-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 0 60px rgba(255, 122, 0, 0.2);
}
.brand-gradient-text {
    background: -webkit-linear-gradient(45deg, var(--color-primary), var(--color-secondary));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}
.brand-gradient-bg {
    background: linear-gradient(45deg, var(--color-primary), var(--color-secondary));
}
.glow-button {
    box-shadow: 0 0 20px rgba(255, 122, 0, 0.5), 0 0 8px rgba(255, 122, 0, 0.3);
}
.timeline::before {
    content: '';
    position: absolute;
    left: 0.5rem;
    top: 0;
    height: 100%;
    width: 2px;
    background: linear-gradient(to bottom, var(--color-primary), transparent);
}
.timeline-dot {
    position: absolute;
    left: 0;
    top: 0.25rem;
    height: 1rem;
    width: 1rem;
    border-radius: 9999px;
    border: 3px solid var(--color-background);
    background-color: var(--color-primary);
    box-shadow: 0 0 10px rgba(255, 122, 0, 0.8);
}
/* Scroll Animation */
.scroll-animate {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.6s ease-out, transform 0.6s ease-out;
}
.scroll-animate.is-visible {
    opacity: 1;
    transform: translateY(0);
}
</style>

