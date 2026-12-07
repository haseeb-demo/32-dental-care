<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

// Helper functions for safe data normalization
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Business data computed properties
const title = computed(() => cleanString(b.value?.title) || '32 Dental Care')
const category = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const description = computed(() => cleanString(b.value?.description))
const phone = computed(() => cleanString(b.value?.phone))
const thumbnail = computed(() => cleanString(b.value?.thumbnail))
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 0)
const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 5)

const addressObj = computed(() => b.value?.complete_address || {})
const street = computed(() => cleanString(addressObj.value?.street))
const city = computed(() => cleanString(addressObj.value?.city) || 'Karachi')
const postalCode = computed(() => cleanString(addressObj.value?.postal_code))
const country = computed(() => cleanString(addressObj.value?.country) || 'Pakistan')
const borough = computed(() => cleanString(addressObj.value?.borough))

const fullAddressString = computed(() => {
  const parts = [street.value, borough.value, city.value, postalCode.value].filter(Boolean)
  return parts.join(', ') || cleanString(b.value?.address) || 'Karachi, Pakistan'
})

const latitude = computed(() => safeNumber(b.value?.latitude) || 24.789033)
const longitude = computed(() => safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude) || 67.0805374)

const openHours = computed(() => {
  const oh = b.value?.open_hours
  if (oh && typeof oh === 'object') return oh as Record<string, string[]>
  return {}
})

const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const currentDayName = ref('')

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    currentDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()]
  }
})

// Reviews processing
const allReviews = computed(() => {
  const reviews = safeArray(b.value?.user_reviews)
  return reviews.filter((r: any) => cleanString(r?.Description || r?.text_original || r?.text_translated))
})

// Images
const images = computed(() => {
  const imgs = safeArray(b.value?.images)
  const cleaned = imgs.map((img: any) => cleanString(typeof img === 'string' ? img : img?.url || img?.image)).filter(Boolean)
  if (cleaned.length === 0 && thumbnail.value) {
    cleaned.push(thumbnail.value)
  }
  return cleaned
})

// SEO & Meta
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `${title.value} is a trusted ${category.value.toLowerCase()} located in ${borough.value || city.value}. Professional dental services with exceptional care. Book your visit or contact us today.`,
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: `Professional ${category.value.toLowerCase()} in ${city.value}. Verified 5-star ratings and experienced dental care.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value}`,
  twitterDescription: `Professional ${category.value.toLowerCase()} in ${city.value}.`
})

// Mandatory Open Graph Images
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Mobile Menu State
const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

