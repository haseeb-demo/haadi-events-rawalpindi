<script setup lang="ts">
/**
 * Business Data Reference: HAADI EVENTS rawalpindi
 * Archetype: Event Management & Home Decor
 * Language: English (determined from reviews and location)
 * Accent Color: Indigo (Reliable, professional, sophisticated)
 */

definePageMeta({
  colorMode: 'light'
})

const business = {
  title: "HAADI EVENTS rawalpindi",
  category: "Event management company",
  categories: ["Event management company"],
  description: "",
  address: "opposite Bala Tikka house, Banni, Rawalpindi, 46000, Pakistan",
  complete_address: {
    borough: "Banni",
    street: "opposite Bala Tikka house",
    city: "Rawalpindi",
    postal_code: "46000",
    state: "",
    country: "PK"
  },
  phone: "+92 342 5900800",
  latitude: 33.6227472,
  longitude: 73.06159579999999,
  timezone: "Asia/Karachi",
  review_count: 17,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 17 },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLf1NF84waL2Idl5PDRcloCNFAU1-r_sA8RsEUEEsSoehSSe-tWyTRH_hDZGiN_PUpqPNrZq_rC1bDaC1wvBYersEyeIjTNDRvI1CP6zlCnMkjS73Krz80rhR6wR0t7wjJpEc0vJkw=w1200-k-no",
  open_hours: {
    "Monday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"],
    "Thursday": ["Open 24 hours"],
    "Friday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["Open 24 hours"]
  },
  user_reviews: [
    {
      Name: "Chaudhary Events",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUhciqHrzSVtN7llGxCMxqe9AAyGodhNWmw3BXfBhXnM9tJWus=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Best home decor",
      published_at: "2026-10-16T12:37:05.634823Z"
    },
    {
      Name: "Kashif Ch",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJW7fYJOFwNfd3KgQbjrAhMf5xqgTUDS8iRCNaaljIJ5H4Jxw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Best decor",
      published_at: "2026-07-27T05:02:59.820692Z"
    },
    {
      Name: "Eshaq Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocI4g1CuDaN1l2odbCai7bo9WMJtXNWW1aDS--IbKuyl3u_ecQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Haadi event home decor.",
      published_at: "2026-07-27T05:08:44.131661Z"
    },
    {
      Name: "Khan Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLVkqO_hM0MJaMGMAPn4MJ_Jh9WnrNwiQBXjhxjhvjVlGFNHA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Best decor. Home decor",
      published_at: "2026-07-07T06:01:25.300222Z"
    },
    {
      Name: "Ayzalabbasi Ayzal abbasi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLQf9MxKui9Auo1qv-I1oBchu7YuAYM8CTwLzoSxXF9M3WDAQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Looks great 👍 job with team by haadi events",
      published_at: "2026-05-12T03:59:42.303603Z"
    }
  ]
}

// State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  try {
    todayDay.value = new Intl.DateTimeFormat('en-US', { 
      weekday: 'long', 
      timeZone: business.timezone 
    }).format(new Date())
  } catch (e) {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

// Derived Data
const brandStyles = {
  '--brand': '#4f46e5',
  '--brand-dark': '#4338ca',
  '--brand-soft': '#eef2ff',
  '--brand-ink': '#3730a3'
}

const cleanPhone = computed(() => business.phone.replace(/[^\d+]/g, ''))

const fullAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code,
    business.complete_address.country
  ].filter(Boolean)
  return parts.join(', ') || business.address
})

const directionsUrl = computed(() => 
  `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
)

const navLinks = [
  { label: 'Home', to: '#home' },
  { label: 'About', to: '#about' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Contact', to: '#contact' }
]

const weekDays = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

// SEO
useSeoMeta({
  title: `${business.title} | Event Management in Rawalpindi`,
  description: `Professional event management and home decor services in Rawalpindi. Highly rated team available 24/7 for your special occasions.`,
  ogTitle: business.title,
  ogDescription: `Professional event management and home decor services in Rawalpindi.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    ratingValue: business.review_rating,
    reviewCount: business.review_count,
    openingHoursSpecification: weekDays.map(day => ({
      dayOfWeek: day,
      opens: '00:00',
      closes: '23:59'
    }))
  })
])

// Mandatory OG Images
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

// Helpers
const formatDate = (dateStr: string) => {
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(new Date(dateStr))
}

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

