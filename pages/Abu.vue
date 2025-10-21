<template>
    <div class="bg-slate-900 text-slate-300 font-sans leading-relaxed">

        <!-- Header & Navigation -->
        <header class="bg-slate-800/50 backdrop-blur-sm sticky top-0 z-50">
            <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
                <div class="text-2xl font-bold text-white">
                    <a href="#">Abu Bakar</a>
                </div>
                <ul class="hidden md:flex space-x-8 items-center">
                    <li><a href="#about" class="hover:text-cyan-400 transition-colors duration-300">About</a></li>
                    <li><a href="#skills" class="hover:text-cyan-400 transition-colors duration-300">Skills</a></li>
                    <li><a href="#case-studies" class="hover:text-cyan-400 transition-colors duration-300">Case
                            Studies</a></li>
                    <li><a href="#contact"
                            class="bg-cyan-500 text-white font-bold py-2 px-4 rounded-lg hover:bg-cyan-600 transition-transform duration-300 hover:scale-105">Contact</a>
                    </li>
                </ul>
                <button class="md:hidden text-white" @click="mobileMenuOpen = !mobileMenuOpen">
                    <!-- Mobile Menu Icon -->
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"
                        xmlns="http://www.w3.org/2000/svg">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                            d="M4 6h16M4 12h16m-7 6h7"></path>
                    </svg>
                </button>
            </nav>
            <!-- Mobile Menu -->
            <div v-if="mobileMenuOpen" class="md:hidden bg-slate-800">
                <ul class="flex flex-col items-center space-y-4 py-4">
                    <li><a href="#about" @click="mobileMenuOpen = false" class="hover:text-cyan-400">About</a></li>
                    <li><a href="#skills" @click="mobileMenuOpen = false" class="hover:text-cyan-400">Skills</a></li>
                    <li><a href="#case-studies" @click="mobileMenuOpen = false" class="hover:text-cyan-400">Case
                            Studies</a></li>
                    <li><a href="#contact" @click="mobileMenuOpen = false"
                            class="bg-cyan-500 text-white font-bold py-2 px-4 rounded-lg hover:bg-cyan-600">Contact</a>
                    </li>
                </ul>
            </div>
        </header>

        <main class="container mx-auto px-6 py-12 md:py-20">

            <!-- Hero Section -->
            <section class="text-center min-h-[60vh] flex flex-col justify-center items-center">
                <h1 class="text-4xl md:text-6xl font-extrabold text-white mb-4 leading-tight">
                    Performance Marketing Expert Driving Measurable ROI
                </h1>
                <p class="text-lg md:text-xl max-w-3xl mx-auto mb-8 text-slate-400">
                    I help brands scale user acquisition, optimize ad spend, and achieve exponential growth through
                    data-driven marketing strategies.
                </p>
                <a href="#case-studies"
                    class="bg-cyan-500 text-white font-bold py-3 px-8 rounded-full text-lg hover:bg-cyan-600 transition-transform duration-300 hover:scale-105 shadow-lg shadow-cyan-500/20">
                    View My Work
                </a>
            </section>

            <!-- About Section -->
            <section id="about" class="py-20">
                <div class="grid md:grid-cols-5 gap-12 items-center">
                    <div class="md:col-span-2">
                        <!-- You can replace this with an actual image -->
                        <div
                            class="bg-slate-800 rounded-full w-48 h-48 md:w-64 md:h-64 mx-auto flex items-center justify-center border-4 border-cyan-500/30">
                            <span class="text-slate-500 text-center">Your Friend's Photo</span>
                        </div>
                    </div>
                    <div class="md:col-span-3">
                        <h2 class="text-3xl font-bold text-white mb-4">About Me</h2>
                        <p class="mb-4 text-slate-400">
                            Hello! I'm Abu Bakar, a passionate performance marketer with over [X] years of
                            experience. My expertise lies in turning advertising budgets into tangible revenue. I thrive
                            on data analysis, A/B testing, and continuous optimization to not just meet, but exceed
                            campaign goals.
                        </p>
                        <p class="text-slate-400">
                            Whether it's for e-commerce, SaaS, or lead generation, my focus is always on the bottom
                            line: delivering a strong return on investment for my clients.
                        </p>
                    </div>
                </div>
            </section>

            <!-- Skills Section -->
            <section id="skills" class="py-20">
                <div class="text-center">
                    <h2 class="text-3xl font-bold text-white mb-2">My Toolbox & Skills</h2>
                    <p class="text-slate-400 mb-12 max-w-2xl mx-auto">Here are some of the key platforms and skills I
                        use to drive results.</p>
                </div>
                <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-8">
                    <div v-for="skill in skills" :key="skill.name"
                        class="bg-slate-800/50 p-6 rounded-lg text-center flex flex-col items-center hover:bg-slate-800 transition-all duration-300 hover:-translate-y-2">
                        <div class="text-cyan-400 mb-3" v-html="skill.icon"></div>
                        <h3 class="font-bold text-white">{{ skill.name }}</h3>
                    </div>
                </div>
            </section>

            <!-- Case Studies Section -->
            <section id="case-studies" class="py-20">
                <div class="text-center">
                    <h2 class="text-3xl font-bold text-white mb-2">Proven Results</h2>
                    <p class="text-slate-400 mb-12 max-w-2xl mx-auto">Actions speak louder than words. Here’s a look at
                        the impact I've made.</p>
                </div>
                <div class="space-y-16">
                    <div v-for="(study, index) in caseStudies" :key="study.title"
                        class="grid md:grid-cols-2 gap-8 md:gap-12 items-center">
                        <div :class="{ 'md:order-last': index % 2 !== 0 }">
                            <div class="bg-slate-800 p-8 rounded-lg shadow-2xl">
                                <h3 class="text-2xl font-bold text-cyan-400 mb-3">{{ study.title }}</h3>
                                <p class="text-slate-400 mb-6"><strong class="text-white">The Challenge:</strong> {{
                                    study.challenge }}</p>
                                <p class="text-slate-400"><strong class="text-white">My Solution:</strong> {{
                                    study.solution }}</p>
                            </div>
                        </div>
                        <div>
                            <h4 class="text-xl font-bold text-white mb-4">Key Results:</h4>
                            <ul class="space-y-4">
                                <li v-for="result in study.results" :key="result.metric" class="flex items-start">
                                    <svg class="w-6 h-6 text-green-400 mr-3 flex-shrink-0 mt-1" fill="none"
                                        stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                            d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                    </svg>
                                    <div>
                                        <span class="font-bold text-3xl text-white">{{ result.value }}</span>
                                        <p class="text-slate-400">{{ result.metric }}</p>
                                    </div>
                                </li>
                            </ul>
                        </div>
                    </div>
                </div>
            </section>

            <!-- Testimonials Section -->
            <section id="testimonials" class="py-20">
                <div class="text-center">
                    <h2 class="text-3xl font-bold text-white mb-12">What Others Say</h2>
                </div>
                <div class="grid md:grid-cols-2 gap-8">
                    <div v-for="testimonial in testimonials" :key="testimonial.name"
                        class="bg-slate-800/50 p-8 rounded-lg">
                        <p class="text-slate-400 italic mb-6">"{{ testimonial.quote }}"</p>
                        <div class="flex items-center">
                            <div>
                                <p class="font-bold text-white">{{ testimonial.name }}</p>
                                <p class="text-sm text-cyan-400">{{ testimonial.title }}</p>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

        </main>

        <!-- Contact Footer -->
        <footer id="contact" class="bg-slate-800">
            <div class="container mx-auto px-6 py-12 text-center">
                <h2 class="text-3xl font-bold text-white mb-4">Let's Work Together</h2>
                <p class="text-slate-400 max-w-xl mx-auto mb-8">
                    Have a project in mind or want to learn more? I'd love to connect.
                </p>
                <a href="mailto:abubakar@email.com"
                    class="text-2xl font-bold text-cyan-400 hover:text-cyan-300 transition-colors duration-300">
                    abubakar@email.com
                </a>
                <div class="flex justify-center space-x-6 mt-8">
                    <!-- Replace # with actual links -->
                    <a href="#" class="text-slate-400 hover:text-white transition-colors duration-300">LinkedIn</a>
                    <a href="#" class="text-slate-400 hover:text-white transition-colors duration-300">Twitter / X</a>
                </div>
            </div>
        </footer>
    </div>
