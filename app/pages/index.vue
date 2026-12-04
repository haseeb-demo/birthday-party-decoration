<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const business = {
  title: "Birthday party decoration",
  category: "Event planner",
  categories: ["Event planner"],
  address: "flowers market, Street 57, F-10/3 F 10/3 F-10, Islamabad, 44000, Pakistan",
  complete_address: {
    borough: "F-10/3 F 10/3 F-10",
    street: "flowers market, Street 57",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  phone: "+92 301 5607908",
  web_site: "",
  emails: [],
  latitude: 33.695794899999996,
  longitude: 73.0110804,
  timezone: "Asia/Karachi",
  review_count: 28,
  review_rating: 4.9,
  reviews_per_rating: { "1": 1, "2": 0, "3": 0, "4": 0, "5": 27 },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdyopZIsX1bKqJoPiTY8DqlLc0LPC4UzgLeP5jvJIKiIGI6YpYk7FoGPpjPhRoEWE_MDXJWOx5NwTcnptC73Jm_wFzhMicIg1jIPJxYpaaxcV73sI8ytt9Hb2lhCDyLONBtQxSwBQ=w408-h725-k-no",
  open_hours: {
    Monday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Friday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Meshi",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWNQZzQjCluUE1fZZKc5YbiiaDY3fgtJ46yGPg_6vOs18pyB8Qx=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Really nice and neat work 👍🏻",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLcN6DDJSwBSZHODKL5aOZBUA6LTR3pxWSFrvAGM0R1t5kKylMykvAwn-TzU50ol0vwIVV2kPnuMg9sh764xxUDL4AB2p-vM1ewnZpD8RjPE06TpZlMsg6giNqR43-JXHRxwQ_DPuieNBtkE=k-no"],
      When: "10 months ago",
      published_at: "2026-01-10T16:04:08.548307Z",
      language: "en"
    },
    {
      Name: "Muhammad Usman",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKIT-uH3oH5tar7h5zyoBSQKDjUsRuAPkvlpCe-vsbu-534Ig=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "They are done very good work. Really nice",
      Images: null,
      When: "7 months ago",
      published_at: "2026-05-03T09:00:11.058474Z",
      language: "en"
    },
    {
      Name: "Muhammad Salman",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXyB85ITo_KmhKXv22UU1WR1S2dgsSIrNhXJuBn7jTO6rJEw90UxA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Excellent and mind blowing decorations",
      Images: null,
      When: "a month ago",
      published_at: "2026-11-01T07:59:07.43753Z",
      language: "en"
    },
    {
      Name: "zahid shaikh",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXzzCI-Ew-FctfMv1Aimce5bDMvMp8H1Kaf6C-sLMFx9vjkbS2O=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Yeah I had excellent experience",
      Images: null,
      When: "6 months ago",
      published_at: "2026-05-05T08:06:24.548768Z",
      language: "en"
    },
    {
      Name: "Kn Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJHVI7JAc55j2m7Sj7EsT55hl_fIrwbABLsagqGF_a4KbDvoQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Beautiful very nice👍",
      Images: null,
      When: "a year ago",
      published_at: "2025-07-13T06:40:40.42412Z",
      language: "en"
    }
  ]
}

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: "Birthday party decoration | Event planner in Islamabad",
  description: "Professional birthday party decoration services in F-10/3, Islamabad. Rated 4.9 out of 5 stars by customers for neat, beautiful and excellent event planning.",
  ogTitle: "Birthday party decoration | Event planner in Islamabad",
  ogDescription: "Professional birthday party decoration services in F-10/3, Islamabad. Rated 4.9 out of 5 stars by customers.",
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: "Birthday party decoration | Event planner in Islamabad",
  twitterDescription: "Professional birthday party decoration services in F-10/3, Islamabad. Rated 4.9 out of 5 stars by customers."
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const brandStyles = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

const mobileMenuOpen = ref(false)
const todayDayName = ref<string | null>(null)

onMounted(() => {
  try {
    if (business.timezone) {
      todayDayName.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
    }
  } catch {
    todayDayName.value = null
  }
})

const cleanAddress = computed(() => {
  const ca = business.complete_address
  const parts = [ca.street, ca.borough, ca.city, ca.postal_code].filter(Boolean)
  if (parts.length > 0) return parts.join(', ')
  return business.address.replace(/\|/g, '').trim()
})

const telLink = computed(() => {
  const digits = business.phone.replace(/[^\+\d]/g, '')
  return `tel:${digits}`
})

const directionsLink = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(cleanAddress.value)}`
})

const mapEmbedSrc = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return `https://www.google.com/maps?q=${encodeURIComponent(cleanAddress.value)}&output=embed`
})

