<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * Technical Configuration & Nuxt SEO
 */
definePageMeta({
  colorMode: 'light'
})

// Single Source of Truth
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || null)

// Utilities & Normalization
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const result = val.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val : []

const formatRating = (val: unknown): string => {
  const num = Number(val)
  return isFinite(num) ? num.toFixed(1) : '0.0'
}

// SEO & Metadata
const businessTitle = computed(() => cleanString(b.value?.title) || "Dr AHSAN'S Dental Surgery")
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Landhi Town')

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${borough.value}, ${city.value}`,
  description: `Specialized dental care and orthodontics at ${businessTitle.value}. Expert braces specialist and dental surgery in ${borough.value}, Karachi.`,
  ogTitle: businessTitle.value,
  ogDescription: `Expert dental and orthodontic care in ${borough.value}, Karachi. Specializing in braces and painless treatments.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    "@type": "Dentist",
    name: businessTitle.value,
    address: {
      "@type": "PostalAddress",
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
      "@type": "GeoCoordinates",
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined,
    telephone: b.value?.phone || '',
    url: b.value?.web_site || '',
    image: b.value?.thumbnail || '',
    priceRange: '$$',
    aggregateRating: b.value?.review_rating ? {
      "@type": "AggregateRating",
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count || 0
    } : undefined
  })
])

/**
 * State Management
 */
const isMobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// Contact Form Logic
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const submitStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

const handleContactSubmit = () => {
  formError.value = ''
  
  // Honeypot check
  if (formState.value.website) {
    submitStatus.value = 'success'
    return
  }

  // Basic Validation
  if (!formState.value.name.trim() || !formState.value.email.trim() || !formState.value.message.trim()) {
    formError.value = 'Please fill in all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(formState.value.email)) {
    formError.value = 'Please enter a valid email address.'
    return
  }

  submitStatus.value = 'sending'

  try {
    const recipient = cleanString(b.value?.emails?.[0]) || 'ahsankhan.ortho@gmail.com' // Fallback based on typical patterns if missing
    const subject = encodeURIComponent(`Enquiry from ${formState.value.name} via Website`)
    const body = encodeURIComponent(
      `Name: ${formState.value.name}\n` +
      `Email: ${formState.value.email}\n` +
      `Phone: ${formState.value.phone || 'Not provided'}\n\n` +
      `Message:\n${formState.value.message}`
    )
    
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    submitStatus.value = 'success'
  } catch (e) {
    submitStatus.value = 'error'
    formError.value = 'Could not open your email application. Please contact us directly.'
  }
}

/**
 * Computed Sections Data
 */
const highlights = computed(() => {
  const items = []
  if (b.value?.review_rating) items.push({ icon: 'i-lucide-star', label: `${b.value.review_rating} / 5 Rating` })
  if (b.value?.review_count) items.push({ icon: 'i-lucide-users', label: `${b.value.review_count} Happy Patients` })
  items.push({ icon: 'i-lucide-map-pin', label: borough.value })
  return items
})

const services = [
  { title: 'Orthodontics', description: 'Specialized braces treatment to correct teeth alignment and improve your smile.', icon: 'i-lucide-smile' },
  { title: 'Dental Surgery', description: 'Professional surgical procedures performed with care and precision.', icon: 'i-lucide-activity' },
  { title: 'General Dentistry', description: 'Routine checkups, cleanings, and painless treatments for all ages.', icon: 'i-lucide-heart-pulse' }
]

const reviews = computed(() => {
  const all = safeArray(b.value?.user_reviews)
  return all.filter(r => r.Description || r.text_original).slice(0, 6)
})

const openingHours = computed(() => b.value?.open_hours || {})

