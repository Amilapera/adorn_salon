<template>
  <q-page class="bg-dark text-white q-pb-xl">
    
    <!-- Hero Banner for Services -->
    <div class="services-hero flex flex-center text-center q-pa-md relative-position">
      <div class="absolute-full bg-black" style="opacity: 0.6;"></div>
      <div class="relative-position text-white" style="z-index: 1; max-width: 800px;">
        <h1 class="text-h3 text-md-h2 text-weight-bolder q-mb-md">Our Premium Services</h1>
        <p class="text-h6 text-weight-light text-grey-3">
          Discover a full range of luxury hair, beauty, and grooming treatments for both men and women, tailored to perfection.
        </p>
      </div>
    </div>

    <div class="q-px-md q-py-xl" style="max-width: 1200px; margin: 0 auto;">
      
      <!-- Men's Grooming Section -->
      <div class="q-mb-xl">
        <div class="row items-center q-mb-lg">
          <q-icon name="content_cut" color="primary" size="3rem" class="q-mr-md" />
          <h2 class="text-h4 text-weight-bold m-0">Men's Grooming</h2>
        </div>
        <div class="divider-left bg-primary q-mb-lg"></div>
        
        <div class="row q-col-gutter-lg">
          <div class="col-12 col-md-6" v-for="(item, index) in mensServices" :key="index">
            <q-card class="bg-black text-white service-list-card flat bordered border-dark q-pa-md">
              <div class="q-mb-sm">
                <div class="text-h6 text-weight-bold">{{ item.name }}</div>
              </div>
              <p class="text-grey-5 m-0">{{ item.desc }}</p>
            </q-card>
          </div>
        </div>
      </div>

      <!-- Women's Hair & Styling Section -->
      <div class="q-mb-xl q-pt-lg">
        <div class="row items-center q-mb-lg">
          <q-icon name="face_3" color="primary" size="3rem" class="q-mr-md" />
          <h2 class="text-h4 text-weight-bold m-0">Women's Hair & Styling</h2>
        </div>
        <div class="divider-left bg-primary q-mb-lg"></div>
        
        <div class="row q-col-gutter-lg">
          <div class="col-12 col-md-6" v-for="(item, index) in womensServices" :key="index">
            <q-card class="bg-black text-white service-list-card flat bordered border-dark q-pa-md">
              <div class="q-mb-sm">
                <div class="text-h6 text-weight-bold">{{ item.name }}</div>
              </div>
              <p class="text-grey-5 m-0">{{ item.desc }}</p>
            </q-card>
          </div>
        </div>
      </div>

      <!-- Beauty & Spa Section -->
      <div class="q-mb-xl q-pt-lg">
        <div class="row items-center q-mb-lg">
          <q-icon name="spa" color="primary" size="3rem" class="q-mr-md" />
          <h2 class="text-h4 text-weight-bold m-0">Beauty & Spa Therapies</h2>
        </div>
        <div class="divider-left bg-primary q-mb-lg"></div>
        
        <div class="row q-col-gutter-lg">
          <div class="col-12 col-md-6" v-for="(item, index) in beautyServices" :key="index">
            <q-card class="bg-black text-white service-list-card flat bordered border-dark q-pa-md">
              <div class="q-mb-sm">
                <div class="text-h6 text-weight-bold">{{ item.name }}</div>
              </div>
              <p class="text-grey-5 m-0">{{ item.desc }}</p>
            </q-card>
          </div>
        </div>
      </div>

      <!-- Call to action -->
      <div class="text-center q-mt-xl q-pt-xl border-top">
        <h3 class="text-h4 text-weight-bold q-mb-md">Ready to upgrade your look?</h3>
        <p class="text-grey-4 text-subtitle1 q-mb-xl">Book your appointment today and experience the best salon service in Rambukkana.</p>
        <q-btn color="primary" size="lg" label="Book an Appointment" @click="openBookingModal" no-caps rounded class="q-px-xl text-weight-bold shadow-3" />
      </div>

    </div>
  </q-page>
</template>

<script setup>
import { inject } from 'vue'

const openBookingModal = inject('openBookingModal')

const mensServices = [
  { name: 'Precision Haircut & Wash', desc: 'Expert scissor or clipper cut tailored to your face shape, followed by a refreshing wash.' },
  { name: 'Beard Trim & Sculpting', desc: 'Detailed beard shaping, line-up, and trimming using premium oils and hot towel finish.' },
  { name: 'Hair Coloring / Highlighting', desc: 'Professional grey coverage or modern fashion highlights for a fresh look.' },
  { name: 'Men\'s Head & Shoulder Massage', desc: 'Relaxing 30-minute massage to relieve stress and improve blood circulation.' }
]

const womensServices = [
  { name: 'Ladies Cut & Blow Dry', desc: 'Trendy layered, bob, or straight cuts finished with a professional volumizing blow dry.' },
  { name: 'Keratin & Rebonding', desc: 'Long-lasting permanent straightening or smoothing treatments for silky, frizz-free hair.' },
  { name: 'Root Touch-Up & Full Color', desc: 'High-quality ammonia-free colors from global brands to give you a vibrant, healthy shine.' },
  { name: 'Bridal & Occasion Dressing', desc: 'Complete hair styling, saree draping, and professional makeup for your special day.' }
]

const beautyServices = [
  { name: 'Deep Cleansing Facial', desc: 'Thorough skin cleanup including exfoliation, blackhead removal, and a soothing mask.' },
  { name: 'Premium HydraFacial', desc: 'Advanced hydrating and anti-aging facial treatment for a glowing, youthful complexion.' },
  { name: 'Manicure & Pedicure', desc: 'Complete nail care, cuticle removal, relaxing soak, and high-quality polish application.' },
  { name: 'Threading & Waxing', desc: 'Gentle hair removal for eyebrows, upper lip, face, and full body using premium wax.' }
]
</script>

<style scoped>
.services-hero {
  height: 40vh;
  min-height: 300px;
  background-image: url('/images/salon_interior.png');
  background-size: cover;
  background-position: center;
}

.m-0 {
  margin: 0;
}

.divider-left {
  width: 50px;
  height: 4px;
  border-radius: 2px;
}

.border-dark {
  border: 1px solid #222;
  border-radius: 8px;
}

.border-top {
  border-top: 1px solid #222;
}

.service-list-card {
  transition: all 0.3s ease;
  height: 100%;
}

.service-list-card:hover {
  transform: translateX(5px);
  border-color: var(--q-primary);
  background-color: #111 !important;
}

@media (max-width: 599px) {
  .services-hero {
    height: 30vh;
  }
}
</style>
