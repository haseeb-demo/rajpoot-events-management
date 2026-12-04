<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const business = {
  title: "Rajpoot Events Management",
  category: "Event planner",
  categories: ["Event planner"],
  address: "house no, Rajpoot Events Management, 1145 Street 44, Bahria Town Phase III Phase 3 Bahria Town, Islamabad, 46000, Pakistan",
  complete_address: {
    borough: "Bahria Town Phase III Phase 3 Bahria Town",
    street: "house no, 1145 Street 44",
    city: "Islamabad",
    postal_code: "46000",
    state: "",
    country: "PK"
  },
  phone: "+92 342 5048504",
  review_count: 43,
  review_rating: 4.9,
  reviews_per_rating: { "1": 1, "2": 0, "3": 0, "4": 0, "5": 42 },
  latitude: 33.5476473,
  longitude: 73.1158166,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcJC-AaFvRSO9UguNb4-PENzaSW84V8yR5NMxTwrg2WsNOm44ST6hXff75-lpjul9cEMDHxrD_EYn6zcnIdEqHkXb-GXOJQgvThDEfu3HkOC3qCBDxA3dNTDF8SYxnT90Fn7FEp=w408-h444-k-no",
  link: "https://www.google.com/maps/place/Rajpoot+Events+Management/data=!4m7!3m6!1s0x38dfed03034643c9:0x33e6103291a97cd!8m2!3d33.5476473!4d73.1158166!16s%2Fg%2F11lnww8mhm!19sChIJyUNGAwPt3zgRzZcaKQNhPgM?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  user_reviews: [
    {
      Name: "meerab iftikhar",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjV4mJnztgLD2i69W-T52DB8AGYKmKTzz1fF8OUPXY7n8KIm47Y=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "got my event decor done by them, everything turned out so well!!! highly recommended !!!",
      When: "2 weeks ago",
      published_at: "2026-11-19T15:21:40.287689Z"
    },
    {
      Name: "Mehwish Hayat",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJCclyW4eHdAlyQEeIdNPhgcvVnvnCIzG8Cr9KDPkwTm1WiKw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I just want to say a big thank you….\n\nThe decoration at the venue was beautiful, and everything looked perfect. Thank you to the team who worked hard to set it all up.\n\nAlso, a huge thank you to those who managed the food and other arrangements. The food was delicious, and everything was well organized.\n\nI really appreciate all the hard work and effort. It meant a lot to me and made the day even more memorable.\n\nThank you once again from the bottom of my heart!",
      When: "a year ago",
      published_at: "2025-07-10T09:01:04.06308Z"
    },
    {
      Name: "zainab sethi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJOu27eJBqZ7qjUlsef2jTUB1ykDfhbivQbtLYEb9R73STn0A=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had the pleasure of working with Rajpoot Events Management for my recent event, and I cannot speak highly enough about the experience. From the initial consultation to the day of the event, was incredibly professional, detail-oriented, and attentive to every request.\n\nThey took the time to understand my vision and executed it flawlessly, ensuring every aspect was perfect. Thankyou so much.\n\nHighly Recommended.",
      When: "2 years ago",
      published_at: "2024-09-19T19:23:22.402329Z"
    },
    {
      Name: "Hina Urooj",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKU_IJ6pDDWTL_DhWMc0J33tNfH9GF_OWQJUvX3fxlgeZBrTg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Wonderful experience with Rajpoot event, they have organized my sister's wedding. Quality work done within budget, complete package from catering, decor, food, photo/videography everything was perfect. One window dealing makes it easy , just show them a place and your dreamy celebration would be ready without any extra bhag daur ! Highly recommend",
      When: "a year ago",
      published_at: "2025-02-12T14:08:44.085593Z"
    },
    {
      Name: "Mehak Arooj",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKt5aSm9PVaCyYTDhdp8FShLwgLX4zRWjA2k7g_OCbr-cRLIg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Rajpoot Events helped me with a Bridal shower setup and it turned out absolutely amazing, exactly what we wanted!\nOn top of that, the setup was ready on time plus they were sooper professional to work with.\nDefinitely recommended!",
      When: "a year ago",
      published_at: "2025-02-12T14:33:35.882192Z"
    }
  ]
}

