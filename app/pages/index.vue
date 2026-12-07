<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: 67.0378662,
  title: 'Medical and dental care clinic',
  category: 'Hospital',
  address: 'DHA Phase 5 Tauheed Commercial Area Defence V Defence Housing Authority, Karachi, 75500, Pakistan',
  open_hours: {
    Friday: ["9–11 AM"],
    Monday: ["9–11 AM"],
    Saturday: ["9–11 AM"],
    Sunday: ["9 AM–9 PM"],
    Thursday: ["9–11 AM"],
    Tuesday: ["9–11 AM"],
    Wednesday: ["9–11 AM"]
  },
  phone: "+92 333 7306750",
  review_count: 5,
  review_rating: 5,
  latitude: 24.808016199999997,
  longtitude: 67.0378662,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfedC_t53c2luHkEgAqM06WOsizdnrxWIydFtRMO8lIJW6EX4cveHShYiC5quvEpJcuf1samK-Ulhk8h9NxRM_lk4HKADJTd6FMwIOZLCCGbVmxSIMhWIYbaxv4hOCqdkhcYXSuDg=w408-h306-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJ67g4xw89sz4RHSxvy7SM3Kc",
  images: [
    { title: "All", image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TYzOaUGoaq8BTWtK_ux8elXbly2w1gOQuxwISeY30r7DNDu7aKBvonMB5xpqIJ7xYGFqp82VKHXfXtsdp5TZLsIflTDESx1txIJLmloz5153mu39_33KqgzhjNZqIBLhDBfb_upA=w397-h298-k-no" }
  ],
  complete_address: {
    borough: "DHA Phase 5 Tauheed Commercial Area Defence V Defence Housing Authority",
    city: "Karachi",
    postal_code: "75500",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Saqib Sajjad",
      Rating: 5,
      Description: "Used their services for dental scaling and polishing. They have got hygienic equipment. Dr. Sanjay managed the process very professionally. Very satisfied with their services.",
      When: "5 years ago",
      published_at: "2021-08-16T15:14:19.118768Z"
    },
    {
      Name: "Suneel Kumar",
      Rating: 5,
      Description: "Best clinic for dental treatment, specialy doctor OM Parkash is very good, caring & cooperative doctor",
      When: "6 years ago",
      published_at: "2020-03-18T16:05:56.181204Z"
    }
  ]
})

const businessName = computed(() => b.value?.title || 'Medical and dental care clinic')
const businessCategory = computed(() => b.value?.category || 'Medical Clinic')
const businessCity = computed(() => b.value?.complete_address?.city || 'Karachi')
const businessAddress = computed(() => b.value?.address || 'DHA Phase 5, Karachi')
const businessPhone = computed(() => b.value?.phone || '')
const businessRating = computed(() => b.value?.review_rating || 5)
const businessReviewCount = computed(() => b.value?.review_count || 0)

