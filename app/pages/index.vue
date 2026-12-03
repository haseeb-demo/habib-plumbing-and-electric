<script setup lang="ts">
import { ref } from 'vue'

const business = {
  title: "Habib plumbing and electric",
  category: "Electrician & Plumber",
  address: "e jauhar, Block 3 Gulshan, Karachi, 75290, Pakistan",
  phone: "+92 329 2572383",
  review_count: 153,
  review_rating: 4.9,
  latitude: 24.9269036,
  longitude: 67.1345872,
  map_link: "https://www.google.com/maps/place/Habib+plumbing+and+electric/data=!4m7!3m6!1s0x3eb33960e6ce5bd3:0x875add6f70e2510!8m2!3d24.9269036!4d67.1345872!16s%2Fg%2F11yj838p_n!19sChIJ01vO5mA5sz4RECUO99atdQg",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfXQudBkZc9cprI0hlq8ltNdBlpNuGlw31RvrkolQBMyPTWhL2PlSkyfhrwmD2xzoEzHKjJC_Vo_gN6mQ2XI3yfUcsK116ntw_zP8cDd45NWFm7mIKMSSPFtHily0nFNP8lCHTNgrOhcMJT=w408-h541-k-no",
  open_hours: {
    "Monday": "Open 24 hours",
    "Tuesday": "Open 24 hours",
    "Wednesday": "Open 24 hours",
    "Thursday": "Open 24 hours",
    "Friday": "Open 24 hours",
    "Saturday": "Open 24 hours",
    "Sunday": "Open 24 hours"
  },
  services: [
    {
      title: "Electrical Wiring & Repairs",
      description: "Expert electrical troubleshooting, AC wiring installation, power outlet repairs, and complete residential electrical maintenance.",
      icon: "i-lucide-zap"
    },
    {
      title: "Plumbing & Fixtures",
      description: "Shower fittings, commode pump replacements, geyser installations, pipe leak repairs, and general plumbing services.",
      icon: "i-lucide-droplets"
    },
    {
      title: "Fan & Appliance Installation",
      description: "Professional ceiling fan replacements, water heater and geyser setup, and secure fixture mountings.",
      icon: "i-lucide-wrench"
    },
    {
      title: "24/7 Emergency Support",
      description: "Round-the-clock availability for urgent electrical faults, pipe bursts, and emergency home repairs.",
      icon: "i-lucide-clock"
    }
  ],
  gallery: [
    "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TjbCT_4lhAu51Y_PLt5IjPC_A89OLY-ahRQJ0gBEsSQYFGb03YZ5gxuSEV3xJU7eRroKE7rFbLT5TiFoVsSPl1qQNxxwc5dLcZwMl5_vCRwn6M0jh72Pgt4w-P3coN-bXqDCriqsd6Ke1o=w224-h298-k-no",
    "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9Q1MFD31ARZ_a_RrHBgYFAcu8ttNjGVIylUeTUkUtq1sP_gcBicxd5D2b-BwymP1AMKnlmunv0MQ7fJmU7PWU25iEw8euZwb_NXo_xK2Oz3_CiWWcB3BHLGxZa59e50BRdJ4YIh1HVXpxl9=w224-h497-k-no",
    "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9Tm7vNz0DM9iWZ_6D-3zH05BUdWjeO66eU23kgdjx_Q4ISBk_MSixQ6A7BUVW5POyHJVGpedbwb9rzQTD6IQE9UhzCFtF8-WAGWimh2eMhKB0i521z5BZT0pgfdAWchPhNvXOfqPu-SFXw5=w395-h298-k-no",
    "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9R0VOMIVkjXztN86Ni7nC1gxV8NNoT_t6WeuFJtQ62bK3rKcgfg-G18nMx2O-KcHyLFetH3XUzipN9znI6QswWPDFiEugGYTsXf9uCvHq1e8V2_Hs8E41TGo_cPWNTBf_CfxQBcBr2xzwo=w224-h298-k-no"
  ],
  reviews: [
    {
      Name: "muneeb hussain",
      Rating: 5,
      Description: "Brilliant work done! I moved into this vicinity and randomly searched for a plumber and electrician. Habib came up on Google and it was the right decision to call him for all the work needed in the house. Kudos! Highly recommended!",
      When: "a month ago"
    },
    {
      Name: "ABDULLAH",
      Rating: 5,
      Description: "He did my shower fitting, changed the commode pump, replaced the fan, and handled everything at a very economical rate. Highly recommended. He takes responsibility, gets the job done properly, and is a very nice person to work with.",
      When: "7 months ago"
    },
    {
      Name: "Abdul Samad",
      Rating: 5,
      Description: "I recently had Habib install the electrical wiring for my AC, and I couldn’t be happier with the experience. Professional, punctual, highly skilled, genuinely honest and trustworthy.",
      When: "5 months ago"
    },
    {
      Name: "Izmeer Ahmed",
      Rating: 5,
      Description: "Top notch guy. I had a power outlet issue and Habib did a commendable job. I would recommend him without having any second thoughts.",
      When: "6 months ago"
    }
  ]
}