const galleryImages = computed(() => {
  const imgs: { url: string; alt: string }[] = []
  if (business.thumbnail) {
    imgs.push({ url: business.thumbnail, alt: `${business.title} – ${business.category}` })
  }
  for (const review of business.user_reviews) {
    if (review.Images) {
      for (const imgUrl of review.Images) {
        imgs.push({ url: imgUrl, alt: `Photo shared by ${review.Name} in a Google review` })
      }
    }
  }
  return imgs
})

const ratingDistribution = computed(() => {
  const total = business.review_count || 1
  const per = business.reviews_per_rating
  return [
    { stars: 5, count: per["5"], pct: (per["5"] / total) * 100 },
    { stars: 4, count: per["4"], pct: (per["4"] / total) * 100 },
    { stars: 3, count: per["3"], pct: (per["3"] / total) * 100 },
    { stars: 2, count: per["2"], pct: (per["2"] / total) * 100 },
    { stars: 1, count: per["1"], pct: (per["1"] / total) * 100 },
  ]
})

const accessibilityOptions = computed(() => {
  const accGroup = business.about.find(g => g.id === 'accessibility')
  if (!accGroup) return []
  return accGroup.options.filter(o => o.enabled)
})

const reviewsWithText = computed(() => {
  return business.user_reviews.filter(r => r.Description && r.Description.trim().length > 0)
})

const heroImageUrl = computed(() => {
  if (business.thumbnail) {
    return business.thumbnail.replace(/=w\d+-[^&]+/g, '=w1200-k-no')
  }
  return ''
})

const handleImgError = (e: Event) => {
  const target = e.target as HTMLElement
  const container = target.closest('div, figure, article')
  if (container) {
    container.style.display = 'none'
  } else {
    target.style.display = 'none'
  }
}