useSeoMeta({
  title: "Rajpoot Events Management | Event planner in Islamabad",
  description: "Professional event planning and decor services in Bahria Town, Islamabad. Rated 4.9 on Google based on 43 reviews for weddings, bridal showers, and complete event management.",
  ogTitle: "Rajpoot Events Management | Event planner in Islamabad",
  ogDescription: "Professional event planning and decor services in Bahria Town, Islamabad. Rated 4.9 on Google based on 43 reviews for weddings, bridal showers, and complete event management.",
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: "Rajpoot Events Management | Event planner in Islamabad",
  twitterDescription: "Professional event planning and decor services in Bahria Town, Islamabad. Rated 4.9 on Google based on 43 reviews for weddings, bridal showers, and complete event management."
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: "1145 Street 44, Bahria Town Phase III",
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: "PK"
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    },
    url: "https://www.google.com/maps/place/Rajpoot+Events+Management/data=!4m7!3m6!1s0x38dfed03034643c9:0x33e6103291a97cd!8m2!3d33.5476473!4d73.1158166"
  })
])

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

const brandStyles = {
  '--brand': '#b45309',
  '--brand-dark': '#92400e',
  '--brand-soft': '#fef3c7',
  '--brand-ink': '#78350f'
}

const mobileMenuOpen = ref(false)
const imageFailed = ref(false)

const telLink = computed(() => {
  const digits = business.phone.replace(/[^\d+]/g, '')
  return `tel:${digits}`
})

const directionsLink = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
})

const formattedAddress = computed(() => {
  return "1145 Street 44, Bahria Town Phase III, Islamabad"
})

const starRatings = computed(() => {
  const total = business.review_count
  const dist = business.reviews_per_rating
  return [5, 4, 3, 2, 1].map(stars => {
    const count = dist[String(stars)] || 0
    const pct = total > 0 ? (count / total) * 100 : 0
    return { stars, count, pct }
  })
})

const servicesList = [
  {
    title: "Event Decor & Styling",
    description: "Customized event decor and thematic setups tailored to your vision, as highlighted by clients for weddings and special occasions."
  },
  {
    title: "Catering & Food Arrangements",
    description: "Well-organized food management and delicious catering services ensuring your guests enjoy a memorable dining experience."
  },
  {
    title: "Complete Event Management",
    description: "One-window dealing covering everything from initial consultation and venue setup to photography and coordination without extra hassle."
  }
]

const whyChooseUsPoints = [
  {
    title: "Professional & Detail-Oriented",
    text: "Clients consistently note the team's attentiveness from the initial consultation through to the day of the event."
  },
  {
    title: "Quality Work Within Budget",
    text: "Reviewers emphasize complete packages that deliver exceptional quality while respecting budgetary requirements."
  },
  {
    title: "On-Time Setup",
    text: "Punctual execution for weddings, bridal showers, and celebrations so everything is ready flawlessly."
  }
]

const expandedReviews = ref<Record<number, boolean>>({})
const toggleReview = (idx: number) => {
  expandedReviews.value[idx] = !expandedReviews.value[idx]
}

const handleImageError = () => {
  imageFailed.value = true
}