</template>

<script setup>
import { ref } from 'vue'

const mobileMenuOpen = ref(false)

// --- PORTFOLIO DATA ---
// Your friend can easily update their information here

const skills = ref([
    { name: 'Google Ads', icon: `<svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10" viewBox="0 0 24 24" fill="currentColor"><path d="M19.9,11.2c0-0.4-0.1-0.9-0.2-1.3L12,2.9L4.3,9.9c-0.1,0.4-0.2,0.8-0.2,1.3c0,4.4,3.6,8,8,8S19.9,15.6,19.9,11.2z M12,4.8l5.7,5.1c-0.5,2.1-2.4,3.6-4.7,3.6c-2.6,0-4.8-2.1-4.8-4.8c0-0.9,0.3-1.8,0.7-2.5L12,4.8z"/></svg>` },
    { name: 'Facebook/Instagram Ads', icon: `<svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10" viewBox="0 0 24 24" fill="currentColor"><path d="M22 12c0-5.52-4.48-10-10-10S2 6.48 2 12c0 4.84 3.44 8.87 8 9.8V15H8v-3h2V9.5C10 7.57 11.57 6 13.5 6H16v3h-1.5c-1 0-1.5.5-1.5 1.5V12h3l-.5 3h-2.5v6.8c4.56-.93 8-4.96 8-9.8z"/></svg>` },
    { name: 'Google Analytics (GA4)', icon: `<svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 15v-5l-4-4h8l-4 4v5z"/></svg>` },
    { name: 'Data Analysis & Reporting', icon: `<svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10" viewBox="0 0 24 24" fill="currentColor"><path d="M19 3H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zM9 17H7v-7h2v7zm4 0h-2V7h2v10zm4 0h-2v-4h2v4z"/></svg>` },
    { name: 'A/B Testing', icon: `<svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.5 2 2 6.5 2 12s4.5 10 10 10 10-4.5 10-10S17.5 2 12 2zm0 18c-4.4 0-8-3.6-8-8s3.6-8 8-8 8 3.6 8 8-3.6 8-8 8zm-1-13h2v6h-2zm0 8h2v2h-2z"/></svg>` },
    { name: 'Conversion Rate Optimization', icon: `<svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10" viewBox="0 0 24 24" fill="currentColor"><path d="M12 6c3.31 0 6 2.69 6 6s-2.69 6-6 6-6-2.69-6-6 2.69-6 6-6m0-2c-4.42 0-8 3.58-8 8s3.58 8 8 8 8-3.58 8-8-3.58-8-8-8zm0 5c-1.66 0-3 1.34-3 3s1.34 3 3 3 3-1.34 3-3-1.34-3-3-3z"/></svg>` },
    { name: 'LinkedIn Ads', icon: `<svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10" viewBox="0 0 24 24" fill="currentColor"><path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14zm-12 5v9h3v-4.5a1.5 1.5 0 0 1 3 0V17h3v-9h-3v1.38c-.5-.82-1.5-1.38-2.5-1.38C8.5 8 7 9.5 7 11.5zM8 5.5A1.5 1.5 0 1 1 6.5 4 1.5 1.5 0 0 1 8 5.5z"/></svg>` },
    { name: 'Budget Management', icon: `<svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10" viewBox="0 0 24 24" fill="currentColor"><path d="M21 7.28V5c0-1.1-.9-2-2-2H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2v-2.28c.59-.3 1-.82 1-1.42v-1.14c0-1.1-.9-2-2-2h-1V9.5h1c1.1 0 2-.9 2-2V6.36c0-.6-.41-1.12-1-1.42zM12 15c-1.66 0-3-1.34-3-3s1.34-3 3-3 3 1.34 3 3-1.34 3-3 3z"/></svg>` },
])