const mobileMenuOpen = ref(false)

useSeoMeta({
  title: `${business.title} | Expert Electrician & Plumber in Karachi`,
  description: `Top-rated electrician and plumbing services in Gulistan-e-Johar, Karachi. Available 24/7 for home repairs, wiring, fixture installations, and emergency maintenance.`,
  ogTitle: `${business.title}`,
  ogDescription: `Professional plumbing and electrical repair services by Habib in Block 3 Gulshan, Karachi. 4.9 star rating with over 150 verified reviews.`
})

defineOgImage('BusinessInfo.takumi', {}, {
  key: 'og',
  width: 1200,
  height: 630,
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800,
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-amber-500 selection:text-white">
    <!-- Header / Navbar -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center space-x-3">
          <div class="w-10 h-10 rounded-xl bg-amber-500 flex items-center justify-center text-white font-bold shadow-md shadow-amber-500/20">
            <UIcon name="i-lucide-wrench" class="w-5 h-5" />
          </div>
          <div>
            <span class="text-lg font-bold tracking-tight text-gray-900 block leading-tight">Habib Plumbing & Electric</span>
            <span class="text-xs text-amber-600 font-medium">Licensed Expert Services</span>
          </div>
        </div>

        <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-amber-600 transition-colors">About</a>
          <a href="#services" class="hover:text-amber-600 transition-colors">Services</a>
          <a href="#gallery" class="hover:text-amber-600 transition-colors">Work Gallery</a>
          <a href="#reviews" class="hover:text-amber-600 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-amber-600 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-amber-600 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center space-x-4">
          <UButton
            :to="`tel:${business.phone}`"
            icon="i-lucide-phone-call"
            color="amber"
            variant="solid"
            size="md"
            class="rounded-xl shadow-lg shadow-amber-500/10 font-semibold"
          >
            {{ business.phone }}
          </UButton>
        </div>

        <button
          class="md:hidden p-2 rounded-lg text-gray-600 hover:bg-gray-100"
          @click="mobileMenuOpen = !mobileMenuOpen"
          aria-label="Toggle menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a
          href="#about"
          class="block py-2 text-base font-medium text-gray-700 hover:text-amber-600"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-gray-700 hover:text-amber-600"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          href="#gallery"
          class="block py-2 text-base font-medium text-gray-700 hover:text-amber-600"
          @click="mobileMenuOpen = false"
        >
          Work Gallery
        </a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-gray-700 hover:text-amber-600"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-gray-700 hover:text-amber-600"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-gray-700 hover:text-amber-600"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-2">
          <UButton
            :to="`tel:${business.phone}`"
            icon="i-lucide-phone-call"
            color="amber"
            block
            size="lg"
            class="rounded-xl"
          >
            Call Now: {{ business.phone }}
          </UButton>
        </div>
      </div>
    </header>

    <!-- Hero Section -->
    <section class="relative overflow-hidden bg-gradient-to-b from-amber-50/50 via-white to-white py-16 sm:py-24 lg:py-32">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
          <div class="lg:col-span-7 space-y-8 text-center lg:text-left">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-amber-100/80 text-amber-800 text-xs sm:text-sm font-semibold tracking-wide">
              <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-600 fill-amber-500" />
              <span>Rated 4.9/5 from 150+ Google Reviews</span>
            </div>

            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-gray-900 leading-[1.15]">
              Expert Electrician & <span class="text-amber-600">Plumber</span> in Karachi
            </h1>

            <p class="text-lg sm:text-xl text-gray-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
              Professional, punctual, and reliable home repair services in Block 3 Gulshan & Gulistan-e-Johar. From AC wiring and geyser installations to shower fittings and emergency plumbing.
            </p>

            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
              <UButton
                :to="`tel:${business.phone}`"
                icon="i-lucide-phone-call"
                color="amber"
                size="xl"
                class="rounded-2xl px-8 shadow-xl shadow-amber-500/20 font-bold w-full sm:w-auto justify-center"
              >
                Call Habib Now
              </UButton>
              <UButton
                :to="business.map_link"
                target="_blank"
                icon="i-lucide-map-pin"
                color="white"
                variant="solid"
                size="xl"
                class="rounded-2xl px-8 border border-gray-200 text-gray-700 hover:bg-gray-50 font-semibold w-full sm:w-auto justify-center"
              >
                Get Directions
              </UButton>
            </div>

            <div class="pt-6 border-t border-gray-100 grid grid-cols-3 gap-4 max-w-lg mx-auto lg:mx-0">
              <div class="text-center lg:text-left">
                <div class="text-2xl font-bold text-gray-900">24/7</div>
                <div class="text-xs text-gray-500 mt-0.5">Open Daily</div>
              </div>
              <div class="text-center lg:text-left border-x border-gray-200 px-4">
                <div class="text-2xl font-bold text-gray-900">150+</div>
                <div class="text-xs text-gray-500 mt-0.5">Happy Clients</div>
              </div>
              <div class="text-center lg:text-left">
                <div class="text-2xl font-bold text-gray-900">100%</div>
                <div class="text-xs text-gray-500 mt-0.5">Trustworthy</div>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5 relative">
            <div class="relative mx-auto max-w-md lg:max-w-none">
              <div class="absolute -inset-4 bg-gradient-to-tr from-amber-500/20 to-orange-500/10 rounded-3xl blur-2xl -z-10"></div>
              <div class="bg-white p-3 rounded-3xl shadow-2xl shadow-gray-200 border border-gray-100">
                <img
                  :src="business.thumbnail"
                  alt="Habib plumbing and electric workspace"
                  class="rounded-2xl w-full h-[420px] object-cover"
                />
                <div class="absolute bottom-8 left-8 right-8 bg-white/90 backdrop-blur-md p-4 rounded-2xl shadow-lg border border-white/20 flex items-center justify-between">
                  <div class="flex items-center space-x-3">
                    <div class="w-10 h-10 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center font-bold">
                      <UIcon name="i-lucide-check-circle" class="w-6 h-6" />
                    </div>
                    <div>
                      <div class="text-sm font-bold text-gray-900">Verified Professional</div>
                      <div class="text-xs text-gray-500">Gulistan-e-Johar, Karachi</div>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Trust / Highlights Bar -->
    <section class="bg-gray-900 text-white py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 items-center">
          <div class="flex items-center space-x-4">
            <div class="w-12 h-12 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center shrink-0">
              <UIcon name="i-lucide-award" class="w-6 h-6" />
            </div>
            <div>
              <h3 class="font-semibold text-lg">Top Rated Expert</h3>
              <p class="text-sm text-gray-400">4.9 star Google rating</p>
            </div>
          </div>

          <div class="flex items-center space-x-4">
            <div class="w-12 h-12 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center shrink-0">
              <UIcon name="i-lucide-clock" class="w-6 h-6" />
            </div>
            <div>
              <h3 class="font-semibold text-lg">Always Available</h3>
              <p class="text-sm text-gray-400">Open 24 hours every day</p>
            </div>
          </div>

          <div class="flex items-center space-x-4">
            <div class="w-12 h-12 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center shrink-0">
              <UIcon name="i-lucide-shield-check" class="w-6 h-6" />
            </div>
            <div>
              <h3 class="font-semibold text-lg">Reliable & Honest</h3>
              <p class="text-sm text-gray-400">Punctual & transparent rates</p>
            </div>
          </div>

          <div class="flex items-center space-x-4">
            <div class="w-12 h-12 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center shrink-0">
              <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
            </div>
            <div>
              <h3 class="font-semibold text-lg">Local Service</h3>
              <p class="text-sm text-gray-400">Block 3 Gulshan, Karachi</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 sm:py-28 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
          <div class="lg:col-span-6 space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-50 text-amber-700 text-xs font-semibold uppercase tracking-wider">
              About Habib Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
              Your Trusted Local Handyman for Electrical & Plumbing Repairs
            </h2>
            <p class="text-base sm:text-lg text-gray-600 leading-relaxed">
              When you move into a new neighborhood or face unexpected household malfunctions, finding someone trustworthy is crucial. Habib has earned the trust of over 150 homeowners across Gulshan-e-Johar and surrounding areas in Karachi for his honesty, punctuality, and exceptional workmanship.
            </p>
            <p class="text-base text-gray-600 leading-relaxed">
              Whether you need complex AC electrical wiring, emergency shower fittings, commode pump replacements, or ceiling fan setups, Habib handles each job with utmost care, cleanliness, and fair pricing.
            </p>

            <div class="space-y-3 pt-2">
              <div class="flex items-center space-x-3 text-gray-700 font-medium">
                <UIcon name="i-lucide-check-circle-2" class="w-5 h-5 text-amber-600 shrink-0" />
                <span>Expert diagnosis and clean post-job cleanup</span>
              </div>
              <div class="flex items-center space-x-3 text-gray-700 font-medium">
                <UIcon name="i-lucide-check-circle-2" class="w-5 h-5 text-amber-600 shrink-0" />
                <span>Economical rates with zero hidden charges</span>
              </div>
              <div class="flex items-center space-x-3 text-gray-700 font-medium">
                <UIcon name="i-lucide-check-circle-2" class="w-5 h-5 text-amber-600 shrink-0" />
                <span>Prompt response for residential and commercial calls</span>
              </div>
            </div>

            <div class="pt-4">
              <UButton
                :to="`tel:${business.phone}`"
                icon="i-lucide-phone"
                color="amber"
                size="lg"
                class="rounded-xl font-semibold"
              >
                Call Now: {{ business.phone }}
              </UButton>
            </div>
          </div>

          <div class="lg:col-span-6 grid grid-cols-2 gap-4">
            <div class="space-y-4">
              <img
                :src="business.gallery[0]"
                alt="Plumbing work by Habib"
                class="rounded-2xl shadow-md w-full h-64 object-cover hover:scale-[1.02] transition-transform duration-300"
              />
              <img
                :src="business.gallery[2]"
                alt="Electrical installation"
                class="rounded-2xl shadow-md w-full h-48 object-cover hover:scale-[1.02] transition-transform duration-300"
              />
            </div>
            <div class="space-y-4 pt-8">
              <img
                :src="business.gallery[1]"
                alt="Repair services"
                class="rounded-2xl shadow-md w-full h-48 object-cover hover:scale-[1.02] transition-transform duration-300"
              />
              <img
                :src="business.gallery[3]"
                alt="Habib workspace"
                class="rounded-2xl shadow-md w-full h-64 object-cover hover:scale-[1.02] transition-transform duration-300"
              />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Services / Offerings Section -->
    <section id="services" class="py-20 sm:py-28 bg-gray-50 border-y border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-semibold uppercase tracking-wider">
            Professional Expertise
          </div>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
            Our Core Services & Specializations
          </h2>
          <p class="text-lg text-gray-600">
            Comprehensive electrical and plumbing solutions delivered with unmatched craftsmanship and reliability.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          <div
            v-for="(service, index) in business.services"
            :key="index"
            class="bg-white p-8 rounded-3xl shadow-sm hover:shadow-xl transition-all duration-300 border border-gray-100 flex flex-col justify-between group"
          >
            <div class="space-y-4">
              <div class="w-14 h-14 rounded-2xl bg-amber-50 text-amber-600 flex items-center justify-center group-hover:bg-amber-600 group-hover:text-white transition-colors duration-300 shadow-sm">
                <UIcon :name="service.icon" class="w-7 h-7" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">{{ service.title }}</h3>
              <p class="text-gray-600 text-sm leading-relaxed">{{ service.description }}</p>
            </div>
            <div class="pt-6 mt-6 border-t border-gray-50 flex items-center text-amber-600 font-semibold text-sm">
              <span>Available 24/7</span>
              <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-2 group-hover:translate-x-1 transition-transform" />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Work Gallery -->
    <section id="gallery" class="py-20 sm:py-28 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-50 text-amber-700 text-xs font-semibold uppercase tracking-wider">
            Photo Gallery
          </div>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
            Recent Projects & Completed Work
          </h2>
          <p class="text-lg text-gray-600">
            Take a look at actual jobs performed by Habib in residential homes across Karachi.
          </p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <div
            v-for="(img, idx) in business.gallery"
            :key="idx"
            class="group relative overflow-hidden rounded-3xl bg-gray-100 shadow-md aspect-[4/5]"
          >
            <img
              :src="img"
              :alt="`Habib work sample ${idx + 1}`"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-end p-6">
              <span class="text-white text-sm font-medium">Verified Project #{{ idx + 1 }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Why Choose Us -->
    <section class="py-20 sm:py-28 bg-amber-50/40 border-y border-amber-100/50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
          <div class="lg:col-span-5 space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-semibold uppercase tracking-wider">
              Why Choose Habib
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
              Honest Workmanship You Can Rely On
            </h2>
            <p class="text-gray-600 leading-relaxed">
              Home repairs shouldn't be stressful. Customers consistently praise Habib for taking full responsibility, explaining issues clearly, and getting the job done properly the first time.
            </p>
            <div class="pt-2">
              <UButton
                :to="`tel:${business.phone}`"
                icon="i-lucide-phone-call"
                color="amber"
                size="lg"
                class="rounded-xl font-bold"
              >
                Hire Habib Today
              </UButton>
            </div>
          </div>

          <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
            <div class="bg-white p-6 rounded-3xl shadow-sm border border-gray-100 space-y-3">
              <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-check-circle" class="w-6 h-6" />
              </div>
              <h3 class="text-lg font-bold text-gray-950">Punctual & Professional</h3>
              <p class="text-sm text-gray-600">Arrives on time, respects your home, and ensures a tidy workspace before leaving.</p>
            </div>

            <div class="bg-white p-6 rounded-3xl shadow-sm border border-gray-100 space-y-3">
              <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-wallet" class="w-6 h-6" />
              </div>
              <h3 class="text-lg font-bold text-gray-950">Economical Rates</h3>
              <p class="text-sm text-gray-600">Fair pricing for top-tier electrical and plumbing solutions without unexpected costs.</p>
            </div>

            <div class="bg-white p-6 rounded-3xl shadow-sm border border-gray-100 space-y-3">
              <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-shield-alert" class="w-6 h-6" />
              </div>
              <h3 class="text-lg font-bold text-gray-950">Safety Guaranteed</h3>
              <p class="text-sm text-gray-600">Thorough checks on electrical wiring and plumbing lines to keep your family safe.</p>
            </div>

            <div class="bg-white p-6 rounded-3xl shadow-sm border border-gray-100 space-y-3">
              <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-heart-handshake" class="w-6 h-6" />
              </div>
              <h3 class="text-lg font-bold text-gray-950">Trusted by 150+ Clients</h3>
              <p class="text-sm text-gray-600">Consistently earning 5-star reviews across Gulshan and Gulistan-e-Johar.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Customer Reviews / Testimonials -->
    <section id="reviews" class="py-20 sm:py-28 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
          <div class="space-y-4 max-w-2xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-50 text-amber-700 text-xs font-semibold uppercase tracking-wider">
              Customer Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
              What Our Customers Say
            </h2>
            <p class="text-lg text-gray-600">
              Read authentic 5-star reviews from homeowners who hired Habib for plumbing and electrical work.
            </p>
          </div>

          <div class="bg-amber-50 border border-amber-200/60 rounded-3xl p-6 flex items-center space-x-6 shrink-0">
            <div class="text-4xl font-black text-gray-900">{{ business.review_rating }}</div>
            <div class="space-y-1">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
              </div>
              <div class="text-xs text-gray-600 font-medium">Based on {{ business.review_count }} Google Reviews</div>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <div
            v-for="(review, index) in business.reviews"
            :key="index"
            class="bg-gray-50/80 p-8 rounded-3xl border border-gray-100 flex flex-col justify-between space-y-6"
          >
            <div class="space-y-4">
              <div class="flex items-center justify-between">
                <div class="flex text-amber-500">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                </div>
                <span class="text-xs text-gray-500 font-medium">{{ review.When }}</span>
              </div>
              <p class="text-gray-700 leading-relaxed italic">"{{ review.Description }}"</p>
            </div>
            <div class="flex items-center space-x-3 pt-4 border-t border-gray-200/60">
              <div class="w-10 h-10 rounded-full bg-amber-600 text-white font-bold flex items-center justify-center text-sm shadow-sm">
                {{ review.Name.charAt(0).toUpperCase() }}
              </div>
              <div>
                <div class="font-bold text-gray-900 text-sm">{{ review.Name }}</div>
                <div class="text-xs text-gray-500">Verified Google Review</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Opening Hours & Location -->
    <section id="hours" class="py-20 sm:py-28 bg-gray-50 border-t border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
          <!-- Hours -->
          <div class="lg:col-span-6 bg-white p-8 sm:p-10 rounded-3xl shadow-sm border border-gray-100 space-y-6">
            <div class="space-y-2">
              <span class="text-amber-600 text-xs font-semibold uppercase tracking-wider">Availability</span>
              <h3 class="text-2xl font-bold text-gray-900">Opening Hours</h3>
              <p class="text-sm text-gray-500">Available around the clock for regular and emergency appointments.</p>
            </div>

            <div class="space-y-3 pt-2">
              <div
                v-for="(hours, day) in business.open_hours"
                :key="day"
                class="flex items-center justify-between py-3 border-b border-gray-100 text-sm"
              >
                <span class="font-semibold text-gray-800">{{ day }}</span>
                <span class="px-3 py-1 rounded-full bg-emerald-50 text-emerald-700 font-medium text-xs">{{ hours }}</span>
              </div>
            </div>

            <div class="pt-4">
              <UButton
                :to="`tel:${business.phone}`"
                icon="i-lucide-phone-call"
                color="amber"
                block
                size="lg"
                class="rounded-xl font-bold"
              >
                Call Now for Booking
              </UButton>
            </div>
          </div>

          <!-- Location & Contact -->
          <div id="contact" class="lg:col-span-6 bg-white p-8 sm:p-10 rounded-3xl shadow-sm border border-gray-100 space-y-6">
            <div class="space-y-2">
              <span class="text-amber-600 text-xs font-semibold uppercase tracking-wider">Find Us</span>
              <h3 class="text-2xl font-bold text-gray-900">Location & Contact</h3>
              <p class="text-sm text-gray-500">Serving Block 3 Gulshan, Gulistan-e-Johar, and nearby areas in Karachi.</p>
            </div>

            <div class="space-y-4 pt-2">
              <div class="flex items-start space-x-4">
                <div class="w-10 h-10 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                </div>
                <div>
                  <div class="font-semibold text-gray-900">Address</div>
                  <div class="text-sm text-gray-600 mt-0.5">{{ business.address }}</div>
                </div>
              </div>

              <div class="flex items-start space-x-4">
                <div class="w-10 h-10 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-phone" class="w-5 h-5" />
                </div>
                <div>
                  <div class="font-semibold text-gray-900">Phone Number</div>
                  <a :href="`tel:${business.phone}`" class="text-sm text-amber-600 font-semibold hover:underline mt-0.5 block">
                    {{ business.phone }}
                  </a>
                </div>
              </div>

              <div class="flex items-start space-x-4">
                <div class="w-10 h-10 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-navigation" class="w-5 h-5" />
                </div>
                <div>
                  <div class="font-semibold text-gray-900">Directions</div>
                  <a :href="business.map_link" target="_blank" class="text-sm text-amber-600 font-semibold hover:underline mt-0.5 block">
                    Open in Google Maps &rarr;
                  </a>
                </div>
              </div>
            </div>

            <div class="pt-4">
              <UButton
                :to="business.map_link"
                target="_blank"
                icon="i-lucide-external-link"
                color="white"
                variant="solid"
                block
                size="lg"
                class="rounded-xl border border-gray-200 text-gray-700 hover:bg-gray-50 font-semibold"
              >
                View on Google Maps
              </UButton>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-16 border-t border-gray-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-12 pb-12 border-b border-gray-800">
          <div class="space-y-4">
            <div class="flex items-center space-x-3">
              <div class="w-10 h-10 rounded-xl bg-amber-500 flex items-center justify-center text-white font-bold">
                <UIcon name="i-lucide-wrench" class="w-5 h-5" />
              </div>
              <span class="text-lg font-bold tracking-tight">Habib Plumbing & Electric</span>
            </div>
            <p class="text-sm text-gray-400 leading-relaxed max-w-sm">
              Professional electrician and plumbing services in Block 3 Gulshan, Karachi. 4.9 star rating with over 150 satisfied clients.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-bold tracking-wider uppercase text-amber-500">Quick Links</h4>
            <ul class="space-y-2 text-sm text-gray-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Habib</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Our Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Work Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact & Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-bold tracking-wider uppercase text-amber-500">Get in Touch</h4>
            <div class="space-y-2 text-sm text-gray-400">
              <p>{{ business.address }}</p>
              <p>Phone: <a :href="`tel:${business.phone}`" class="text-amber-400 font-semibold hover:underline">{{ business.phone }}</a></p>
              <p class="pt-2">
                <UButton
                  :to="`tel:${business.phone}`"
                  icon="i-lucide-phone-call"
                  color="amber"
                  size="sm"
                  class="rounded-xl font-bold"
                >
                  Call Now
                </UButton>
              </p>
            </div>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500">
          <p>&copy; {{ new Date().getFullYear() }} Habib Plumbing and Electric. All rights reserved.</p>
          <p class="mt-4 sm:mt-0">Karachi, Pakistan</p>
        </div>
      </div>
    </footer>
  </div>
</template>