useSeoMeta({
  title: `${businessName.value} | ${businessCategory.value} in ${businessCity.value}`,
  description: `Professional healthcare and dental services at ${businessName.value} located in ${businessCity.value}. View opening hours, reviews, and contact information.`,
  ogTitle: `${businessName.value} | ${businessCategory.value}`,
  ogDescription: `Professional healthcare and dental services at ${businessName.value} located in ${businessCity.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value} | ${businessCategory.value}`,
  twitterDescription: `Professional healthcare and dental services at ${businessName.value} located in ${businessCity.value}.`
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

useSchemaOrg([
  defineWebPage({
    name: businessName.value
  }),
  defineWebSite({
    name: businessName.value
  }),
  defineLocalBusiness({
    name: businessName.value,
    image: b.value?.thumbnail || '',
    telephone: businessPhone.value,
    address: businessAddress.value,
    priceRange: '$$',
    geo: {
      latitude: b.value?.latitude || 24.808016,
      longitude: b.value?.longitude || 67.037866
    }
  })
])

const mobileMenuOpen = ref(false)
const activeDay = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const todayIndex = new Date().getDay()
  activeDay.value = days[todayIndex]
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please fill in all required fields.'
    return
  }

  if (email.length > 254 || !email.includes('@')) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'success'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${message}`)
  
  const recipient = 'info@example.com' 
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
}

const validImages = computed(() => {
  const imgs = Array.isArray(b.value?.images) ? b.value.images : []
  const thumb = b.value?.thumbnail
  const list = imgs.map(i => i?.image).filter(Boolean) as string[]
  if (thumb && !list.includes(thumb)) {
    list.unshift(thumb)
  }
  return list
})

const validReviews = computed(() => {
  const revs = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return revs.filter(r => r && (r.Description || r.text_original))
})

const faqList = [
  {
    q: 'What are your operating hours?',
    a: 'We are open Monday through Saturday from 9 AM to 11 AM, and Sunday from 9 AM to 9 PM.'
  },
  {
    q: 'Where is the clinic located?',
    a: `We are conveniently located at ${businessAddress.value}.`
  },
  {
    q: 'How can I book an appointment?',
    a: `You can reach us directly by phone at ${businessPhone.value} or use our contact form to send an enquiry.`
  },
  {
    q: 'What services do you offer?',
    a: 'We provide specialized medical and dental care services, including professional dental scaling, polishing, and consultations.'
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-teal-500 selection:text-white" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-700">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 text-slate-900 font-bold text-lg tracking-tight">
          <span class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-black">
            <UIcon name="i-lucide-activity" class="size-5" />
          </span>
          <span class="max-w-[240px] sm:max-w-none truncate">{{ businessName }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <UButton 
            v-if="businessPhone" 
            :to="`tel:${businessPhone}`" 
            color="neutral" 
            variant="outline" 
            icon="i-lucide-phone"
            class="rounded-xl font-medium"
          >
            {{ businessPhone }}
          </UButton>
          <UButton 
            to="#contact" 
            class="rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5"
          >
            Contact Us
          </UButton>
        </div>

        <!-- Mobile menu button -->
        <button 
          type="button" 
          class="md:hidden p-2 rounded-xl text-slate-600 hover:bg-slate-100 focus:outline-hidden"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-slate-100 bg-white px-4 py-6 space-y-4">
        <nav class="flex flex-col space-y-3 font-medium text-slate-700">
          <a href="#about" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">About</a>
          <a href="#services" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">Services</a>
          <a href="#reviews" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">Reviews</a>
          <a href="#hours" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">Hours</a>
          <a href="#location" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">Location</a>
          <a href="#faq" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">FAQ</a>
        </nav>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
          <UButton 
            v-if="businessPhone" 
            :to="`tel:${businessPhone}`" 
            color="neutral" 
            variant="outline" 
            icon="i-lucide-phone"
            class="justify-center rounded-xl"
          >
            {{ businessPhone }}
          </UButton>
          <UButton 
            to="#contact" 
            class="justify-center rounded-xl bg-(--brand) text-white"
            @click="mobileMenuOpen = false"
          >
            Contact Us
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-8">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white border border-teal-100 text-(--brand) text-sm font-medium shadow-xs">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Verified {{ businessCategory }} in {{ businessCity }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 text-balance">
                {{ businessName }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 leading-relaxed text-pretty">
                Dedicated professional care providing expert medical and dental treatments in a clean, hygienic, and welcoming environment.
              </p>

              <div v-if="businessRating > 0 && businessReviewCount > 0" class="flex items-center gap-3">
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
                </div>
                <span class="text-sm font-bold text-slate-900">{{ businessRating }}.0</span>
                <span class="text-sm text-slate-500">({{ businessReviewCount }} verified patient reviews)</span>
              </div>

              <div class="flex flex-col sm:flex-row gap-4 pt-2">
                <UButton 
                  to="#contact" 
                  size="xl" 
                  class="rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 justify-center shadow-md shadow-teal-900/10"
                >
                  Book Appointment / Enquire
                </UButton>
                <UButton 
                  v-if="businessPhone" 
                  :to="`tel:${businessPhone}`" 
                  size="xl" 
                  color="neutral" 
                  variant="outline" 
                  icon="i-lucide-phone"
                  class="rounded-xl font-semibold justify-center bg-white"
                >
                  Call Now
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-gradient-to-tr from-teal-500/20 to-emerald-500/20 rounded-3xl blur-xl"></div>
                <div class="relative bg-white p-3 rounded-3xl shadow-xl border border-teal-100/50">
                  <img 
                    v-if="validImages[0]" 
                    :src="validImages[0]" 
                    :alt="businessName"
                    class="rounded-2xl w-full h-[360px] object-cover"
                    loading="eager"
                    fetchpriority="high"
                  />
                  <div v-else class="rounded-2xl w-full h-[360px] bg-slate-100 flex items-center justify-center text-slate-400">
                    <UIcon name="i-lucide-image" class="size-16" />
                  </div>
                  <div class="absolute bottom-6 left-6 right-6 bg-white/90 backdrop-blur-md p-4 rounded-xl border border-slate-100 shadow-sm flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <div class="w-10 h-10 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center">
                        <UIcon name="i-lucide-clock" class="size-5" />
                      </div>
                      <div>
                        <div class="text-xs text-slate-500">Visit Us Today</div>
                        <div class="text-sm font-bold text-slate-900">Professional Healthcare</div>
                      </div>
                    </div>
                    <UBadge color="success" variant="subtle" class="rounded-full">Open</UBadge>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-slate-100 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-slate-100 [&:nth-child(even)]:border-none">
            <div class="space-y-1 px-4">
              <div class="text-slate-400 text-sm font-medium">Category</div>
              <div class="text-slate-900 font-bold text-base sm:text-lg">{{ businessCategory }}</div>
            </div>
            <div class="space-y-1 px-4">
              <div class="text-slate-400 text-sm font-medium">Location</div>
              <div class="text-slate-900 font-bold text-base sm:text-lg truncate">{{ businessCity }}</div>
            </div>
            <div class="space-y-1 px-4">
              <div class="text-slate-400 text-sm font-medium">Patient Rating</div>
              <div class="text-slate-900 font-bold text-base sm:text-lg flex items-center justify-center gap-1">
                <span>{{ businessRating }}.0</span>
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
              </div>
            </div>
            <div class="space-y-1 px-4">
              <div class="text-slate-400 text-sm font-medium">Total Reviews</div>
              <div class="text-slate-900 font-bold text-base sm:text-lg">{{ businessReviewCount }} Reviews</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <span class="text-(--brand) font-semibold text-sm tracking-wider uppercase">About Our Practice</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Committed to your health and comfortable care
              </h2>
              <p class="text-slate-600 leading-relaxed">
                Located in the heart of {{ businessCity }} at {{ businessAddress }}, {{ businessName }} offers specialized medical and dental treatments. Our professional practitioners utilize modern hygienic equipment to ensure every patient receives safe, attentive, and high-quality care.
              </p>
              <div class="grid sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 p-4 rounded-2xl bg-slate-50 border border-slate-100">
                  <div class="p-2 rounded-xl bg-teal-50 text-(--brand) shrink-0">
                    <UIcon name="i-lucide-check-circle" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Hygienic Equipment</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Strict sterilization protocols.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3 p-4 rounded-2xl bg-slate-50 border border-slate-100">
                  <div class="p-2 rounded-xl bg-teal-50 text-(--brand) shrink-0">
                    <UIcon name="i-lucide-user-check" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Professional Team</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Experienced medical experts.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <img 
                  v-if="validImages[1] || validImages[0]" 
                  :src="validImages[1] || validImages[0]" 
                  alt="Clinic interior" 
                  class="rounded-2xl object-cover w-full h-64 shadow-md"
                  loading="lazy"
                />
                <img 
                  v-if="validImages[0]" 
                  :src="validImages[0]" 
                  alt="Clinic equipment" 
                  class="rounded-2xl object-cover w-full h-64 shadow-md mt-8"
                  loading="lazy"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-(--brand) font-semibold text-sm tracking-wider uppercase">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Specialized Medical & Dental Services
            </h2>
            <p class="text-slate-600">
              Professional care tailored to your needs with a strong focus on patient comfort and safety.
            </p>
          </div>

          <div class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Dental Treatments & Care</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Comprehensive dental services including professional dental scaling, polishing, and routine checkups performed with hygienic equipment by experienced doctors.
              </p>
              <ul class="space-y-2 pt-2 text-sm text-slate-700">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-(--brand)" />
                  <span>Dental Scaling & Polishing</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-(--brand)" />
                  <span>Hygienic Sterilized Equipment</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-(--brand)" />
                  <span>Professional Dental Consultations</span>
                </li>
              </ul>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Medical Care Clinic</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                General medical consultations and healthcare support delivered in a professional environment dedicated to patient wellness and recovery.
              </p>
              <ul class="space-y-2 pt-2 text-sm text-slate-700">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-(--brand)" />
                  <span>General Medical Consultations</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-(--brand)" />
                  <span>Patient-Centric Approach</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-(--brand)" />
                  <span>Accessible Location in DHA</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="validImages.length >= 2" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-(--brand) font-semibold text-sm tracking-wider uppercase">Gallery</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              A Look Inside Our Clinic
            </h2>
            <p class="text-slate-600">
              Clean facilities and a welcoming environment for your visits.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in validImages.slice(0, 6)" :key="idx" class="overflow-hidden rounded-2xl border border-slate-100 shadow-sm bg-slate-50 aspect-4/3">
              <img :src="img" :alt="`${businessName} image ${idx + 1}`" class="w-full h-full object-cover hover:scale-105 transition-transform duration-500" loading="lazy" />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-(--brand) font-semibold text-sm tracking-wider uppercase">Why Choose Us</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Trusted by Our Patients
            </h2>
            <p class="text-slate-600">
              Here is what patients frequently highlight about their experiences with us.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-heart-handshake" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Caring & Cooperative Doctors</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Patients consistently mention that our doctors are very caring, cooperative, and attentive to individual needs.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Professional & Hygienic</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Reviewers frequently highlight our hygienic equipment and professional execution during procedures like dental scaling.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Convenient Location</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Situated in DHA Phase 5 Tauheed Commercial Area, our clinic is easily accessible for patients across Karachi.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand) text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-8">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Ready to schedule your visit with us?
          </h2>
          <p class="text-teal-100 text-lg max-w-2xl mx-auto">
            Contact us today to book an appointment or ask any questions about our medical and dental care services.
          </p>
          <div class="flex flex-wrap justify-center gap-4">
            <UButton 
              to="#contact" 
              size="xl" 
              class="rounded-xl bg-white text-(--brand) hover:bg-teal-50 font-bold px-8 shadow-md"
            >
              Get in Touch
            </UButton>
            <UButton 
              v-if="businessPhone" 
              :to="`tel:${businessPhone}`" 
              size="xl" 
              color="neutral" 
              variant="outline" 
              class="rounded-xl font-bold px-8 text-white border-white hover:bg-white/10"
            >
              Call {{ businessPhone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-(--brand) font-semibold text-sm tracking-wider uppercase">Patient Feedback</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Selected Reviews
            </h2>
            <p class="text-slate-600">
              Read authentic feedback from patients who have visited our clinic.
            </p>
          </div>

          <div v-if="validReviews.length > 0" class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div v-for="(review, index) in validReviews" :key="index" class="bg-slate-50 p-8 rounded-3xl border border-slate-100 flex flex-col justify-between space-y-4">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center">
                      {{ review.Name ? review.Name.charAt(0).toUpperCase() : 'P' }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-sm">{{ review.Name || 'Patient' }}</h3>
                      <div class="text-xs text-slate-400">{{ review.When || 'Verified Google Review' }}</div>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                </div>
                <p class="text-slate-600 text-sm leading-relaxed italic">
                  "{{ review.Description || review.text_original }}"
                </p>
              </div>
              <div class="pt-4 border-t border-slate-200/60 text-xs text-slate-400 flex items-center justify-between">
                <span>Verified Google Review</span>
                <span v-if="review.published_at">{{ new Date(review.published_at).toLocaleDateString() }}</span>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-slate-500">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-(--brand) font-semibold text-sm tracking-wider uppercase">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-slate-600">
              Visit us during our regular operating hours.
            </p>
          </div>

          <div class="bg-white rounded-3xl border border-slate-100 shadow-sm overflow-hidden divide-y divide-slate-100">
            <div 
              v-for="(hoursList, day) in (b?.open_hours || {})" 
              :key="day"
              class="p-6 flex items-center justify-between transition-colors"
              :class="activeDay === day ? 'bg-teal-50/50 font-bold' : ''"
            >
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-calendar" class="size-5 text-(--brand)" />
                <span class="text-slate-900">{{ day }}</span>
                <UBadge v-if="activeDay === day" color="success" variant="subtle" size="sm" class="rounded-full ml-2">Today</UBadge>
              </div>
              <div class="text-slate-600 font-medium">
                {{ Array.isArray(hoursList) ? hoursList.join(', ') : hoursList }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-(--brand) font-semibold text-sm tracking-wider uppercase">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Our Location & Contact
            </h2>
            <p class="text-slate-600">
              Visit our clinic in Karachi or reach out by phone.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-slate-50 p-8 rounded-3xl border border-slate-100 space-y-6">
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Address</h3>
                    <p class="text-slate-600 text-sm mt-1 leading-relaxed">{{ businessAddress }}</p>
                  </div>
                </div>

                <div v-if="businessPhone" class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Phone</h3>
                    <a :href="`tel:${businessPhone}`" class="text-(--brand) hover:underline text-sm mt-1 block font-medium">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-globe" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Google Maps</h3>
                    <a 
                      v-if="b?.link" 
                      :href="b.link" 
                      target="_blank" 
                      rel="noopener noreferrer"
                      class="text-(--brand) hover:underline text-sm mt-1 inline-flex items-center gap-1 font-medium"
                    >
                      <span>View on Google Maps</span>
                      <UIcon name="i-lucide-external-link" class="size-3.5" />
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-slate-100 shadow-sm h-[400px] bg-slate-100">
                <iframe 
                  v-if="b?.latitude && b?.longitude"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-slate-400">
                  Map location unavailable
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-(--brand) font-semibold text-sm tracking-wider uppercase">FAQ</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600">
              Find answers to common questions about our clinic.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqList" 
              key="idx" 
              class="group bg-white rounded-2xl border border-slate-100 p-6 shadow-sm open:shadow-md transition-all"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base list-none">
                <span>{{ faq.q }}</span>
                <span class="transition-transform group-open:rotate-180 text-slate-400">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-(--brand) font-semibold text-sm tracking-wider uppercase">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Send Us an Enquiry
              </h2>
              <p class="text-slate-600 leading-relaxed">
                Have questions or want to schedule an appointment? Fill out the form, and our team will get back to you promptly.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="businessPhone" class="flex items-center gap-3 text-slate-700">
                  <div class="w-10 h-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400">Call Us Directly</div>
                    <a :href="`tel:${businessPhone}`" class="font-bold text-slate-900 hover:text-(--brand)">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-slate-700">
                  <div class="w-10 h-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400">Location</div>
                    <div class="font-bold text-slate-900 text-sm">{{ businessAddress }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-slate-50 p-8 sm:p-10 rounded-3xl border border-slate-100 shadow-sm">
                <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-bold text-slate-900">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="contactForm.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe" 
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-bold text-slate-900">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="contactForm.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com" 
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-bold text-slate-900">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="contactForm.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 ..." 
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-bold text-slate-900">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="contactForm.message" 
                      required 
                      maxlength="2000"
                      rows="4" 
                      placeholder="How can we help you?" 
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-sm"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm" aria-live="polite">
                    {{ formErrorMsg }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm space-y-1" aria-live="polite">
                    <p class="font-bold">Your email app should have opened with your message ready.</p>
                    <p class="text-xs">If it did not open automatically, please email us directly or call us.</p>
                  </div>

                  <div class="space-y-3">
                    <button 
                      type="submit" 
                      class="w-full py-4 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold transition-colors shadow-md text-base"
                    >
                      Send Message via Email App
                    </button>
                    <p class="text-xs text-slate-500 text-center">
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
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid md:grid-cols-4 gap-8">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3 text-white font-bold text-lg">
              <span class="w-8 h-8 rounded-lg bg-teal-500/20 text-teal-400 flex items-center justify-center font-black">
                <UIcon name="i-lucide-activity" class="size-4" />
              </span>
              <span>{{ businessName }}</span>
            </div>
            <p class="text-slate-400 text-sm leading-relaxed max-w-sm">
              Professional medical and dental care clinic providing expert treatments in a clean, hygienic environment in {{ businessCity }}.
            </p>
          </div>

          <div class="space-y-4">
            <h3 class="text-white font-bold text-sm">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="text-white font-bold text-sm">Contact Info</h3>
            <ul class="space-y-2 text-sm">
              <li v-if="businessPhone">
                <a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors">{{ businessPhone }}</a>
              </li>
              <li class="text-slate-400">{{ businessAddress }}</li>
              <li v-if="b?.link">
                <a :href="b.link" target="_blank" rel="noopener noreferrer" class="text-teal-400 hover:underline">View on Google Maps</a>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <p>Professional healthcare and dental services.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-100 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <UButton 
        v-if="businessPhone" 
        :to="`tel:${businessPhone}`" 
        color="neutral" 
        variant="outline" 
        icon="i-lucide-phone"
        class="flex-1 justify-center rounded-xl"
      >
        Call
      </UButton>
      <UButton 
        to="#contact" 
        class="flex-1 justify-center rounded-xl bg-(--brand) text-white font-medium"
      >
        Enquire
      </UButton>
    </div>
  </div>
</template>