const caseStudies = ref([
    {
        title: 'Scaling E-commerce Sales for a Fashion Brand',
        challenge: 'The client was struggling with a high Cost Per Acquisition (CPA) and a low Return On Ad Spend (ROAS) of only 1.5x, making it difficult to scale profitably.',
        solution: 'I performed a full audit of their Google and Facebook ad accounts. I restructured the campaigns, implemented new audience targeting (lookalikes and retargeting), and A/B tested ad creatives to identify top performers.',
        results: [
            { metric: 'Increase in Return on Ad Spend (ROAS)', value: '4.2x' },
            { metric: 'Decrease in Cost Per Acquisition (CPA)', value: '45%' },
            { metric: 'Growth in Monthly Ad Revenue', value: '250%' },
        ]
    },
    {
        title: 'High-Quality Lead Generation for a B2B SaaS Company',
        challenge: 'The company needed to increase its pipeline of qualified leads for its sales team but was generating mostly low-intent leads from its LinkedIn campaigns.',
        solution: 'I refined the targeting to focus on specific job titles and company sizes. I also created a new lead magnet (an in-depth industry report) and optimized the landing page for conversions, ensuring a smoother user journey.',
        results: [
            { metric: 'Increase in Marketing Qualified Leads (MQLs)', value: '300%' },
            { metric: 'Decrease in Cost Per Lead (CPL)', value: '30%' },
            { metric: 'Conversion Rate from Lead to Demo', value: '25%' },
        ]
    }
])

const testimonials = ref([
    {
        name: 'Jane Doe',
        title: 'CEO, Fashion Brand Inc.',
        quote: '[Friend\'s Name] completely transformed our advertising strategy. Their data-first approach not only boosted our sales but also gave us clear insights into what drives our business. A true professional and a pleasure to work with.'
    },
    {
        name: 'John Smith',
        title: 'Marketing Director, Tech Solutions LLC',
        quote: 'Working with [Friend\'s Name] was a game-changer. They are incredibly skilled at navigating complex ad platforms and consistently delivered results that exceeded our expectations. Our lead quality has never been better.'
    }
])
</script>

<style>
/* Optional: Add smooth scrolling behavior */
html {
    scroll-behavior: smooth;
}
</style>