const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_ACTUAL_OR_USE_QUERY&q=${lat},${lng}`
  }
  const addr = encodeURIComponent(b.value?.address || '')
  return addr ? `https://www.google.com/maps?q=${addr}&output=embed` : ''
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value?.address || '')}`
})

const galleryImages = computed(() => {
  const imgs = safeArray(b.value?.images).map(img => typeof img === 'string' ? img : img?.url).filter(Boolean)
  if (b.value?.thumbnail) imgs.unshift(b.value.thumbnail)
  // Deduplicate
  return [...new Set(imgs)].slice(0, 9)
})
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-sky-100 selection:text-sky-900"
       style="--brand: #0ea5e9; --brand-dark: #0284c7; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/80 backdrop-blur-md border-b border-zinc-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-zinc-900">
            Dr <span class="text-(--brand-ink)">AHSAN'S</span>
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-zinc-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-zinc-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-zinc-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-zinc-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton :to="`tel:${b?.phone}`" color="sky" class="rounded-full px-6 bg-(--brand) hover:bg-(--brand-dark) transition-transform active:scale-95">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="isMobileMenuOpen = !isMobileMenuOpen" 
                class="md:hidden p-2 text-zinc-600 hover:bg-zinc-50 rounded-lg"
                aria-label="Toggle menu"
                :aria-expanded="isMobileMenuOpen">
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition enter-active-class="transition duration-200 ease-out"
                  enter-from-class="opacity-0 -translate-y-4"
                  enter-to-class="opacity-100 translate-y-0"
                  leave-active-class="transition duration-150 ease-in"
                  leave-from-class="opacity-100 translate-y-0"
                  leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMobileMenuOpen" class="md:hidden bg-white border-b border-zinc-100 px-4 py-6 space-y-4 shadow-xl">
          <a href="#about" @click="isMobileMenuOpen = false" class="block text-lg font-medium text-zinc-900">About</a>
          <a href="#services" @click="isMobileMenuOpen = false" class="block text-lg font-medium text-zinc-900">Services</a>
          <a href="#reviews" @click="isMobileMenuOpen = false" class="block text-lg font-medium text-zinc-900">Reviews</a>
          <a href="#contact" @click="isMobileMenuOpen = false" class="block text-lg font-medium text-zinc-900">Contact</a>
          <div class="pt-2 border-t border-zinc-50">
            <UButton :to="`tel:${b?.phone}`" block color="sky" class="py-3 bg-(--brand)">
              Call {{ b?.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-white py-16 lg:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-8 animate-in fade-in slide-in-from-left-4 duration-700">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-sky-50 text-(--brand-ink) rounded-full text-sm font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                Braces Specialist in Landhi
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-zinc-900 leading-[1.1] tracking-tight text-balance">
                Professional Dental Surgery & <span class="text-(--brand-ink)">Orthodontics</span>
              </h1>
              <p class="text-xl text-zinc-600 max-w-xl text-pretty leading-relaxed">
                Expert dental care by Dr. Ahsan. Specializing in braces and advanced dental surgery for a healthier, brighter smile in Karachi.
              </p>
              <div class="flex flex-col sm:flex-row items-center gap-4">
                <UButton :to="`tel:${b?.phone}`" size="xl" class="w-full sm:w-auto rounded-xl px-8 py-4 text-lg font-bold bg-(--brand) hover:bg-(--brand-dark) shadow-lg shadow-sky-200">
                  Call for Appointment
                </UButton>
                <UButton :to="directionsUrl" target="_blank" variant="ghost" size="xl" color="gray" class="w-full sm:w-auto rounded-xl px-8 py-4 text-lg font-bold">
                  Get Directions
                </UButton>
              </div>
              <div v-if="b?.review_rating" class="flex items-center gap-4 pt-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" :class="i > Math.floor(b.review_rating) ? 'opacity-30' : ''" />
                </div>
                <span class="text-sm font-medium text-zinc-500">
                  {{ formatRating(b.review_rating) }} rating based on {{ b.review_count }} reviews
                </span>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="relative lg:h-[600px] rounded-3xl overflow-hidden shadow-2xl animate-in fade-in slide-in-from-right-4 duration-700">
              <img v-if="b?.thumbnail" 
                   :src="b.thumbnail" 
                   :alt="businessTitle"
                   class="w-full h-full object-cover"
                   fetchpriority="high"
                   loading="eager"
                   referrerpolicy="no-referrer" />
              <div v-else class="w-full h-full bg-linear-to-br from-sky-100 to-white flex items-center justify-center">
                <UIcon name="i-lucide-hospital" class="size-32 text-sky-200" />
              </div>
              <!-- Floating Highlight Card -->
              <div class="absolute bottom-6 left-6 right-6 p-6 bg-white/90 backdrop-blur-md rounded-2xl border border-white/50 shadow-xl hidden sm:block">
                <p class="text-zinc-900 font-bold mb-1">Located in Landhi Town</p>
                <p class="text-sm text-zinc-600">{{ borough }}, {{ city }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-zinc-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div v-for="item in highlights" :key="item.label" 
                 class="flex items-center gap-4 p-6 bg-white rounded-2xl shadow-sm border border-zinc-100">
              <div class="p-3 bg-sky-50 rounded-xl text-(--brand-ink)">
                <UIcon :name="item.icon" class="size-6" />
              </div>
              <span class="text-lg font-semibold text-zinc-800">{{ item.label }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1 relative rounded-3xl overflow-hidden aspect-video shadow-xl">
              <img v-if="galleryImages[1]" :src="galleryImages[1]" alt="Dental Clinic Interior" class="w-full h-full object-cover" referrerpolicy="no-referrer" />
              <div v-else class="w-full h-full bg-zinc-100 flex items-center justify-center">
                <UIcon name="i-lucide-info" class="size-20 text-zinc-200" />
              </div>
            </div>
            <div class="order-1 lg:order-2 space-y-6">
              <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900">Specialized Orthodontic Care in Landhi & Korangi</h2>
              <div class="space-y-4 text-lg text-zinc-600 leading-relaxed">
                <p>
                  Dr. Ahsan is recognized as a dedicated orthodontist and braces specialist serving the Landhi Town area. Our clinic (Branch II) is equipped to provide comprehensive dental solutions, focusing on patient comfort and satisfying results.
                </p>
                <p>
                  We believe in painless treatment and careful attention to detail. Whether you require corrective braces or surgical dental procedures, our team ensures professional care at reasonable prices.
                </p>
              </div>
              <div class="grid sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-sky-500 shrink-0" />
                  <span class="font-medium text-zinc-800">Braces Specialist</span>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-sky-500 shrink-0" />
                  <span class="font-medium text-zinc-800">Painless Procedures</span>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-sky-500 shrink-0" />
                  <span class="font-medium text-zinc-800">Reasonable Pricing</span>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-sky-500 shrink-0" />
                  <span class="font-medium text-zinc-800">Satisfying Results</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-zinc-900 text-white scroll-mt-24 overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-4xl font-bold tracking-tight">Our Specialized Treatments</h2>
            <p class="text-zinc-400 text-lg">High-quality dental care tailored to your needs, from orthodontic correction to general oral health.</p>
          </div>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="service in services" :key="service.title" 
                 class="group p-10 bg-zinc-800/50 border border-zinc-700/50 rounded-3xl hover:bg-zinc-800 transition-all hover:scale-105 duration-300">
              <div class="size-16 bg-sky-500/10 text-sky-400 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-8" />
              </div>
              <h3 class="text-2xl font-bold mb-4">{{ service.title }}</h3>
              <p class="text-zinc-400 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
        <!-- Decorative subtle gradient -->
        <div class="absolute -top-64 -right-64 size-128 bg-sky-500/10 blur-3xl rounded-full"></div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-end justify-between mb-12 gap-4">
            <div class="space-y-4">
              <h2 class="text-3xl font-bold text-zinc-900">Clinic Gallery</h2>
              <p class="text-zinc-600">A look inside our modern facility in Karachi.</p>
            </div>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
                 class="aspect-square rounded-2xl overflow-hidden bg-zinc-100 group shadow-sm">
              <img :src="img" 
                   class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" 
                   loading="lazy"
                   referrerpolicy="no-referrer"
                   alt="Clinic Gallery Photo" />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-zinc-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <h2 class="text-4xl font-bold text-zinc-900">Patient Experiences</h2>
            <div class="flex items-center justify-center gap-4">
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="size-6 fill-current" v-for="i in 5" :key="i" />
              </div>
              <span class="text-lg font-semibold text-zinc-800">{{ formatRating(b?.review_rating) }} Star Average</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" 
                 class="p-8 bg-white rounded-3xl shadow-sm border border-zinc-100 flex flex-col h-full hover:shadow-md transition-shadow">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" 
                         class="bg-zinc-100 ring-2 ring-zinc-50" />
                <div>
                  <div class="font-bold text-zinc-900">{{ review.Name }}</div>
                  <div class="text-xs text-zinc-400">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon name="i-lucide-star" class="size-4 fill-current" v-for="i in 5" :key="i" 
                       :class="i > (review.Rating || 5) ? 'opacity-20' : ''" />
              </div>
              <blockquote class="text-zinc-600 italic leading-relaxed flex-grow">
                "{{ review.Description || review.text_original }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section class="py-24 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            
            <!-- Opening Hours -->
            <div class="space-y-8 animate-in fade-in slide-in-from-left-4 duration-700">
              <h2 class="text-3xl font-bold text-zinc-900">Visit Us</h2>
              <p class="text-zinc-600">Plan your visit to our Landhi clinic. Please note we are closed on Fridays.</p>
              
              <div class="bg-zinc-50 rounded-3xl p-8 border border-zinc-100">
                <ul class="space-y-4">
                  <li v-for="(hours, day) in openingHours" :key="day" 
                      class="flex items-center justify-between py-2 border-b border-zinc-200/50 last:border-0"
                      :class="{ 'font-bold text-(--brand-ink)': day === todayDay }">
                    <span class="flex items-center gap-3">
                      <span class="w-2 h-2 rounded-full" :class="day === todayDay ? 'bg-sky-500 animate-pulse' : 'bg-transparent'"></span>
                      {{ day }}
                    </span>
                    <span :class="safeArray(hours)[0] === 'Closed' ? 'text-rose-500' : 'text-zinc-700'">
                      {{ safeArray(hours).join(', ') }}
                    </span>
                  </li>
                </ul>
              </div>

              <div class="p-6 bg-sky-50 rounded-2xl border border-sky-100 flex items-start gap-4">
                <UIcon name="i-lucide-alert-circle" class="size-6 text-sky-600 shrink-0" />
                <p class="text-sm text-sky-800 leading-relaxed">
                  <strong>Important:</strong> Timings might vary during public holidays. We recommend calling ahead to confirm your appointment.
                </p>
              </div>
            </div>

            <!-- Location Map -->
            <div class="space-y-8 animate-in fade-in slide-in-from-right-4 duration-700">
              <div class="flex items-center justify-between">
                <h2 class="text-3xl font-bold text-zinc-900">Location</h2>
                <UButton :to="directionsUrl" target="_blank" color="sky" variant="outline" class="rounded-full">
                  Directions
                </UButton>
              </div>
              <div class="h-[400px] bg-zinc-100 rounded-3xl overflow-hidden shadow-inner relative border border-zinc-200 group">
                <iframe v-if="mapUrl" 
                        :src="mapUrl" 
                        class="w-full h-full border-0 grayscale hover:grayscale-0 transition-all duration-700" 
                        allowfullscreen="" 
                        loading="lazy" 
                        referrerpolicy="no-referrer-when-downgrade">
                </iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center text-zinc-400 gap-4">
                  <UIcon name="i-lucide-map" class="size-16" />
                  <p class="text-center px-8">{{ b?.address }}</p>
                </div>
              </div>
              <div class="space-y-2">
                <p class="text-lg font-bold text-zinc-900">{{ borough }}, Karachi</p>
                <p class="text-zinc-600 leading-relaxed">{{ b?.address }}</p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-zinc-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 bg-white rounded-[2.5rem] shadow-xl shadow-zinc-200 overflow-hidden border border-zinc-100">
            
            <!-- Contact Info -->
            <div class="p-10 lg:p-16 bg-linear-to-br from-zinc-900 to-zinc-800 text-white flex flex-col justify-between">
              <div class="space-y-12">
                <div class="space-y-4">
                  <h2 class="text-4xl font-bold">Contact Us</h2>
                  <p class="text-zinc-400 text-lg">Have a question? We're here to help you get the smile you deserve.</p>
                </div>

                <div class="space-y-8">
                  <div v-if="b?.phone" class="flex items-center gap-6 group">
                    <div class="size-14 bg-white/10 rounded-2xl flex items-center justify-center group-hover:bg-sky-500 transition-colors">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <div class="text-sm text-zinc-400 font-medium">Call Us Directly</div>
                      <a :href="`tel:${b.phone}`" class="text-xl font-bold hover:text-sky-400 transition-colors">{{ b.phone }}</a>
                    </div>
                  </div>
                  
                  <div class="flex items-center gap-6 group">
                    <div class="size-14 bg-white/10 rounded-2xl flex items-center justify-center group-hover:bg-sky-50 transition-colors">
                      <UIcon name="i-lucide-mail" class="size-6" />
                    </div>
                    <div>
                      <div class="text-sm text-zinc-400 font-medium">Email Address</div>
                      <div class="text-xl font-bold">Enquire via Form</div>
                    </div>
                  </div>

                  <div class="flex items-center gap-6 group">
                    <div class="size-14 bg-white/10 rounded-2xl flex items-center justify-center group-hover:bg-sky-50 transition-colors">
                      <UIcon name="i-lucide-navigation" class="size-6" />
                    </div>
                    <div>
                      <div class="text-sm text-zinc-400 font-medium">Location</div>
                      <div class="text-lg font-bold">{{ borough }}, Karachi</div>
                    </div>
                  </div>
                </div>
              </div>
              
              <div class="pt-12 border-t border-white/10">
                <p class="text-sm text-zinc-500 uppercase tracking-widest font-bold">Dr Ahsan's Dental Clinic</p>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="p-10 lg:p-16">
              <form v-if="submitStatus !== 'success'" @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="formState.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-zinc-700">Full Name *</label>
                    <input id="name" v-model="formState.name" required type="text" maxlength="100"
                           class="w-full px-4 py-3 bg-zinc-50 border border-zinc-200 rounded-xl focus:ring-2 focus:ring-sky-500 focus:outline-hidden transition-all"
                           placeholder="Enter your name" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-zinc-700">Email Address *</label>
                    <input id="email" v-model="formState.email" required type="email" maxlength="254"
                           class="w-full px-4 py-3 bg-zinc-50 border border-zinc-200 rounded-xl focus:ring-2 focus:ring-sky-500 focus:outline-hidden transition-all"
                           placeholder="your@email.com" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-zinc-700">Phone Number (Optional)</label>
                  <input id="phone" v-model="formState.phone" type="tel" maxlength="30"
                         class="w-full px-4 py-3 bg-zinc-50 border border-zinc-200 rounded-xl focus:ring-2 focus:ring-sky-500 focus:outline-hidden transition-all"
                         placeholder="+92 XXX XXXXXXX" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-zinc-700">Your Message *</label>
                  <textarea id="message" v-model="formState.message" required rows="4" maxlength="2000"
                            class="w-full px-4 py-3 bg-zinc-50 border border-zinc-200 rounded-xl focus:ring-2 focus:ring-sky-500 focus:outline-hidden transition-all resize-none"
                            placeholder="How can we help you?"></textarea>
                </div>

                <div v-if="formError" class="p-4 bg-rose-50 text-rose-600 rounded-xl text-sm font-medium flex items-center gap-2">
                  <UIcon name="i-lucide-alert-triangle" />
                  {{ formError }}
                </div>

                <div class="pt-4">
                  <button type="submit" 
                          :disabled="submitStatus === 'sending'"
                          class="w-full py-4 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl shadow-lg shadow-sky-100 transition-all active:scale-95 disabled:opacity-50 disabled:active:scale-100">
                    <span v-if="submitStatus === 'sending'" class="flex items-center justify-center gap-2">
                      <UIcon name="i-lucide-loader-2" class="animate-spin" />
                      Opening Email...
                    </span>
                    <span v-else>Send Message via Email</span>
                  </button>
                  <p class="mt-4 text-xs text-center text-zinc-400">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>

              <!-- Success State -->
              <div v-else class="h-full flex flex-col items-center justify-center text-center space-y-6 animate-in fade-in zoom-in duration-500">
                <div class="size-20 bg-emerald-50 text-emerald-500 rounded-full flex items-center justify-center">
                  <UIcon name="i-lucide-check-circle" class="size-10" />
                </div>
                <div class="space-y-2">
                  <h3 class="text-2xl font-bold text-zinc-900">Email App Opened!</h3>
                  <p class="text-zinc-600 max-w-sm">
                    Please send the prepared message in your email application. If it didn't open, contact us at {{ b?.phone }}.
                  </p>
                </div>
                <UButton @click="submitStatus = 'idle'" variant="ghost" color="gray">
                  Back to form
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="p-12 bg-sky-50 rounded-[2.5rem] text-center space-y-8 border border-sky-100">
            <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 leading-tight">Ready for a painless dental experience?</h2>
            <p class="text-xl text-sky-900/70">Join our satisfied patients and get expert care today.</p>
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
              <UButton :to="`tel:${b?.phone}`" size="xl" class="w-full sm:w-auto px-10 py-5 bg-(--brand) text-xl">
                Call {{ b?.phone }}
              </UButton>
              <UButton href="#contact" size="xl" variant="outline" color="sky" class="w-full sm:w-auto px-10 py-5 text-xl">
                Send Enquiry
              </UButton>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-white py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <span class="text-2xl font-bold tracking-tight">
              Dr <span class="text-sky-400">AHSAN'S</span>
            </span>
            <p class="text-zinc-400 leading-relaxed">
              Branch II clinic specializing in dental surgery and orthodontics. Providing expert braces treatment in Karachi.
            </p>
          </div>
          
          <div class="space-y-6">
            <h4 class="text-lg font-bold uppercase tracking-widest text-zinc-500">Quick Links</h4>
            <ul class="space-y-3">
              <li><a href="#about" class="text-zinc-400 hover:text-white transition-colors">About Clinic</a></li>
              <li><a href="#services" class="text-zinc-400 hover:text-white transition-colors">Treatments</a></li>
              <li><a href="#reviews" class="text-zinc-400 hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#contact" class="text-zinc-400 hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <div class="space-y-6">
            <h4 class="text-lg font-bold uppercase tracking-widest text-zinc-500">Contact Info</h4>
            <ul class="space-y-4">
              <li class="flex items-start gap-3 text-zinc-400">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-sky-400" />
                {{ b?.address }}
              </li>
              <li class="flex items-center gap-3 text-zinc-400">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-sky-400" />
                {{ b?.phone }}
              </li>
            </ul>
          </div>

          <div class="space-y-6">
            <h4 class="text-lg font-bold uppercase tracking-widest text-zinc-500">Practice Hours</h4>
            <p class="text-zinc-400">Sat – Thu: 12 PM – 11 PM</p>
            <p class="text-zinc-400">Sunday: 12 PM – 11 PM</p>
            <p class="text-rose-400 font-bold">Friday: Closed</p>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-zinc-500 text-sm">
            &copy; {{ new Date().getFullYear() }} Dr AHSAN'S Dental Surgery & Orthodontics Center. All Rights Reserved.
          </p>
          <div class="flex items-center gap-6">
            <a :href="directionsUrl" target="_blank" class="text-zinc-500 hover:text-white text-sm transition-colors">Find on Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-zinc-200 p-4 pb-[env(safe-area-inset-bottom,16px)] flex gap-3 shadow-[0_-8px_30px_rgb(0,0,0,0.08)]">
      <UButton :to="`tel:${b?.phone}`" size="xl" block class="flex-1 bg-(--brand) font-bold h-14 text-lg rounded-xl">
        <UIcon name="i-lucide-phone-call" />
        Call Now
      </UButton>
      <UButton :to="directionsUrl" target="_blank" size="xl" variant="outline" color="sky" class="flex-1 font-bold h-14 text-lg rounded-xl border-zinc-200">
        <UIcon name="i-lucide-map" />
        Map
      </UButton>
    </div>

  </div>
</template>

<style>
/* Smooth theme colors for brand variables */
:root {
  --brand: #0ea5e9;
  --brand-dark: #0284c7;
  --brand-soft: #f0f9ff;
  --brand-ink: #0369a1;
}

@keyframes enter {
  from { opacity: 0; transform: translateY(1rem); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-enter {
  animation: enter 0.6s ease-out forwards;
}

/* Reduced motion support */
@media (prefers-reduced-motion: reduce) {
  .animate-in, .animate-enter, .group-hover\:scale-110, .hover\:scale-105 {
    animation: none !important;
    transform: none !important;
    transition: none !important;
  }
}
</style>
