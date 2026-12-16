<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

// --- Metadata & SEO ---
definePageMeta({ colorMode: 'light' })

// --- Data Fetching ---
const { data: b } = await useFetch('/api/info.json', { default: () => null })

// --- Helper Functions ---
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const safeArray = <T>(val: unknown): T[] => (Array.isArray(val) ? (val as T[]) : [])
const safeNumber = (val: unknown) => {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// --- Derived State ---
const title = computed(() => b.value?.title || 'The Legal Guide')
const category = computed(() => b.value?.category || 'Law Firm')
const city = computed(() => b.value?.complete_address?.city || 'Lahore')
const addressString = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return b.value?.address || ''
  return [addr.street, addr.borough, addr.city, addr.country].filter(Boolean).join(', ')
})

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Professional legal services provided by ${title.value} in ${city.value}. Expert guidance and support for your legal needs.`,
  ogTitle: `${title.value} | ${category.value} in ${city.value}`,
  ogDescription: `Professional legal services provided by ${title.value} in ${city.value}. Expert guidance and support for your legal needs.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// --- UI State ---
const isMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

// --- Contact Logic ---
const submitForm = () => {
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) return
  
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@thelegalguide.pk'}?subject=${encodeURIComponent('Enquiry via Website')}&body=${encodeURIComponent(
    `Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`
  )}`
  
  window.location.href = mailto
  formStatus.value = 'success'
}

const isTodayOpen = ref(false)
onMounted(() => {
  const day = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  isTodayOpen.value = !!b.value?.open_hours?.[day]
})
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900 font-sans" style="--brand: #1e3a8a; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #172554;">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold text-(--brand-ink)">{{ title }}</a>
        
        <div class="hidden md:flex gap-6">
          <a href="#about" class="text-sm font-medium text-gray-600 hover:text-(--brand)">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 hover:text-(--brand)">Services</a>
          <a href="#contact" class="text-sm font-medium text-gray-600 hover:text-(--brand)">Contact</a>
        </div>

        <UButton href="#contact" variant="solid" color="primary" class="hidden md:flex">Enquire Now</UButton>
        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen" aria-label="Menu" aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <!-- Mobile Menu -->
    <div v-if="isMenuOpen" class="md:hidden p-4 border-b border-gray-100 bg-white">
      <a href="#about" @click="isMenuOpen = false" class="block py-2">About</a>
      <a href="#services" @click="isMenuOpen = false" class="block py-2">Services</a>
      <a href="#contact" @click="isMenuOpen = false" class="block py-2">Contact</a>
    </div>

    <main>
      <!-- Hero -->
      <section id="hero" class="py-20 md:py-32 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 text-center">
          <h1 class="text-4xl md:text-6xl font-extrabold text-(--brand-ink) mb-6 text-balance">
            Expert Legal Guidance in {{ city }}
          </h1>
          <p class="text-lg md:text-xl text-gray-700 max-w-2xl mx-auto mb-10 text-pretty">
            {{ title }} provides professional legal support tailored to your unique circumstances. Discover clarity and representation you can trust.
          </p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <UButton href="#contact" size="lg" class="bg-(--brand) text-white px-8">Schedule a Consultation</UButton>
            <UButton href="#services" variant="outline" size="lg" class="border-(--brand) text-(--brand)">View Our Expertise</UButton>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 max-w-4xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-8">About {{ title }}</h2>
        <div class="prose prose-lg text-gray-600">
          <p>Located in the heart of {{ city }}, {{ title }} is dedicated to providing high-quality legal support. Our firm specializes in navigating complex legal matters with integrity and professionalism.</p>
          <p>We understand that legal challenges can be stressful. Our goal is to provide clarity, strategy, and dedicated support at every stage, ensuring your rights are protected.</p>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 bg-gray-50 px-4">
        <div class="max-w-7xl mx-auto">
          <h2 class="text-3xl font-bold mb-12 text-center">Our Legal Services</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-6 bg-white rounded-xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-scale" class="size-8 text-(--brand) mb-4" />
              <h3 class="font-bold text-lg mb-2">Legal Consultation</h3>
              <p class="text-gray-600">Expert advice on your legal rights and options for various civil and corporate matters.</p>
            </div>
            <div class="p-6 bg-white rounded-xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-file-text" class="size-8 text-(--brand) mb-4" />
              <h3 class="font-bold text-lg mb-2">Document Review</h3>
              <p class="text-gray-600">Professional review of contracts, agreements, and legal documentation for your protection.</p>
            </div>
            <div class="p-6 bg-white rounded-xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-users" class="size-8 text-(--brand) mb-4" />
              <h3 class="font-bold text-lg mb-2">Representation</h3>
              <p class="text-gray-600">Committed representation in local legal forums and administrative processes.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12">
        <div>
          <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
          <p class="text-gray-600 mb-8">Have a legal concern? We are here to help. Reach out to our office to discuss your needs.</p>
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
              <span>{{ addressString }}</span>
            </div>
            <div class="flex items-center gap-3">
              <UIcon name="i-lucide-phone" class="text-(--brand)" />
              <a :href="`tel:${b?.phone}`" class="hover:underline">{{ b?.phone || '+92 325 3255553' }}</a>
            </div>
          </div>
        </div>

        <form @submit.prevent="submitForm" class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
          <div class="space-y-4">
            <div>
              <label class="block text-sm font-medium mb-1">Full Name</label>
              <input v-model="contactForm.name" required class="w-full border p-2 rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="contactForm.email" type="email" required class="w-full border p-2 rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="contactForm.message" required rows="4" class="w-full border p-2 rounded-md"></textarea>
            </div>
            <input type="hidden" name="website" tabindex="-1" autocomplete="off" />
            <UButton type="submit" class="w-full bg-(--brand)">Send Enquiry</UButton>
            <p class="text-xs text-gray-500 mt-4">This form opens your email app with your message ready to send.</p>
          </div>
        </form>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-12">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <p class="font-bold text-white mb-2">{{ title }}</p>
        <p class="text-sm">Professional legal services for clients in {{ city }}.</p>
        <p class="text-xs mt-8">&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