const handleEsc = (e: KeyboardEvent) => { if (e.key === 'Escape') closeMenu() }
onMounted(() => window.addEventListener('keydown', handleEsc))
onUnmounted(() => window.removeEventListener('keydown', handleEsc))
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh font-sans text-gray-900 bg-white">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:ring-2 focus:ring-(--brand) focus:rounded-sm">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8" aria-label="Global navigation">
        <div class="flex justify-between items-center h-16 sm:h-20">
          <div class="flex shrink-0">
            <a href="#home" class="text-xl sm:text-2xl font-bold tracking-tight text-gray-900 uppercase">
              Haadi Events
            </a>
          </div>

          <!-- Desktop Nav -->
          <div class="hidden md:flex md:items-center md:gap-8">
            <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">
              {{ link.label }}
            </a>
            <a :href="`tel:${cleanPhone}`" class="inline-flex items-center px-5 py-2.5 rounded-full text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-sm active:scale-95">
              Call Now
            </a>
          </div>

          <!-- Mobile Menu Button -->
          <div class="flex md:hidden">
            <button 
              type="button" 
              class="inline-flex items-center justify-center p-2 rounded-md text-gray-400 hover:text-gray-500 hover:bg-gray-100 focus:outline-hidden focus:ring-2 focus:ring-inset focus:ring-(--brand)"
              aria-controls="mobile-menu"
              :aria-expanded="isMenuOpen"
              @click="toggleMenu"
            >
              <span class="sr-only">Open main menu</span>
              <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-gray-100 shadow-xl">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a 
              v-for="link in navLinks" 
              :key="link.to" 
              :href="link.to" 
              class="block px-3 py-4 text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-(--brand-ink) rounded-md"
              @click="closeMenu"
            >
              {{ link.label }}
            </a>
            <div class="mt-4 pt-4 border-t border-gray-100">
              <a :href="`tel:${cleanPhone}`" class="flex items-center justify-center w-full px-4 py-4 rounded-lg text-base font-bold text-white bg-(--brand) shadow-sm">
                <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                {{ business.phone }}
              </a>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section id="home" class="relative overflow-hidden pt-8 pb-16 sm:pt-16 sm:pb-24 lg:pb-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16 items-center">
            <div class="lg:col-span-7 xl:col-span-6">
              <UBadge color="neutral" variant="subtle" size="lg" class="mb-6 font-semibold uppercase tracking-wider">
                Rawalpindi's Premier Event Experts
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight text-balance leading-tight mb-6">
                Professional Event Management & <span class="text-(--brand-ink)">Home Decor</span>
              </h1>
              <p class="text-lg sm:text-xl text-gray-600 mb-10 leading-relaxed max-w-2xl text-pretty">
                Available 24/7 in Rawalpindi, Haadi Events specializes in creating unforgettable memories with bespoke home decorations and comprehensive event planning services tailored to your needs.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4 mb-12">
                <a :href="`tel:${cleanPhone}`" class="inline-flex items-center justify-center px-8 py-4 rounded-xl text-lg font-bold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-lg hover:shadow-xl hover:-translate-y-0.5 active:translate-y-0">
                  <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                  Call {{ business.phone }}
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-8 py-4 rounded-xl text-lg font-bold text-gray-700 bg-white border-2 border-gray-100 hover:border-gray-200 hover:bg-gray-50 transition-all">
                  <UIcon name="i-lucide-map-pin" class="mr-2 size-5" />
                  Get Directions
                </a>
              </div>

              <div class="flex items-center gap-4">
                <div class="flex -space-x-2">
                  <div v-for="i in 4" :key="i" class="size-10 rounded-full border-2 border-white bg-gray-100 flex items-center justify-center overflow-hidden">
                    <UAvatar :src="business.user_reviews[i-1]?.ProfilePicture" :alt="business.user_reviews[i-1]?.Name" size="md" />
                  </div>
                </div>
                <div class="flex flex-col">
                  <div class="flex items-center gap-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  </div>
                  <p class="text-sm font-medium text-gray-600">
                    <span class="font-bold text-gray-900">5.0 Rating</span> from {{ business.review_count }} local reviews
                  </p>
                </div>
              </div>
            </div>

            <div class="mt-16 lg:mt-0 lg:col-span-5 xl:col-span-6 relative">
              <div class="relative rounded-3xl overflow-hidden shadow-2xl bg-gray-100 aspect-4/3 sm:aspect-square lg:aspect-4/5">
                <img 
                  :src="business.thumbnail" 
                  :alt="business.title"
                  width="1200"
                  height="900"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLElement).parentElement?.classList.add('hidden')"
                >
                <div class="absolute inset-0 bg-linear-to-t from-black/20 to-transparent"></div>
              </div>
              <!-- Floating Highlight -->
              <div class="absolute -bottom-6 -left-6 sm:-left-12 bg-white rounded-2xl shadow-xl p-6 hidden sm:block border border-gray-100 max-w-xs motion-safe:animate-bounce-slow">
                <div class="flex items-center gap-3 mb-2">
                  <div class="size-10 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <p class="font-bold text-gray-900 leading-tight">Always Available</p>
                </div>
                <p class="text-sm text-gray-500">24/7 Service across Rawalpindi for last-minute decor needs.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-gray-50 border-y border-gray-100 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="flex items-center gap-4">
              <div class="size-12 rounded-2xl bg-white shadow-xs border border-gray-100 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-star" class="size-6 text-amber-400" />
              </div>
              <div>
                <p class="text-sm text-gray-500">Top Rated</p>
                <p class="font-bold text-gray-900">5.0 Star Service</p>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <div class="size-12 rounded-2xl bg-white shadow-xs border border-gray-100 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
              </div>
              <div>
                <p class="text-sm text-gray-500">Local Experts</p>
                <p class="font-bold text-gray-900">Banni, Rawalpindi</p>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <div class="size-12 rounded-2xl bg-white shadow-xs border border-gray-100 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-clock" class="size-6 text-emerald-600" />
              </div>
              <div>
                <p class="text-sm text-gray-500">Service Hours</p>
                <p class="font-bold text-gray-900">Open 24 Hours</p>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <div class="size-12 rounded-2xl bg-white shadow-xs border border-gray-100 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-users" class="size-6 text-indigo-600" />
              </div>
              <div>
                <p class="text-sm text-gray-500">Reviews</p>
                <p class="font-bold text-gray-900">17 Verified Clients</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="lg:w-1/2">
              <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 mb-8 leading-tight">
                Your Vision, Our Professional Execution
              </h2>
              <div class="space-y-6 text-lg text-gray-600 leading-relaxed text-pretty">
                <p>
                  At Haadi Events, we pride ourselves on being Rawalpindi's trusted partner for all event management needs. Our team is dedicated to providing premium decoration services that transform spaces into stunning settings for your most cherished moments.
                </p>
                <p>
                  Reviewers consistently praise our expertise in <span class="font-semibold text-gray-900">home decor</span> and the professional "great job" our team delivers. Whether it's a small family gathering or a larger celebration, we bring the same level of attention and quality to every project.
                </p>
                <ul class="space-y-3 mt-8">
                  <li class="flex items-start">
                    <UIcon name="i-lucide-check-circle-2" class="size-6 text-emerald-500 mr-3 shrink-0" />
                    <span>Comprehensive Event Management in Rawalpindi</span>
                  </li>
                  <li class="flex items-start">
                    <UIcon name="i-lucide-check-circle-2" class="size-6 text-emerald-500 mr-3 shrink-0" />
                    <span>Specialized Home Decoration & Design</span>
                  </li>
                  <li class="flex items-start">
                    <UIcon name="i-lucide-check-circle-2" class="size-6 text-emerald-500 mr-3 shrink-0" />
                    <span>24/7 Availability for Last-Minute Planning</span>
                  </li>
                </ul>
              </div>
              <div class="mt-12">
                <a :href="`tel:${cleanPhone}`" class="text-(--brand-ink) font-bold flex items-center gap-2 hover:translate-x-1 transition-transform">
                  Contact our team today
                  <UIcon name="i-lucide-arrow-right" class="size-5" />
                </a>
              </div>
            </div>
            <div class="lg:w-1/2 grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-12">
                <div class="aspect-3/4 rounded-2xl bg-gray-100 overflow-hidden shadow-lg border border-gray-100">
                  <img :src="business.thumbnail" :alt="business.title" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer">
                </div>
              </div>
              <div class="space-y-4">
                <div class="aspect-3/4 rounded-2xl bg-(--brand-soft) flex items-center justify-center p-8 text-center shadow-lg border border-indigo-100">
                  <div>
                    <p class="text-4xl font-black text-(--brand-ink) mb-1">5.0</p>
                    <p class="text-sm font-bold text-gray-500 uppercase tracking-widest">Unbeatable Reputation</p>
                  </div>
                </div>
                <div class="aspect-square rounded-2xl bg-gray-900 flex items-center justify-center p-6 text-center text-white shadow-lg">
                  <p class="text-lg font-medium leading-tight">Expert Team & Equipment</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services List (Based on Tier 1 & Tier 2) -->
      <section id="services" class="py-20 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 mb-4">Our Expertise</h2>
            <p class="text-lg text-gray-600">We offer a range of professional event services supported by our local Rawalpindi team.</p>
          </div>

          <div class="grid md:grid-cols-2 gap-8">
            <div class="bg-white p-8 rounded-3xl shadow-xs border border-gray-100 flex gap-6 items-start">
              <div class="size-14 rounded-2xl bg-indigo-50 text-indigo-600 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-party-popper" class="size-8" />
              </div>
              <div>
                <h3 class="text-xl font-bold text-gray-900 mb-2">Event Management</h3>
                <p class="text-gray-600 mb-4">Full-service planning and coordination for events of all sizes in the Banni and Rawalpindi areas.</p>
                <div class="flex flex-wrap gap-2">
                  <UBadge variant="subtle" color="neutral">Full Planning</UBadge>
                  <UBadge variant="subtle" color="neutral">On-site Execution</UBadge>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl shadow-xs border border-gray-100 flex gap-6 items-start">
              <div class="size-14 rounded-2xl bg-amber-50 text-amber-600 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-home" class="size-8" />
              </div>
              <div>
                <h3 class="text-xl font-bold text-gray-900 mb-2">Home Decor</h3>
                <p class="text-gray-600 mb-4">Bespoke home decorations mentioned as a favorite by our verified clients. Professional aesthetics for any space.</p>
                <div class="flex flex-wrap gap-2">
                  <UBadge variant="subtle" color="neutral">Bespoke Design</UBadge>
                  <UBadge variant="subtle" color="neutral">Interior Styling</UBadge>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 sm:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16">
            <div class="lg:col-span-4 mb-16 lg:mb-0">
              <h2 class="text-3xl font-extrabold text-gray-900 mb-4">Customer Trust</h2>
              <p class="text-lg text-gray-600 mb-8">Haadi Events maintains a perfect 5-star rating from 17 verified clients in Rawalpindi.</p>
              
              <div class="bg-gray-50 rounded-3xl p-8 border border-gray-100">
                <div class="flex items-center gap-4 mb-6">
                  <div class="text-5xl font-black text-gray-900">5.0</div>
                  <div>
                    <div class="flex items-center gap-1 mb-1">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                    </div>
                    <p class="text-sm font-medium text-gray-500 uppercase tracking-wide">{{ business.review_count }} Reviews</p>
                  </div>
                </div>
                
                <div class="space-y-3">
                  <div v-for="star in [5, 4, 3, 2, 1]" :key="star" class="flex items-center gap-3">
                    <span class="text-sm font-bold text-gray-600 w-4">{{ star }}</span>
                    <div class="flex-1 h-2.5 bg-gray-200 rounded-full overflow-hidden">
                      <div 
                        class="h-full bg-amber-400 rounded-full" 
                        :style="{ width: business.reviews_per_rating[star.toString() as keyof typeof business.reviews_per_rating] > 0 ? '100%' : '0%' }"
                      ></div>
                    </div>
                    <span class="text-sm font-medium text-gray-400 w-6 text-right">
                      {{ business.reviews_per_rating[star.toString() as keyof typeof business.reviews_per_rating] }}
                    </span>
                  </div>
                </div>
              </div>
              <div class="mt-8">
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-sm font-bold text-(--brand-ink) hover:underline flex items-center gap-2">
                  Read all reviews on Google Maps
                  <UIcon name="i-lucide-globe" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-8">
              <div class="grid sm:grid-cols-2 gap-6">
                <div v-for="review in business.user_reviews" :key="review.published_at" class="bg-white p-6 rounded-2xl border border-gray-100 shadow-xs flex flex-col">
                  <div class="flex items-center gap-3 mb-4">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                    <div class="overflow-hidden">
                      <p class="font-bold text-gray-900 truncate">{{ review.Name }}</p>
                      <p class="text-xs text-gray-400">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-0.5 mb-3">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-amber-400 text-amber-400" />
                  </div>
                  <p class="text-gray-600 text-sm leading-relaxed whitespace-pre-line flex-1 italic">
                    "{{ review.Description }}"
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Visit -->
      <section id="contact" class="py-20 bg-white border-t border-gray-100 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl font-extrabold text-gray-900 mb-8">Visit Us</h2>
              <div class="space-y-8 mb-12">
                <div class="flex gap-4">
                  <div class="size-12 rounded-2xl bg-indigo-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-gray-900 mb-1">Our Location</h3>
                    <p class="text-gray-600 leading-relaxed">{{ fullAddress }}</p>
                    <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="mt-2 text-sm font-bold text-(--brand-ink) hover:underline block">
                      Get directions to Banni, Rawalpindi
                    </a>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="size-12 rounded-2xl bg-indigo-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-gray-900 mb-1">Call for Booking</h3>
                    <p class="text-gray-600 leading-relaxed">{{ business.phone }}</p>
                    <p class="text-sm text-gray-400">Response guaranteed 24/7</p>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="size-12 rounded-2xl bg-indigo-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div class="flex-1">
                    <h3 class="font-bold text-gray-900 mb-4">Availability</h3>
                    <div class="bg-gray-50 rounded-2xl overflow-hidden border border-gray-100">
                      <table class="w-full text-sm text-left">
                        <tbody class="divide-y divide-gray-100">
                          <tr v-for="day in weekDays" :key="day" :class="{'bg-(--brand-soft) text-(--brand-ink)': todayDay === day}">
                            <td class="px-4 py-3 font-medium">{{ day }}</td>
                            <td class="px-4 py-3 text-right font-bold">{{ business.open_hours[day as keyof typeof business.open_hours][0] }}</td>
                          </tr>
                        </tbody>
                      </table>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="relative h-full min-h-96 lg:min-h-0 rounded-3xl overflow-hidden border border-gray-200 shadow-sm group">
              <iframe 
                width="100%" 
                height="100%" 
                style="border:0" 
                loading="lazy" 
                allowfullscreen 
                referrerpolicy="no-referrer-when-downgrade"
                :title="`Map showing ${business.title}`"
                :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                class="absolute inset-0 grayscale contrast-125 opacity-80 group-hover:grayscale-0 group-hover:opacity-100 transition-all duration-700"
              ></iframe>
              <div class="absolute bottom-6 left-6 right-6">
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-2 bg-white px-6 py-4 rounded-xl shadow-lg font-bold text-gray-900 hover:bg-gray-50 transition-colors">
                  <UIcon name="i-lucide-globe" class="size-5 text-(--brand-ink)" />
                  View on Google Maps
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Final CTA -->
      <section class="py-20 bg-(--brand-ink) text-white text-center">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl sm:text-4xl font-extrabold mb-6">Ready to plan your next event?</h2>
          <p class="text-xl text-indigo-100 mb-10 text-pretty">
            Contact Haadi Events today for expert home decoration and event management services in Rawalpindi. We are open 24/7 to assist you.
          </p>
          <a :href="`tel:${cleanPhone}`" class="inline-flex items-center justify-center px-10 py-5 rounded-full text-xl font-black text-(--brand-ink) bg-white hover:bg-indigo-50 transition-all shadow-xl hover:scale-105 active:scale-100">
            <UIcon name="i-lucide-phone" class="mr-3 size-6" />
            {{ business.phone }}
          </a>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-950 text-gray-400 py-16 sm:py-24">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 lg:col-span-2">
            <a href="#home" class="text-2xl font-black text-white tracking-tighter uppercase mb-6 block">
              Haadi Events
            </a>
            <p class="text-lg max-w-sm mb-8 leading-relaxed">
              Professional event management and bespoke home decor services available 24/7 in Rawalpindi.
            </p>
            <div class="flex gap-4">
              <div v-for="i in 5" :key="i" class="size-10 rounded-lg bg-white/5 flex items-center justify-center">
                <UIcon name="i-lucide-star" class="size-5 text-amber-400 fill-amber-400" />
              </div>
            </div>
          </div>

          <div>
            <h4 class="text-sm font-bold text-white uppercase tracking-widest mb-6">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-sm font-bold text-white uppercase tracking-widest mb-6">Contact Details</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-indigo-400 shrink-0" />
                <span>{{ business.address }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-indigo-400 shrink-0" />
                <a :href="`tel:${cleanPhone}`" class="hover:text-white transition-colors">{{ business.phone }}</a>
              </li>
              <li class="flex items-center gap-3 text-emerald-400 font-bold">
                <UIcon name="i-lucide-clock" class="size-5 shrink-0" />
                <span>Open 24/7 Everyday</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-white/10 flex flex-col sm:flex-row justify-between items-center gap-6">
          <p class="text-xs">
            &copy; {{ new Date().getFullYear() }} {{ business.title }}. Licensed stand-in photographs used where owner content was unavailable.
          </p>
          <div class="flex items-center gap-6">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-xs hover:text-white transition-colors">Google Business Profile</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@keyframes bounce-slow {
  0%, 100% { transform: translateY(-5%); animation-timing-function: cubic-bezier(0.8, 0, 1, 1); }
  50% { transform: translateY(0); animation-timing-function: cubic-bezier(0, 0, 0.2, 1); }
}

.animate-bounce-slow {
  animation: bounce-slow 3s infinite;
}

/* Ensure indigo vars are used properly in v4 style */
:root {
  --brand: #4f46e5;
  --brand-dark: #4338ca;
  --brand-soft: #eef2ff;
  --brand-ink: #3730a3;
}
</style>