const formatDate = (iso: string) => {
  try {
    const d = new Date(iso)
    return d.toLocaleDateString('en-US', { month: 'long', year: 'numeric' })
  } catch {
    return ''
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-800 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="brandStyles">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand)">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-xl sm:text-2xl font-semibold tracking-tight text-stone-900">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a :href="telLink" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-(--brand) text-white font-medium text-sm shadow-xs hover:bg-(--brand-dark) transition-colors motion-reduce:transition-none">
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>Call Now</span>
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle mobile menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-stone-700 font-medium">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-stone-700 font-medium">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-stone-700 font-medium">Reviews</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-stone-700 font-medium">Contact</a>
        <div class="pt-2">
          <a :href="telLink" class="flex items-center justify-center gap-2 w-full py-3 rounded-lg bg-(--brand) text-white font-medium text-sm">
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>Call Now</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative pt-16 pb-20 md:pt-24 md:pb-32 overflow-hidden border-b border-stone-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
                <span>{{ business.review_rating }} Rating · {{ business.review_count }} Google Reviews</span>
              </div>

              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance">
                {{ business.title }}
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 max-w-2xl text-pretty">
                Professional event planning, elegant decor, complete catering, and seamless celebration management in Bahria Town, Islamabad.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a :href="telLink" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg bg-(--brand) text-white font-medium shadow-xs hover:bg-(--brand-dark) transition-colors motion-reduce:transition-none">
                  <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  <span>Call +92 342 5048504</span>
                </a>
                <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg border border-stone-300 bg-white text-stone-700 font-medium hover:bg-stone-50 transition-colors motion-reduce:transition-none">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-stone-500" />
                  <span>Get Directions</span>
                </a>
              </div>

              <div class="flex items-center gap-6 pt-4 text-xs text-stone-500">
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-(--brand)" />
                  <span>Bahria Town Phase III, Islamabad</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-check-circle" class="w-4 h-4 text-(--brand)" />
                  <span>Verified Google Business</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl border border-stone-200 bg-stone-100 aspect-4/3 sm:aspect-square">
                <img 
                  v-if="!imageFailed" 
                  :src="business.thumbnail" 
                  :alt="`${business.title} – ${business.category}`"
                  width="408"
                  height="444"
                  decoding="async"
                  fetchpriority="high"
                  @error="handleImageError"
                  class="w-full h-full object-cover"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-stone-400 bg-stone-50">
                  <UIcon name="i-lucide-calendar" class="w-16 h-16 mb-2 text-stone-300" />
                  <span class="text-sm font-medium">Rajpoot Events Management</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-stone-50 border-b border-stone-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="space-y-1">
              <p class="text-xs font-semibold uppercase tracking-wider text-stone-500">Google Rating</p>
              <div class="flex items-center justify-center md:justify-start gap-1.5 text-stone-900 font-serif font-bold text-xl">
                <span>{{ business.review_rating }} / 5.0</span>
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400 text-amber-400" />
              </div>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-semibold uppercase tracking-wider text-stone-500">Total Reviews</p>
              <p class="text-stone-900 font-serif font-bold text-xl">{{ business.review_count }} Verified Reviews</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-semibold uppercase tracking-wider text-stone-500">Primary Service</p>
              <p class="text-stone-900 font-serif font-bold text-xl">Event Planning & Decor</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-semibold uppercase tracking-wider text-stone-500">Location</p>
              <p class="text-stone-900 font-serif font-bold text-xl">Islamabad, Pakistan</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 md:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Crafting Memorable Celebrations in Islamabad
            </h2>
            <p class="text-lg text-stone-600 leading-relaxed">
              Rajpoot Events Management provides comprehensive event planning services, specializing in stunning venue decorations, meticulous arrangement of food and catering, and professional coordination. Clients appreciate our one-window dealing that eliminates extra stress and brings dreamy celebrations to life on time and within budget.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div v-for="(point, idx) in whyChooseUsPoints" :key="idx" class="p-8 rounded-2xl bg-stone-50 border border-stone-200/80 space-y-3">
              <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-serif font-bold">
                0{{ idx + 1 }}
              </div>
              <h3 class="font-serif text-xl font-semibold text-stone-900">{{ point.title }}</h3>
              <p class="text-stone-600 text-sm leading-relaxed">{{ point.text }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 md:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mb-16 space-y-3">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Our Offerings</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Complete Event Solutions
            </h2>
            <p class="text-stone-600">
              From intimate bridal showers to grand wedding celebrations, we manage every detail.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div v-for="(service, idx) in servicesList" :key="idx" class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-stone-100 flex items-center justify-center text-stone-800">
                <UIcon :name="idx === 0 ? 'i-lucide-sparkles' : idx === 1 ? 'i-lucide-utensils' : 'i-lucide-calendar-check'" class="w-6 h-6 text-(--brand)" />
              </div>
              <h3 class="font-serif text-xl font-semibold text-stone-900">{{ service.title }}</h3>
              <p class="text-stone-600 text-sm leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 md:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-4">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Testimonials</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Loved by Our Clients
              </h2>
              <p class="text-stone-600">
                Read authentic reviews from guests and hosts who trusted us with their special days.
              </p>

              <div class="pt-4 p-6 rounded-2xl bg-stone-50 border border-stone-200 space-y-4">
                <div class="flex items-center gap-4">
                  <span class="font-serif text-4xl font-bold text-stone-900">{{ business.review_rating }}</span>
                  <div>
                    <div class="flex items-center gap-1">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400 text-amber-400" />
                    </div>
                    <p class="text-xs text-stone-500 mt-1">Based on {{ business.review_count }} Google reviews</p>
                  </div>
                </div>

                <div class="space-y-2 pt-2 border-t border-stone-200">
                  <div v-for="bar in starRatings" :key="bar.stars" class="flex items-center gap-3 text-xs text-stone-600">
                    <span class="w-3 text-right font-medium">{{ bar.stars }}</span>
                    <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-stone-400 text-stone-400" />
                    <div class="flex-1 h-2 rounded-full bg-stone-200 overflow-hidden">
                      <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${bar.pct}%` }"></div>
                    </div>
                    <span class="w-6 text-right text-stone-500">{{ bar.count }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 gap-6">
              <div v-for="(review, idx) in business.user_reviews" :key="idx" class="p-6 rounded-2xl bg-white border border-stone-200 shadow-xs space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                    <div>
                      <h4 class="font-medium text-stone-900 text-sm">{{ review.Name }}</h4>
                      <p class="text-xs text-stone-400">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400 text-amber-400" />
                  </div>
                </div>

                <p class="text-stone-700 text-sm leading-relaxed whitespace-pre-line" :class="{ 'line-clamp-3': !expandedReviews[idx] }">
                  "{{ review.Description }}"
                </p>

                <button 
                  v-if="review.Description && review.Description.length > 180" 
                  @click="toggleReview(idx)" 
                  class="text-xs font-semibold text-(--brand) hover:underline"
                >
                  {{ expandedReviews[idx] ? 'Show less' : 'Read more' }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Contact -->
      <section id="contact" class="py-20 md:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mb-16 space-y-3">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Get in Touch</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Plan Your Celebration With Us
            </h2>
            <p class="text-stone-600">
              Contact us directly to discuss your event decor, catering, and management needs in Islamabad.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-8">
              <div class="p-8 rounded-2xl bg-white border border-stone-200 shadow-xs space-y-6">
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-medium text-stone-900">Phone</h3>
                    <a :href="telLink" class="text-stone-600 hover:text-(--brand) text-sm mt-0.5 block">+92 342 5048504</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-medium text-stone-900">Address</h3>
                    <p class="text-stone-600 text-sm mt-0.5">{{ formattedAddress }}</p>
                  </div>
                </div>

                <div class="pt-4 border-t border-stone-200 flex flex-col gap-3">
                  <a :href="telLink" class="inline-flex items-center justify-center gap-2 w-full py-3 rounded-lg bg-(--brand) text-white font-medium text-sm shadow-xs hover:bg-(--brand-dark) transition-colors motion-reduce:transition-none">
                    <UIcon name="i-lucide-phone" class="w-4 h-4" />
                    <span>Call Now</span>
                  </a>
                  <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 w-full py-3 rounded-lg border border-stone-300 bg-white text-stone-700 font-medium text-sm hover:bg-stone-50 transition-colors motion-reduce:transition-none">
                    <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-stone-500" />
                    <span>Get Directions on Google Maps</span>
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-stone-200 shadow-xs h-[400px] bg-stone-100">
                <iframe 
                  src="https://www.google.com/maps?q=33.5476473,73.1158166&output=embed"
                  loading="lazy"
                  title="Map showing Rajpoot Events Management"
                  referrerpolicy="no-referrer-when-downgrade"
                  class="w-full h-full border-0"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-12 pb-12 border-b border-stone-800">
          <div class="space-y-4">
            <span class="font-serif text-xl font-semibold text-white">{{ business.title }}</span>
            <p class="text-sm text-stone-400 leading-relaxed max-w-sm">
              Professional event planning, elegant decor, catering, and complete celebration management in Bahria Town, Islamabad.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Contact & Location</h4>
            <p class="text-sm text-stone-400">{{ formattedAddress }}</p>
            <p class="text-sm text-stone-400"><a :href="telLink" class="hover:text-white transition-colors">+92 342 5048504</a></p>
            <p class="text-sm pt-2">
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-stone-300 hover:text-white text-xs font-medium">
                <UIcon name="i-lucide-globe" class="w-3.5 h-3.5" />
                <span>View on Google Maps</span>
              </a>
            </p>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Rating: {{ business.review_rating }} / 5.0 ({{ business.review_count }} reviews)</p>
        </div>
      </div>
    </footer>
  </div>
</template>