const handleContactSubmit = () => {
  // Check honeypot
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const phoneVal = cleanString(contactForm.value.phone)
  const message = cleanString(contactForm.value.message)

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid name (up to 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid email address.'
    return
  }

  if (!message || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a message (up to 2000 characters).'
    return
  }

  formStatus.value = 'sending'
  formErrorMessage.value = ''

  const recipient = 'info@32dentalcare.example' // fallback or business email if available
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${message}`)

  setTimeout(() => {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  }, 300)
}
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) font-bold text-xl transition-transform group-hover:scale-105">
            32
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight text-neutral-900 block leading-tight">{{ title }}</span>
            <span class="text-xs text-neutral-500 font-medium block">{{ category }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a v-if="images.length >= 3" href="#gallery" class="hover:text-(--brand-ink) transition-colors">Gallery</a>
          <a v-if="allReviews.length > 0" href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours & Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-700 hover:text-(--brand-ink) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
            <span>{{ phone }}</span>
          </a>
          <UButton v-if="phone" :to="`tel:${phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-4 py-2 rounded-xl transition-colors">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          type="button" 
          class="md:hidden p-2 rounded-lg text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          @click="toggleMobileMenu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-neutral-200 shadow-lg px-6 py-6 space-y-4">
        <nav class="flex flex-col space-y-3 text-base font-medium text-neutral-700">
          <a href="#about" @click="closeMobileMenu" class="hover:text-(--brand-ink) py-1">About</a>
          <a href="#services" @click="closeMobileMenu" class="hover:text-(--brand-ink) py-1">Services</a>
          <a v-if="images.length >= 3" href="#gallery" @click="closeMobileMenu" class="hover:text-(--brand-ink) py-1">Gallery</a>
          <a v-if="allReviews.length > 0" href="#reviews" @click="closeMobileMenu" class="hover:text-(--brand-ink) py-1">Reviews</a>
          <a href="#hours" @click="closeMobileMenu" class="hover:text-(--brand-ink) py-1">Hours & Location</a>
          <a href="#faq" @click="closeMobileMenu" class="hover:text-(--brand-ink) py-1">FAQ</a>
          <a href="#contact" @click="closeMobileMenu" class="hover:text-(--brand-ink) py-1">Contact Us</a>
        </nav>
        <div class="pt-4 border-t border-neutral-100 flex flex-col gap-3">
          <a v-if="phone" :href="`tel:${phone}`" class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-semibold">
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-gradient-to-b from-(--brand-soft)/40 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>Verified 5.0 Rating · Professional Dental Care</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-neutral-900 tracking-tight text-balance">
                Your Smile, Our Priority at <span class="text-(--brand-ink)">{{ title }}</span>
              </h1>
              <p class="text-lg sm:text-xl text-neutral-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Experience expert dental treatments in a clean, professional, and comfortable environment located in {{ borough || city }}. Dedicated to painless procedures and exceptional oral health.
              </p>
              
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a 
                  v-if="phone" 
                  :href="`tel:${phone}`" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-3 px-8 py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-lg shadow-sky-600/20 transition-all transform hover:-translate-y-0.5"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call Now for Appointment</span>
                </a>
                <a 
                  href="#contact" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-white hover:bg-neutral-50 text-neutral-800 font-semibold border border-neutral-300 transition-colors"
                >
                  <span>Send an Enquiry</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>

              <!-- Trust indicators -->
              <div class="pt-8 border-t border-neutral-200/80 grid grid-cols-3 gap-6 max-w-lg mx-auto lg:mx-0">
                <div>
                  <div class="text-2xl font-bold text-neutral-900 flex items-center justify-center lg:justify-start gap-1">
                    <span>{{ reviewRating.toFixed(1) }}</span>
                    <UIcon name="i-lucide-star" class="size-5 text-amber-500 fill-amber-500" />
                  </div>
                  <div class="text-xs text-neutral-500 mt-1">Based on {{ reviewCount }} reviews</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-neutral-900">100%</div>
                  <div class="text-xs text-neutral-500 mt-1">Professional Care</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-neutral-900">Clean</div>
                  <div class="text-xs text-neutral-500 mt-1">Sterile Clinic</div>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-tr from-(--brand)/25 to-sky-200/50 rounded-3xl blur-2xl -z-10"></div>
                <div class="rounded-3xl overflow-hidden shadow-2xl border border-neutral-200 bg-white aspect-[4/3] relative flex items-center justify-center">
                  <img 
                    v-if="thumbnail" 
                    :src="thumbnail" 
                    :alt="title" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="flex flex-col items-center justify-center p-8 text-center text-neutral-400 bg-neutral-50 w-full h-full">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-(--brand) mb-3 opacity-80" />
                    <span class="text-lg font-semibold text-neutral-700">{{ title }}</span>
                    <span class="text-sm text-neutral-500 mt-1">{{ category }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-neutral-900 text-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="flex items-center gap-4">
              <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center shrink-0 text-cyan-400">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <div class="text-xs text-neutral-400 uppercase tracking-wider font-semibold">Location</div>
                <div class="text-sm font-medium mt-0.5 truncate max-w-[200px]">{{ borough || city }}</div>
              </div>
            </div>

            <div class="flex items-center gap-4">
              <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center shrink-0 text-cyan-400">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <div class="text-xs text-neutral-400 uppercase tracking-wider font-semibold">Operating Hours</div>
                <div class="text-sm font-medium mt-0.5">Mon - Fri: 4 PM - 9 PM</div>
              </div>
            </div>

            <div class="flex items-center gap-4">
              <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center shrink-0 text-cyan-400">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <div>
                <div class="text-xs text-neutral-400 uppercase tracking-wider font-semibold">Quality Standard</div>
                <div class="text-sm font-medium mt-0.5">Painless Procedures</div>
              </div>
            </div>

            <div class="flex items-center gap-4">
              <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center shrink-0 text-cyan-400">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <div>
                <div class="text-xs text-neutral-400 uppercase tracking-wider font-semibold">Patient Rating</div>
                <div class="text-sm font-medium mt-0.5">5.0 Stars ({{ reviewCount }} reviews)</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <span>About Our Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight text-balance">
                Dedicated Dental Care with a Gentle Touch
              </h2>
              <p class="text-lg text-neutral-600 leading-relaxed">
                {{ description || `${title} is a premier ${category.toLowerCase()} located in the heart of ${city}. We are committed to providing professional, high-standard dental care in a pristine, welcoming environment designed for your comfort.` }}
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Professional & Experienced Staff</h3>
                    <p class="text-sm text-neutral-600">Skilled dental professionals dedicated to your oral health and comfortable experience.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Immaculate Clinic Environment</h3>
                    <p class="text-sm text-neutral-600">Fully sanitized, modern clinic upholding strict hygiene standards for your safety.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Painless & Comfortable Treatments</h3>
                    <p class="text-sm text-neutral-600">Patient-focused approach ensuring stress-free and virtually painless procedures.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-neutral-50 rounded-3xl p-8 border border-neutral-200 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Quick Information</h3>
                <div class="space-y-4 divide-y divide-neutral-200">
                  <div class="pt-4 flex items-center justify-between first:pt-0">
                    <span class="text-sm font-medium text-neutral-500">Category</span>
                    <span class="text-sm font-semibold text-neutral-900">{{ category }}</span>
                  </div>
                  <div class="pt-4 flex items-center justify-between">
                    <span class="text-sm font-medium text-neutral-500">City</span>
                    <span class="text-sm font-semibold text-neutral-900">{{ city }}</span>
                  </div>
                  <div class="pt-4 flex items-center justify-between">
                    <span class="text-sm font-medium text-neutral-500">Phone</span>
                    <span class="text-sm font-semibold text-neutral-900">{{ phone || 'Available on request' }}</span>
                  </div>
                  <div class="pt-4 flex items-center justify-between">
                    <span class="text-sm font-medium text-neutral-500">Overall Rating</span>
                    <span class="text-sm font-semibold text-neutral-900 flex items-center gap-1">
                      {{ reviewRating.toFixed(1) }} / 5.0
                      <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                    </span>
                  </div>
                </div>
                <div v-if="phone" class="pt-2">
                  <UButton :to="`tel:${phone}`" color="neutral" variant="solid" class="w-full justify-center py-3 bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl transition-colors">
                    Call to Inquire
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50 border-y border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">Our Expertise</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">Professional Dental Services</h2>
            <p class="text-lg text-neutral-600">Comprehensive dental solutions tailored to maintain your oral health and brighten your smile.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">General Dentistry</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">Routine check-ups, professional cleanings, fillings, and preventative care to keep your teeth healthy and strong.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Cosmetic Dental Care</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">Enhance your natural smile with modern cosmetic solutions delivered with meticulous precision and care.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Painless Procedures</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">Advanced techniques and patient-first care ensuring you experience maximum comfort during every procedure.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="images.length >= 3" id="gallery" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">Clinic Gallery</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">Inside Our Clinic</h2>
            <p class="text-lg text-neutral-600">A glimpse into our clean, modern, and professional facility.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, index) in images.slice(0, 6)" :key="index" class="rounded-2xl overflow-hidden shadow-sm border border-neutral-200 aspect-[4/3] bg-neutral-100">
              <img 
                :src="img" 
                :alt="`${title} gallery photo ${index + 1}`" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-white/10 text-cyan-400 text-xs font-semibold uppercase tracking-wider">Why Patients Choose Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">
                Committed to Excellence in Dental Health
              </h2>
              <p class="text-neutral-400 text-base leading-relaxed">
                Patients consistently praise our professional staff, pristine facility, and gentle care. We strive to make every visit stress-free and comfortable.
              </p>
              <div v-if="phone" class="pt-2">
                <UButton :to="`tel:${phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-6 py-3 rounded-xl transition-colors">
                  Schedule Your Visit
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7 grid sm:grid-cols-2 gap-6">
              <div class="bg-white/5 p-6 rounded-2xl border border-white/10 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand)/20 text-cyan-400 flex items-center justify-center">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="font-bold text-lg text-white">Professional Dentists</h3>
                <p class="text-sm text-neutral-400">Expert care by professionals like Dr. Muntazir, noted for attentive and expert treatment.</p>
              </div>

              <div class="bg-white/5 p-6 rounded-2xl border border-white/10 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand)/20 text-cyan-400 flex items-center justify-center">
                  <UIcon name="i-lucide-shield-alert" class="size-5" />
                </div>
                <h3 class="font-bold text-lg text-white">Painless Experience</h3>
                <p class="text-sm text-neutral-400">Reviewers frequently highlight feeling no pain during procedures.</p>
              </div>

              <div class="bg-white/5 p-6 rounded-2xl border border-white/10 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand)/20 text-cyan-400 flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-5" />
                </div>
                <h3 class="font-bold text-lg text-white">Immaculate Clinic</h3>
                <p class="text-sm text-neutral-400">Clean, well-maintained environment adhering to rigorous hygiene standards.</p>
              </div>

              <div class="bg-white/5 p-6 rounded-2xl border border-white/10 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand)/20 text-cyan-400 flex items-center justify-center">
                  <UIcon name="i-lucide-star" class="size-5" />
                </div>
                <h3 class="font-bold text-lg text-white">Top Rated</h3>
                <p class="text-sm text-neutral-400">Maintained a 5.0-star rating from satisfied patients over the years.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand-soft) border-y border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl font-bold text-neutral-900 tracking-tight">Ready for a healthier, brighter smile?</h2>
          <p class="text-neutral-600 max-w-xl mx-auto">Contact {{ title }} today to book your appointment or make an enquiry with our professional dental team.</p>
          <div class="flex flex-wrap items-center justify-center gap-4">
            <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center gap-2 px-8 py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-md transition-colors">
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ phone }}</span>
            </a>
            <a href="#contact" class="inline-flex items-center gap-2 px-8 py-4 rounded-xl bg-white hover:bg-neutral-50 text-neutral-800 font-semibold border border-neutral-300 transition-colors">
              <span>Send Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section v-if="allReviews.length > 0" id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">Patient Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">Selected Reviews</h2>
            <p class="text-lg text-neutral-600">Read what our patients have to say about their experience at {{ title }}.</p>
            <div class="flex items-center justify-center gap-2 pt-2">
              <span class="text-2xl font-bold text-neutral-900">{{ reviewRating.toFixed(1) }}</span>
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-500" />
              </div>
              <span class="text-sm text-neutral-500">({{ reviewCount }} total reviews)</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, index) in allReviews.slice(0, 6)" :key="rev.review_id || index" class="bg-neutral-50 p-8 rounded-2xl border border-neutral-200 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="text-xs text-neutral-400">{{ rev.When || 'Verified patient' }}</span>
                </div>
                <p class="text-neutral-700 text-sm leading-relaxed italic">
                  "{{ cleanString(rev.Description || rev.text_original || rev.text_translated) }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-neutral-200">
                <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center shrink-0 overflow-hidden">
                  <img v-if="rev.ProfilePicture" :src="rev.ProfilePicture" :alt="rev.Name || 'Patient'" class="w-full h-full object-cover" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
                  <span v-else>{{ (rev.Name || 'P').charAt(0) }}</span>
                </div>
                <div>
                  <div class="font-semibold text-neutral-900 text-sm">{{ rev.Name || 'Verified Patient' }}</div>
                  <div class="text-xs text-neutral-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="hours" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            <!-- Opening Hours -->
            <div class="lg:col-span-6 space-y-6">
              <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">Schedule</span>
              <h2 class="text-3xl font-bold text-neutral-900 tracking-tight">Opening Hours</h2>
              <p class="text-neutral-600 text-sm">Visit us during our operating hours or call ahead to secure your appointment.</p>

              <div class="bg-white rounded-2xl p-6 border border-neutral-200 shadow-xs space-y-3">
                <div v-for="day in daysOfWeek" :key="day" class="flex items-center justify-between py-2.5 border-b border-neutral-100 last:border-0">
                  <span class="font-medium text-neutral-800 flex items-center gap-2">
                    <span>{{ day }}</span>
                    <span v-if="day === currentDayName" class="text-xs px-2 py-0.5 rounded-full bg-(--brand-soft) text-(--brand-ink) font-semibold">Today</span>
                  </span>
                  <span class="text-sm font-semibold" :class="openHours[day]?.[0] && openHours[day]?.[0] !== 'Closed' ? 'text-neutral-900' : 'text-neutral-400'">
                    {{ openHours[day]?.join(', ') || 'Closed' }}
                  </span>
                </div>
              </div>
            </div>

            <!-- Location & Map -->
            <div class="lg:col-span-6 space-y-6">
              <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">Find Us</span>
              <h2 class="text-3xl font-bold text-neutral-900 tracking-tight">Location & Directions</h2>
              <p class="text-neutral-600 text-sm">{{ fullAddressString }}</p>

              <div class="bg-white rounded-2xl p-4 border border-neutral-200 shadow-xs space-y-4">
                <div class="rounded-xl overflow-hidden h-64 bg-neutral-100 border border-neutral-200 relative">
                  <iframe
                    v-if="latitude && longitude"
                    width="100%"
                    height="100%"
                    style="border:0;"
                    loading="lazy"
                    :src="`https://www.google.com/maps/embed/v1/place?key=&q=${latitude},${longitude}`"
                    title="Clinic Location Map"
                  ></iframe>
                  <div v-else class="w-full h-full flex items-center justify-center text-neutral-400">
                    <span>Map location available</span>
                  </div>
                </div>

                <div class="flex items-center justify-between pt-2">
                  <div class="text-sm text-neutral-600 truncate max-w-[280px]">
                    <span class="font-medium text-neutral-900">Address:</span> {{ fullAddressString }}
                  </div>
                  <a 
                    :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddressString)}`" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-1.5 text-sm font-semibold text-(--brand-ink) hover:underline shrink-0"
                  >
                    <span>Open in Maps</span>
                    <UIcon name="i-lucide-external-link" class="size-4" />
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">FAQ</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">Frequently Asked Questions</h2>
            <p class="text-lg text-neutral-600">Find answers to common questions about our clinic, hours, and appointments.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-neutral-50 rounded-2xl p-6 border border-neutral-200 open:bg-white open:shadow-sm transition-all">
              <summary class="font-semibold text-neutral-900 cursor-pointer list-none flex items-center justify-between">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                We are open Monday through Friday from 4:00 PM to 9:00 PM. We are closed on Saturdays and Sundays.
              </p>
            </details>

            <details class="group bg-neutral-50 rounded-2xl p-6 border border-neutral-200 open:bg-white open:shadow-sm transition-all">
              <summary class="font-semibold text-neutral-900 cursor-pointer list-none flex items-center justify-between">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                Our clinic is located at {{ fullAddressString }}. You can easily find directions using our interactive map above.
              </p>
            </details>

            <details class="group bg-neutral-50 rounded-2xl p-6 border border-neutral-200 open:bg-white open:shadow-sm transition-all">
              <summary class="font-semibold text-neutral-900 cursor-pointer list-none flex items-center justify-between">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                You can easily book an appointment by calling us directly at {{ phone || 'our contact number' }} or by sending us a message through our contact form.
              </p>
            </details>

            <details class="group bg-neutral-50 rounded-2xl p-6 border border-neutral-200 open:bg-white open:shadow-sm transition-all">
              <summary class="font-semibold text-neutral-900 cursor-pointer list-none flex items-center justify-between">
                <span>What dental services do you provide?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                We provide general dentistry, cosmetic dental care, routine check-ups, and painless dental procedures delivered by experienced professionals.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">Get in Touch</span>
              <h2 class="text-3xl font-bold text-neutral-900 tracking-tight">Contact {{ title }}</h2>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Have questions or need to book an appointment? Reach out to us via phone or send us an enquiry using the form.
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="phone" class="flex items-center gap-4 bg-white p-4 rounded-2xl border border-neutral-200 shadow-xs">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-500 font-medium">Phone</div>
                    <a :href="`tel:${phone}`" class="text-sm font-semibold text-neutral-900 hover:text-(--brand-ink)">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 bg-white p-4 rounded-2xl border border-neutral-200 shadow-xs">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-500 font-medium">Location</div>
                    <div class="text-sm font-semibold text-neutral-900">{{ fullAddressString }}</div>
                  </div>
                </div>

                <div class="flex items-center gap-4 bg-white p-4 rounded-2xl border border-neutral-200 shadow-xs">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-500 font-medium">Hours</div>
                    <div class="text-sm font-semibold text-neutral-900">Mon - Fri: 4 PM - 9 PM</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl p-8 sm:p-10 border border-neutral-200 shadow-sm">
                <h3 class="text-xl font-bold text-neutral-900 mb-6">Send Us a Message</h3>

                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input type="text" id="website-hp" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="contact-name" class="block text-sm font-semibold text-neutral-700">Full Name <span class="text-red-500">*</span></label>
                      <input 
                        id="contact-name"
                        type="text" 
                        v-model="contactForm.name" 
                        required
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="contact-email" class="block text-sm font-semibold text-neutral-700">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        id="contact-email"
                        type="email" 
                        v-model="contactForm.email" 
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="contact-phone" class="block text-sm font-semibold text-neutral-700">Phone Number (Optional)</label>
                    <input 
                      id="contact-phone"
                      type="tel" 
                      v-model="contactForm.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 1234567"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-message" class="block text-sm font-semibold text-neutral-700">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="contact-message"
                      v-model="contactForm.message" 
                      required
                      maxlength="2000"
                      rows="4"
                      placeholder="How can we help you with your dental care?"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm resize-y"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                    {{ formErrorMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm font-medium space-y-1" aria-live="polite">
                    <div>Your email application should have opened with your message.</div>
                    <div class="text-xs text-emerald-700">If it did not, please contact us directly at <span class="font-semibold">info@32dentalcare.example</span> or call <span class="font-semibold">{{ phone }}</span>.</div>
                  </div>

                  <div class="space-y-3 pt-2">
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full h-12 inline-flex items-center justify-center gap-2 px-8 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-md transition-colors disabled:opacity-50 cursor-pointer"
                    >
                      <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                      <span>Send Enquiry</span>
                    </button>
                    <p class="text-xs text-neutral-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-(--brand) flex items-center justify-center text-white font-bold text-xl">
                32
              </div>
              <span class="font-bold text-lg text-white tracking-tight">{{ title }}</span>
            </div>
            <p class="text-sm text-neutral-400 max-w-sm leading-relaxed">
              Professional dental clinic providing quality oral care, routine check-ups, and painless procedures in {{ borough || city }}.
            </p>
          </div>

          <div class="space-y-3">
            <div class="font-semibold text-white text-sm">Quick Links</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li v-if="allReviews.length > 0"><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours & Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <div class="font-semibold text-white text-sm">Contact Info</div>
            <ul class="space-y-2 text-sm">
              <li v-if="phone"><a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a></li>
              <li><span>{{ fullAddressString }}</span></li>
              <li><span>Mon - Fri: 4 PM - 9 PM</span></li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <div>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</div>
          <div class="flex items-center gap-6">
            <a href="#" class="hover:text-neutral-400 transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-neutral-400 transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a 
        v-if="phone" 
        :href="`tel:${phone}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-sm"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-neutral-100 text-neutral-800 font-semibold text-sm border border-neutral-300"
      >
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
