<script setup lang="ts">
/**
 * Business: Habib plumbing and electric
 * Category: Electrician
 * Location: Gulistan-e-Johar, Karachi
 */

definePageMeta({
  colorMode: 'light',
})

const business = {
  title: "Habib plumbing and electric",
  category: "Electrician",
  categories: ["Electrician"],
  phone: "+92 329 2572383",
  address: "e jauhar, Block 3 Gulshan, Karachi, 75290, Pakistan",
  complete_address: {
    borough: "Block 3 Gulshan",
    street: "e jauhar",
    city: "Karachi",
    postal_code: "75290",
    state: "",
    country: "PK"
  },
  latitude: 24.9269036,
  longitude: 67.1345872,
  review_count: 153,
  review_rating: 4.9,
  reviews_per_rating: {
    "1": 3,
    "2": 0,
    "3": 1,
    "4": 2,
    "5": 147
  },
  open_hours: {
    "Friday": ["Open 24 hours"],
    "Monday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["Open 24 hours"],
    "Thursday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"]
  },
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfXQudBkZc9cprI0hlq8ltNdBlpNuGlw31RvrkolQBMyPTWhL2PlSkyfhrwmD2xzoEzHKjJC_Vo_gN6mQ2XI3yfUcsK116ntw_zP8cDd45NWFm7mIKMSSPFtHily0nFNP8lCHTNgrOhcMJT=w1200-k-no",
  images: [
    { title: "Inside", image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9Tm7vNz0DM9iWZ_6D-3zH05BUdWjeO66eU23kgdjx_Q4ISBk_MSixQ6A7BUVW5POyHJVGpedbwb9rzQTD6IQE9UhzCFtF8-WAGWimh2eMhKB0i521z5BZT0pgfdAWchPhNvXOfqPu-SFXw5=w1200-k-no" },
    { title: "Owner", image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9R0VOMIVkjXztN86Ni7nC1gxV8NNoT_t6WeuFJtQ62bK3rKcgfg-G18nMx2O-KcHyLFetH3XUzipN9znI6QswWPDFiEugGYTsXf9uCvHq1e8V2_Hs8E41TGo_cPWNTBf_CfxQBcBr2xzwo=w1200-k-no" },
    { title: "Latest", image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9Q1MFD31ARZ_a_RrHBgYFAcu8ttNjGVIylUeTUkUtq1sP_gcBicxd5D2b-BwymP1AMKnlmunv0MQ7fJmU7PWU25iEw8euZwb_NXo_xK2Oz3_CiWWcB3BHLGxZa59e50BRdJ4YIh1HVXpxl9=w1200-k-no" }
  ],
  user_reviews: [
    {
      Name: "muneeb hussain",
      Rating: 5,
      Description: "Brilliant work done! I moved into this vicinity and randomly searched for a plumber and electrician. Habib came up on Google and it was the right decision to call him for all the work needed in the house. Kudos! Highly recommended!",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUVIrTdvaatXTIRjfjWX5VA5YSgq1MSTXzkTiGHrGAfRFXnDF4NUQ=s120-c-rp-mo-br100",
      published_at: "2026-10-09T12:43:48.72079Z"
    },
    {
      Name: "ABDULLAH",
      Rating: 5,
      Description: "He did my shower fitting, changed the commode pump, replaced the fan, and handled everything at a very economical rate. Highly recommended. He takes responsibility, gets the job done properly, and is a very nice person to work with. Do reach out to him if you need reliable service.",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjW-a7G54zZrWdSBZCF5wQQc54ERPGzJbq24wxNkRCMnkG1L1nVQ=s120-c-rp-mo-ba12-br100",
      published_at: "2026-04-30T08:59:44.060911Z"
    },
    {
      Name: "Abdul Samad",
      Rating: 5,
      Description: "I recently had Habib install the electrical wiring for my AC, and I couldn’t be happier with the experience.\n\nFrom start to finish, he was professional, punctual, and took great pride in his work. It’s not often you come across someone who is not only highly skilled but also genuinely honest and trustworthy. He explained everything clearly, completed the job to a very high standard, and made sure everything was safe and tidy before leaving.",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXbeDxVRTcP2hDooRfSL90PXeO0_IysoQIEht3gm3k6f7Uaq4Ho=s120-c-rp-mo-ba12-br100",
      published_at: "2026-06-20T16:50:04.528381Z"
    },
    {
      Name: "Izmeer Ahmed",
      Rating: 5,
      Description: "top notch guy. i had a power outlet issue and Habib did a commendable job. i would recommend him without having any second thoughts",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjW7SgPoHzV7HHb9aw5zUx2_E0Zc9Tq0FzPryj83uOtSqY4AuJVt=s120-c-rp-mo-br100",
      published_at: "2026-05-06T02:06:58.78645Z"
    },
    {
      Name: "bilal zaidi",
      Rating: 5,
      Description: "Habib is a great guy good plumber and electrician. Highly recommended!",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocI9ymxt_irYzxyIa7aP0WCY2LnSIiQv_urSgE69XeFgKnthnA=s120-c-rp-mo-br100",
      published_at: "2026-08-31T16:25:12.314174Z"
    },
    {
      Name: "Faakhir Raza",
      Rating: 5,
      Description: "Great and Quick service with reasonable price. Highly recommended. Good job Habib bhai❤️",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIlm_S4BdemfHS9wfsrAvQHfTmeYScobJyQGR5dNkopZvgjUg=s120-c-rp-mo-br100",
      published_at: "2026-04-24T13:59:08.881095Z"
    }
  ],
  place_id: "ChIJ01vO5mA5sz4RECUO99atdQg",
  link: "https://www.google.com/maps/place/Habib+plumbing+and+electric/data=!4m7!3m6!1s0x3eb33960e6ce5bd3:0x875add6f70e2510!8m2!3d24.9269036!4d67.1345872!16s%2Fg%2F11yj838p_n!19sChIJ01vO5mA5sz4RECUO99atdQg"
}

// Brand Styles
const brandColor = {
  '--brand': '#2563eb', // Blue 600
  '--brand-dark': '#1d4ed8', // Blue 700
  '--brand-soft': '#eff6ff', // Blue 50
  '--brand-ink': '#1e40af', // Blue 800
}

// State
const mobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  try {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  } catch (e) {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

// Helpers
const telLink = computed(() => `tel:${business.phone.replace(/[^0-9+]/g, '')}`)
const mapsDirLink = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`)
const formattedAddress = computed(() => {
  const parts = [business.complete_address.street, business.complete_address.borough, business.complete_address.city, business.complete_address.postal_code, business.complete_address.country].filter(Boolean)
  return parts.join(', ').replace(/\s*\|\s*/g, ' ')
})

const formatDate = (iso: string) => {
  const date = new Date(iso)
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(date)
}

const getInitials = (name: string) => name.split(' ').map(n => n[0]).join('').toUpperCase().slice(0, 2)

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: `${business.complete_address.street} ${business.complete_address.borough}`,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    telephone: business.phone,
    openingHoursSpecification: Object.entries(business.open_hours).map(([day, ranges]) => ({
      dayOfWeek: day,
      opens: ranges[0] === 'Open 24 hours' ? '00:00' : '08:00',
      closes: ranges[0] === 'Open 24 hours' ? '23:59' : '20:00',
    })),
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    }
  })
])

// SEO
useSeoMeta({
  title: `${business.title} | ${business.category} in Karachi`,
  description: `Reliable ${business.category} and plumbing services in ${business.complete_address.borough}, Karachi. Professional electrical wiring, AC installation, and maintenance available 24/7.`,
  ogTitle: `${business.title} | ${business.category} in Karachi`,
  ogDescription: `Reliable ${business.category} and plumbing services in Karachi. 24/7 electrical wiring, repairs, and plumbing.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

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

const navLinks = [
  { label: 'Home', to: '#hero' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Contact', to: '#contact' }
]

const services = [
  { title: 'Electrical Wiring', description: 'Complete house wiring and AC electrical installations.', icon: 'i-lucide-zap' },
  { title: 'Plumbing Repairs', description: 'Shower fitting, pump replacements, and general plumbing.', icon: 'i-lucide-droplets' },
  { title: 'Appliance Setup', description: 'Electric geyser and fan installations with expert precision.', icon: 'i-lucide-settings' },
  { title: 'Power Solutions', description: 'Power outlet fixes and electrical fault troubleshooting.', icon: 'i-lucide-plug' }
]
</script>

<template>
  <div :style="brandColor" class="min-h-screen bg-white font-sans text-gray-900">
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-sm focus:bg-white focus:px-4 focus:py-2 focus:ring-2 focus:ring-offset-2 focus:ring-(--brand)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-gray-100 bg-white/95 backdrop-blur-xs">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-gray-900">{{ business.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:items-center md:gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-gray-600 transition-colors hover:text-(--brand)">
            {{ link.label }}
          </a>
          <a :href="telLink" class="inline-flex items-center justify-center rounded-sm bg-(--brand) px-4 py-2 text-sm font-semibold text-white shadow-xs transition-colors hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2">
            Call {{ business.phone }}
          </a>
        </nav>

        <!-- Mobile Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="flex size-10 items-center justify-center rounded-sm text-gray-600 md:hidden"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="absolute inset-x-0 top-16 z-50 border-b border-gray-100 bg-white px-4 py-6 md:hidden"
      >
        <nav class="flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="mobileMenuOpen = false" class="text-lg font-medium text-gray-900">
            {{ link.label }}
          </a>
          <a :href="telLink" class="mt-4 inline-flex h-12 items-center justify-center rounded-sm bg-(--brand) text-base font-semibold text-white shadow-xs">
            Call {{ business.phone }}
          </a>
        </nav>
      </div>
    </header>

    <main id="main">
      <!-- Hero -->
      <section id="hero" class="relative overflow-hidden pt-16 pb-24 md:pt-24 md:pb-32 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
            <div class="max-w-2xl">
              <div class="mb-4 inline-flex items-center gap-2 rounded-full bg-(--brand-soft) px-3 py-1 text-sm font-medium text-(--brand-ink)">
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <span>{{ business.review_rating }} Rating · {{ business.review_count }} Reviews</span>
              </div>
              <h1 class="text-4xl font-extrabold tracking-tight text-gray-900 sm:text-5xl lg:text-6xl">
                Expert Electrical & Plumbing Services in Karachi
              </h1>
              <p class="mt-6 text-lg leading-8 text-gray-600 text-pretty">
                Reliable maintenance and installation for your home in Gulistan-e-Johar. Professional 24/7 support for electrical wiring, AC setup, and geyser installation at economical rates.
              </p>
              <div class="mt-10 flex flex-col gap-4 sm:flex-row sm:items-center">
                <a :href="telLink" class="inline-flex h-12 items-center justify-center rounded-sm bg-(--brand) px-8 text-base font-semibold text-white shadow-xs transition-colors hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2">
                  Call for Emergency Service
                </a>
                <a :href="mapsDirLink" target="_blank" rel="noopener noreferrer" class="inline-flex h-12 items-center justify-center rounded-sm border border-gray-200 bg-white px-8 text-base font-semibold text-gray-900 shadow-xs transition-colors hover:bg-gray-50">
                  Get Directions
                </a>
              </div>
              <div v-if="todayDay" class="mt-6 flex items-center gap-2 text-sm font-medium text-emerald-600">
                <span class="relative flex size-2">
                  <span class="absolute inline-flex h-full w-full animate-ping rounded-full bg-emerald-400 opacity-75"></span>
                  <span class="relative inline-flex size-2 rounded-full bg-emerald-500"></span>
                </span>
                Open 24 Hours Today
              </div>
            </div>
            <div class="relative">
              <div class="aspect-4/3 overflow-hidden rounded-sm bg-gray-100 shadow-xl lg:aspect-square">
                <img 
                  :src="business.thumbnail" 
                  :alt="`${business.title} – Professional Services`"
                  class="h-full w-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLElement).parentElement?.classList.add('hidden')"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="bg-gray-50 py-24 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="text-center">
            <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Our Services</h2>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-gray-600">
              Skilled workmanship for all your household needs, from wiring to plumbing.
            </p>
          </div>
          <div class="mt-16 grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <div v-for="service in services" :key="service.title" class="flex flex-col rounded-sm bg-white p-8 shadow-xs ring-1 ring-gray-200 transition-transform hover:-translate-y-1 motion-reduce:hover:transform-none">
              <div class="flex size-12 items-center justify-center rounded-sm bg-(--brand-soft) text-(--brand-ink)">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="mt-6 text-lg font-bold text-gray-900">{{ service.title }}</h3>
              <p class="mt-2 text-gray-600 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Us (Tier 2 Proof) -->
      <section class="py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="grid gap-16 lg:grid-cols-2 lg:items-center">
            <div class="order-2 lg:order-1">
              <div class="grid grid-cols-2 gap-4">
                <div v-for="(img, idx) in business.images.slice(0, 4)" :key="idx" class="aspect-square overflow-hidden rounded-sm bg-gray-100">
                  <img 
                    :src="img.image" 
                    :alt="`Work sample: ${img.title}`"
                    class="h-full w-full object-cover transition-transform duration-500 hover:scale-110"
                    loading="lazy"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    @error="(e) => (e.target as HTMLElement).parentElement?.classList.add('hidden')"
                  />
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Trusted Local Professional</h2>
              <ul class="mt-8 space-y-6">
                <li class="flex gap-4">
                  <div class="flex size-6 shrink-0 items-center justify-center rounded-full bg-emerald-100 text-emerald-600">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <strong class="text-gray-900">Highly Recommended</strong>
                    <p class="mt-1 text-gray-600">"It was the right decision to call him for all the work needed in the house." — Muneeb H.</p>
                  </div>
                </li>
                <li class="flex gap-4">
                  <div class="flex size-6 shrink-0 items-center justify-center rounded-full bg-emerald-100 text-emerald-600">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <strong class="text-gray-900">Economical Rates</strong>
                    <p class="mt-1 text-gray-600">Customers frequently highlight the fair pricing and value for professional repairs.</p>
                  </div>
                </li>
                <li class="flex gap-4">
                  <div class="flex size-6 shrink-0 items-center justify-center rounded-full bg-emerald-100 text-emerald-600">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <strong class="text-gray-900">Skilled & Tidy</strong>
                    <p class="mt-1 text-gray-600">Reviewers note that Habib "made sure everything was safe and tidy before leaving."</p>
                  </div>
                </li>
              </ul>
              <div class="mt-10">
                <a :href="telLink" class="inline-flex items-center gap-2 font-bold text-(--brand-ink) hover:underline">
                  Available for immediate call-out
                  <UIcon name="i-lucide-arrow-right" class="size-5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="bg-gray-50 py-24 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="mb-16 flex flex-col items-start justify-between gap-8 md:flex-row md:items-end">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Customer Experiences</h2>
              <div class="mt-4 flex items-center gap-4">
                <div class="text-5xl font-bold text-gray-900">{{ business.review_rating }}</div>
                <div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                  </div>
                  <p class="text-sm text-gray-600">Average of {{ business.review_count }} reviews</p>
                </div>
              </div>
            </div>
            <!-- Rating Bars -->
            <div class="w-full max-w-xs space-y-2">
              <div v-for="star in ['5', '4', '3', '2', '1']" :key="star" class="flex items-center gap-4">
                <span class="text-xs font-medium text-gray-600 w-3">{{ star }}</span>
                <div class="h-2 flex-1 overflow-hidden rounded-full bg-gray-200">
                  <div 
                    class="h-full bg-amber-400" 
                    :style="{ width: `${(Number(business.reviews_per_rating[star as keyof typeof business.reviews_per_rating]) / business.review_count) * 100}%` }"
                  ></div>
                </div>
              </div>
            </div>
          </div>

          <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in business.user_reviews" :key="review.published_at" class="flex flex-col rounded-sm bg-white p-8 shadow-xs ring-1 ring-gray-100">
              <div class="mb-6 flex items-center gap-4">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="md"
                  :text="getInitials(review.Name)"
                  class="ring-1 ring-gray-100"
                />
                <div>
                  <div class="font-bold text-gray-900">{{ review.Name }}</div>
                  <div class="text-xs text-gray-500">{{ formatDate(review.published_at) }}</div>
                </div>
              </div>
              <div class="mb-4 flex text-amber-400">
                <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="flex-1 text-sm leading-relaxed text-gray-600 whitespace-pre-line">
                "{{ review.Description }}"
              </p>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-sm font-semibold text-gray-900 hover:text-(--brand)">
              Read all reviews on Google
              <UIcon name="i-lucide-globe" class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6">
          <div class="grid gap-12 lg:grid-cols-2">
            <div class="rounded-sm bg-white p-8 shadow-xs ring-1 ring-gray-100">
              <h2 class="mb-8 text-2xl font-bold text-gray-900">Service Hours</h2>
              <div class="space-y-4">
                <div 
                  v-for="(hours, day) in business.open_hours" 
                  :key="day"
                  class="flex justify-between border-b border-gray-50 pb-4 last:border-0"
                  :class="{ 'font-bold text-(--brand-ink)': todayDay === day }"
                >
                  <span class="text-gray-600" :class="{ 'text-(--brand-ink)': todayDay === day }">{{ day }}</span>
                  <span class="text-gray-900">{{ hours[0] }}</span>
                </div>
              </div>
              <p class="mt-8 text-sm text-gray-500">
                Available for emergency call-outs across Gulistan-e-Johar and surrounding areas 24 hours a day, 7 days a week.
              </p>
            </div>
            
            <div class="flex flex-col overflow-hidden rounded-sm ring-1 ring-gray-100 shadow-xs">
              <div class="h-full min-h-[400px] w-full bg-gray-100">
                <iframe
                  :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                  class="h-full w-full border-0 grayscale hover:grayscale-0 transition-all duration-700"
                  loading="lazy"
                  title="Location map for Habib plumbing and electric"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
              <div class="bg-white p-6">
                <h3 class="font-bold text-gray-900">Find Us</h3>
                <p class="mt-1 text-sm text-gray-600">{{ formattedAddress }}</p>
                <div class="mt-4 flex gap-4">
                  <a :href="mapsDirLink" target="_blank" rel="noopener noreferrer" class="text-sm font-bold text-(--brand-ink) hover:underline">
                    Get Directions
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact CTA -->
      <section id="contact" class="bg-(--brand) py-20 text-white scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 text-center sm:px-6">
          <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">Ready to fix your home's issues?</h2>
          <p class="mt-6 text-lg text-blue-100">
            Professional electrician and plumber available 24/7. Call now for a quick quote and reliable service.
          </p>
          <div class="mt-10 flex flex-col justify-center gap-4 sm:flex-row">
            <a :href="telLink" class="inline-flex h-14 items-center justify-center rounded-sm bg-white px-10 text-lg font-bold text-(--brand-ink) shadow-lg transition-transform hover:-translate-y-1 active:translate-y-0">
              Call {{ business.phone }}
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-gray-100 bg-white py-12">
      <div class="mx-auto max-w-7xl px-4 sm:px-6">
        <div class="grid gap-12 sm:grid-cols-2 lg:grid-cols-4">
          <div class="col-span-1 lg:col-span-1">
            <span class="text-xl font-bold tracking-tight text-gray-900">{{ business.title }}</span>
            <p class="mt-4 text-sm text-gray-500 text-pretty">
              Karachi's trusted choice for professional plumbing and electrical maintenance since 2026.
            </p>
          </div>
          <div>
            <h4 class="text-xs font-bold uppercase tracking-widest text-gray-400">Navigation</h4>
            <ul class="mt-6 space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-sm text-gray-600 hover:text-(--brand)">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-xs font-bold uppercase tracking-widest text-gray-400">Contact</h4>
            <ul class="mt-6 space-y-4">
              <li class="flex gap-3 text-sm text-gray-600">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-gray-400" />
                <a :href="telLink" class="hover:text-(--brand)">{{ business.phone }}</a>
              </li>
              <li class="flex gap-3 text-sm text-gray-600">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-gray-400" />
                <span>{{ formattedAddress }}</span>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-xs font-bold uppercase tracking-widest text-gray-400">Service Area</h4>
            <p class="mt-6 text-sm text-gray-600">
              Proudly serving Gulistan-e-Johar, Gulshan-e-Iqbal, and all of Karachi.
            </p>
          </div>
        </div>
        <div class="mt-12 border-t border-gray-100 pt-8 text-center text-sm text-gray-500">
          &copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
/* Custom Heading Font */
@font-face {
  font-family: 'BrandHeader';
  font-display: swap;
  src: local('Inter Bold'), local('Helvetica Neue'), sans-serif;
  font-weight: 700;
}

h1, h2, h3 {
  font-family: 'BrandHeader', sans-serif;
}

/* Reduced Motion */
@media (prefers-reduced-motion: reduce) {
  .animate-ping {
    animation: none;
  }
}
</style>