const formatDate = (isoStr: string) => {
  try {
    const d = new Date(isoStr)
    return d.toLocaleDateString('en-US', { month: 'long', year: 'numeric' })
  } catch {
    return ''
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="brandStyles">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-stone-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <a href="#home" class="font-serif text-lg font-bold tracking-tight text-stone-900 flex items-center gap-2">
          <span class="w-2.5 h-2.5 rounded-full bg-(--brand)"></span>
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
          <a href="#services" class="hover:text-stone-900 transition-colors">Services</a>
          <a v-if="galleryImages.length > 0" href="#gallery" class="hover:text-stone-900 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-stone-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-stone-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-stone-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a :href="telLink" class="inline-flex items-center justify-center px-4 py-2 rounded-lg text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs motion-reduce:transition-none">
            Call Now
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 transition-colors"
          aria-label="Toggle menu"
          :aria-expanded="mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-stone-700 hover:text-stone-900 font-medium">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-stone-700 hover:text-stone-900 font-medium">Services</a>
        <a @click="mobileMenuOpen = false" v-if="galleryImages.length > 0" href="#gallery" class="block py-2 text-stone-700 hover:text-stone-900 font-medium">Gallery</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-stone-700 hover:text-stone-900 font-medium">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-stone-700 hover:text-stone-900 font-medium">Hours</a>
        <a @click="mobileMenuOpen = false" href="#contact" class="block py-2 text-stone-700 hover:text-stone-900 font-medium">Contact</a>
        <div class="pt-2">
          <a :href="telLink" class="w-full inline-flex items-center justify-center px-4 py-2.5 rounded-lg text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section id="home" class="relative pt-16 pb-20 md:pt-24 md:pb-32 overflow-hidden bg-stone-50 border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="size-3.5 fill-current" />
                <span>{{ business.review_rating }} Rating · {{ business.review_count }} Google Reviews</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-stone-900 tracking-tight text-balance">
                {{ business.title }}
              </h1>
              <p class="text-lg sm:text-xl text-stone-600 text-pretty leading-relaxed">
                Professional event planning and bespoke celebration styling located in {{ business.complete_address.borough || 'Islamabad' }}. Delivering neat, beautiful, and memorable decorations for your special moments.
              </p>
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a :href="telLink" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm motion-reduce:transition-none">
                  <UIcon name="i-lucide-phone" class="size-4" />
                  Call {{ business.phone }}
                </a>
                <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl font-medium text-stone-700 bg-white border border-stone-300 hover:bg-stone-100 transition-colors shadow-xs motion-reduce:transition-none">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-stone-500" />
                  Get Directions
                </a>
              </div>
              <div class="flex items-center gap-6 pt-4 text-sm text-stone-500">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ cleanAddress }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-gradient-to-tr from-(--brand)/20 to-stone-200 rounded-2xl blur-lg opacity-70"></div>
                <div class="relative bg-white p-2 rounded-2xl shadow-xl border border-stone-200 aspect-[4/5] overflow-hidden">
                  <img 
                    v-if="heroImageUrl"
                    :src="heroImageUrl" 
                    :alt="`${business.title} – ${business.category}`"
                    width="600"
                    height="750"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    @error="handleImgError"
                    class="w-full h-full object-cover rounded-xl"
                  />
                  <div v-else class="w-full h-full flex items-center justify-center bg-stone-100 rounded-xl text-stone-400">
                    <UIcon name="i-lucide-star" class="size-12" />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-b border-stone-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-stone-100 [&:not(:first-child)]:border-l-0">
            <div class="px-2">
              <div class="text-2xl font-bold font-serif text-stone-900">{{ business.review_rating }} / 5.0</div>
              <div class="text-xs text-stone-500 mt-1 uppercase tracking-wider font-medium">Google Rating</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-bold font-serif text-stone-900">{{ business.review_count }}</div>
              <div class="text-xs text-stone-500 mt-1 uppercase tracking-wider font-medium">Happy Clients</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-bold font-serif text-stone-900">24/7</div>
              <div class="text-xs text-stone-500 mt-1 uppercase tracking-wider font-medium">Open Every Day</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-bold font-serif text-stone-900">F-10/3</div>
              <div class="text-xs text-stone-500 mt-1 uppercase tracking-wider font-medium">Islamabad</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-stone-100 text-stone-700 text-xs font-semibold tracking-wide uppercase">
                About The Business
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
                Crafting memorable celebrations in Islamabad
              </h2>
              <p class="text-stone-600 leading-relaxed text-lg">
                Located in the heart of the flowers market at Street 57, F-10/3, Islamabad, Birthday party decoration specializes in pristine, elegant, and neatly executed party styling. Reviewers consistently highlight our neat workmanship, attention to detail, and mind-blowing decorative setups.
              </p>
              
              <div v-if="accessibilityOptions.length > 0" class="pt-4 border-t border-stone-200">
                <h3 class="text-sm font-semibold uppercase tracking-wider text-stone-900 mb-3">Accessibility Features</h3>
                <ul class="space-y-2">
                  <li v-for="opt in accessibilityOptions" :key="opt.name" class="flex items-center gap-2 text-sm text-stone-600">
                    <UIcon name="i-lucide-star" class="size-4 text-(--brand)" />
                    <span>{{ opt.name }}</span>
                  </li>
                </ul>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-stone-50 border border-stone-200 rounded-2xl p-8 space-y-6 shadow-sm">
                <h3 class="text-xl font-serif font-semibold text-stone-900">Why Customers Choose Us</h3>
                <div class="space-y-4">
                  <div class="flex items-start gap-4">
                    <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0 mt-1">
                      <UIcon name="i-lucide-star" class="size-5" />
                    </div>
                    <div>
                      <h4 class="font-medium text-stone-900">Neat & Detailed Work</h4>
                      <p class="text-sm text-stone-600 mt-1">Customers praise our meticulous setup and clean finishing touches.</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-4">
                    <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0 mt-1">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <h4 class="font-medium text-stone-900">Open 24 Hours</h4>
                      <p class="text-sm text-stone-600 mt-1">Available around the clock to plan and prepare for your special occasions.</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-4">
                    <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0 mt-1">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <h4 class="font-medium text-stone-900">Convenient Location</h4>
                      <p class="text-sm text-stone-600 mt-1">Easily accessible in F-10/3 Islamabad with wheelchair-accessible facilities.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 md:py-28 bg-stone-50 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Event Planning & Decoration Services
            </h2>
            <p class="text-stone-600 text-lg">
              Specialized celebration designs tailored to your theme and venue.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                01
              </div>
              <h3 class="text-xl font-serif font-semibold text-stone-900">Birthday Celebrations</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Customized birthday party decor featuring stunning balloons, banners, backdrops, and table settings designed to impress guests of all ages.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                02
              </div>
              <h3 class="text-xl font-serif font-semibold text-stone-900">Special Events & Parties</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Professional event planning and theme decorations executed with pristine neatness and mind-blowing attention to detail.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                03
              </div>
              <h3 class="text-xl font-serif font-semibold text-stone-900">Custom Floral & Styling</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Sourced directly from the flowers market in F-10/3, bringing vibrant floral arrangements and cohesive styling to every celebration.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Work & Guest Photos
            </h2>
            <p class="text-stone-600 text-lg">
              Photos shared by guests and our decoration showcase on Google.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="bg-stone-100 rounded-2xl overflow-hidden border border-stone-200 aspect-[4/3]">
              <img 
                :src="img.url" 
                :alt="img.alt"
                width="600"
                height="450"
                loading="lazy"
                decoding="async"
                @error="handleImgError"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500 motion-reduce:transition-none"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 md:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-4">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
                Customer Reviews
              </h2>
              <p class="text-stone-600">
                Rated <strong class="text-stone-900 font-semibold">{{ business.review_rating }} out of 5</strong> based on {{ business.review_count }} verified Google reviews.
              </p>
              
              <div class="bg-white p-6 rounded-2xl border border-stone-200 space-y-3 shadow-xs">
                <div v-for="item in ratingDistribution" :key="item.stars" class="flex items-center gap-3 text-sm">
                  <span class="w-12 font-medium text-stone-700">{{ item.stars }} star</span>
                  <div class="flex-1 h-2.5 bg-stone-100 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${item.pct}%` }"></div>
                  </div>
                  <span class="w-8 text-right text-stone-500 text-xs">{{ item.count }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div v-for="(rev, idx) in reviewsWithText" :key="idx" class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs flex flex-col justify-between space-y-4">
                <div class="space-y-3">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="sm" />
                      <div>
                        <h3 class="font-medium text-stone-900 text-sm">{{ rev.Name }}</h3>
                        <p class="text-xs text-stone-400">{{ formatDate(rev.published_at) }}</p>
                      </div>
                    </div>
                    <div class="flex items-center text-amber-500">
                      <UIcon v-for="n in rev.Rating" :key="n" name="i-lucide-star" class="size-4 fill-current" />
                    </div>
                  </div>
                  <p class="text-stone-600 text-sm leading-relaxed whitespace-pre-line">
                    "{{ rev.Description }}"
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 md:py-28 bg-white border-t border-stone-200">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-stone-600">
              We are open around the clock to serve you.
            </p>
          </div>

          <div class="bg-stone-50 border border-stone-200 rounded-2xl overflow-hidden shadow-xs divide-y divide-stone-200">
            <div 
              v-for="(hoursList, dayName) in business.open_hours" 
              :key="dayName"
              class="px-6 py-4 flex items-center justify-between text-sm"
              :class="{ 'bg-(--brand-soft)/50 font-semibold text-(--brand-ink)': todayDayName === dayName }"
            >
              <span class="text-stone-800">{{ dayName }}</span>
              <span class="text-stone-600">
                <template v-for="(range, idx) in hoursList" :key="idx">
                  {{ range }}
                </template>
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Contact -->
      <section id="contact" class="py-20 md:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Visit & Connect
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
                Let's Plan Your Celebration
              </h2>
              <p class="text-stone-600 leading-relaxed">
                Contact us directly by phone or visit our location in Islamabad for consultation and booking.
              </p>

              <div class="space-y-4 pt-2">
                <a :href="telLink" class="flex items-center gap-4 p-4 rounded-xl bg-white border border-stone-200 hover:border-stone-300 transition-colors shadow-xs">
                  <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-stone-500 uppercase tracking-wider">Phone Number</div>
                    <div class="text-stone-900 font-semibold text-lg">{{ business.phone }}</div>
                  </div>
                </a>

                <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="flex items-center gap-4 p-4 rounded-xl bg-white border border-stone-200 hover:border-stone-300 transition-colors shadow-xs">
                  <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-stone-500 uppercase tracking-wider">Location</div>
                    <div class="text-stone-900 font-medium text-sm">{{ cleanAddress }}</div>
                  </div>
                </a>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-white p-3 rounded-2xl border border-stone-200 shadow-xl overflow-hidden aspect-[4/3]">
                <iframe
                  :src="mapEmbedSrc"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing ${business.title}`"
                  class="w-full h-full rounded-xl"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-stone-200 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="flex flex-col md:flex-row items-center justify-between gap-6">
          <div>
            <a href="#home" class="font-serif text-lg font-bold text-stone-900 flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-(--brand)"></span>
              {{ business.title }}
            </a>
            <p class="text-xs text-stone-500 mt-1">Professional event planning & birthday party decoration in Islamabad.</p>
          </div>

          <div class="flex items-center gap-6 text-sm font-medium text-stone-600">
            <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
            <a href="#services" class="hover:text-stone-900 transition-colors">Services</a>
            <a href="#reviews" class="hover:text-stone-900 transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-stone-900 transition-colors">Hours</a>
            <a href="#contact" class="hover:text-stone-900 transition-colors">Contact</a>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-100 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-stone-500">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
          </div>
          <div>
            <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="hover:underline">
              View on Google Maps
            </a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
