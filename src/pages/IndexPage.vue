<template>
  <q-page class="bg-dark text-white">
    <!-- Hero Slider -->
    <q-carousel
      v-model="slide"
      animated
      arrows
      navigation
      infinite
      autoplay
      swipeable
      height="85vh"
      class="bg-black custom-carousel"
    >
      <!-- Slide 1: Unisex Focus -->
      <q-carousel-slide name="1" img-src="images/salon_interior.png">
        <div class="absolute-center text-center transparent-overlay" style="width: 100%; height: 100%; display: flex; flex-direction: column; justify-content: center; align-items: center; background: rgba(0,0,0,0.5); padding: 0 20px;">
          <h1 class="responsive-title text-weight-bolder text-white q-mb-md slide-in-bottom">Unisex Hair & Beauty</h1>
          <p class="responsive-subtitle text-grey-3 q-mb-xl slide-in-bottom delay-1">Premium styling and care for both men and women.</p>
          <q-btn color="primary" size="lg" label="Book Your Appointment" @click="openBookingModal" no-caps rounded class="q-px-xl slide-in-bottom delay-2 text-weight-bold" />
          <div class="text-white q-mt-lg text-subtitle1 slide-in-bottom delay-2 bg-black q-px-md q-py-sm" style="border-radius: 8px; border: 1px solid #333;">
            <q-icon name="schedule" color="primary" class="q-mr-sm" size="sm" /> 
            <span class="text-weight-bold">Open Daily:</span> 9:00 AM - 10:00 PM
          </div>
        </div>
      </q-carousel-slide>

      <!-- Slide 2: Male Focus -->
      <q-carousel-slide name="2" img-src="images/barber_cutting.png">
         <div class="absolute-center text-center transparent-overlay" style="width: 100%; height: 100%; display: flex; flex-direction: column; justify-content: center; align-items: center; background: rgba(0,0,0,0.5); padding: 0 20px;">
          <h1 class="responsive-title text-weight-bolder text-white q-mb-md">Expert Stylists</h1>
          <p class="responsive-subtitle text-grey-3 q-mb-xl">Professional grooming tailored precisely for you.</p>

        </div>
      </q-carousel-slide>

      <!-- Slide 3: Local/International Products -->
      <q-carousel-slide name="3" img-src="images/salon_products.png">
        <div class="absolute-center text-center transparent-overlay" style="width: 100%; height: 100%; display: flex; flex-direction: column; justify-content: center; align-items: center; background: rgba(0,0,0,0.6); padding: 0 20px;">
          <h1 class="responsive-title text-weight-bolder text-white q-mb-md">Quality Products</h1>
          <p class="responsive-subtitle text-grey-3 q-mb-xl">Using the finest local and international brands for your hair and skin.</p>
          <q-btn color="primary" size="lg" label="Explore Services" to="/services" no-caps rounded class="q-px-xl text-weight-bold" />
        </div>
      </q-carousel-slide>
    </q-carousel>

    <!-- Services Section -->
    <div class="q-py-xl q-px-md bg-dark-page">
      <div class="text-center q-mb-xl q-pt-lg">
        <h2 class="text-h4 text-weight-bolder text-white q-mb-sm">Our Services</h2>
        <div class="divider bg-primary mx-auto q-mb-md"></div>
        <p class="text-grey-5 text-subtitle1">Elevate your style with our premium unisex offerings.</p>
      </div>

      <div class="row q-col-gutter-xl justify-center q-px-sm q-pb-xl" style="max-width: 1200px; margin: 0 auto;">
        <!-- Service Card 1 -->
        <div class="col-12 col-sm-6 col-md-4">
          <q-card class="bg-black text-white service-card my-card flat bordered border-dark">
            <q-card-section class="text-center q-pa-xl">
              <q-icon name="content_cut" color="primary" size="4rem" class="q-mb-md" />
              <h3 class="text-h5 text-weight-bold q-mb-md">Hair Styling</h3>
              <p class="text-grey-4">From classic cuts to modern styling, our experts ensure you leave looking your best.</p>
            </q-card-section>
          </q-card>
        </div>

        <!-- Service Card 2 -->
        <div class="col-12 col-sm-6 col-md-4">
          <q-card class="bg-black text-white service-card my-card flat bordered border-dark">
            <q-card-section class="text-center q-pa-xl">
              <q-icon name="face" color="primary" size="4rem" class="q-mb-md" />
              <h3 class="text-h5 text-weight-bold q-mb-md">Beauty Treatments</h3>
              <p class="text-grey-4">Rejuvenate your skin and glow with our specialized beauty therapies for men and women.</p>
            </q-card-section>
          </q-card>
        </div>

        <!-- Service Card 3 -->
        <div class="col-12 col-sm-6 col-md-4">
          <q-card class="bg-black text-white service-card my-card flat bordered border-dark">
             <q-card-section class="text-center q-pa-xl">
              <q-icon name="spa" color="primary" size="4rem" class="q-mb-md" />
              <h3 class="text-h5 text-weight-bold q-mb-md">Spa & Relaxation</h3>
              <p class="text-grey-4">Unwind and relax in our luxurious spa environment tailored for your absolute comfort.</p>
            </q-card-section>
          </q-card>
        </div>
      </div>
      
      <div class="text-center q-pb-xl">
        <q-btn outline color="primary" label="View All Services" to="/services" no-caps rounded class="q-px-xl q-py-sm text-weight-bold text-subtitle1" />
      </div>
    </div>

    <!-- Customer Reviews Section -->
    <div class="q-py-xl q-px-md bg-black">
      <div class="text-center q-mb-xl q-pt-md">
        <h2 class="text-h4 text-weight-bolder text-white q-mb-sm">What Our Clients Say</h2>
        <div class="divider bg-primary mx-auto q-mb-md"></div>
        <p class="text-grey-5 text-subtitle1">Real reviews from our amazing customers on Google Maps.</p>
      </div>

      <div class="row q-col-gutter-xl justify-center q-px-sm q-pb-xl" style="max-width: 1200px; margin: 0 auto;">
        <!-- Review Card 1 -->
        <div class="col-12 col-md-4">
          <q-card class="bg-dark text-white review-card flat bordered border-dark q-pa-lg h-100">
            <q-card-section>
              <div class="row items-center q-mb-md">
                <q-avatar color="primary" text-color="white" class="text-weight-bold q-mr-md">AK</q-avatar>
                <div>
                  <div class="text-h6 text-weight-bold">Akalanka Kudagama</div>
                  <div class="text-warning">
                    <q-icon name="star" size="xs" v-for="i in 5" :key="i" />
                  </div>
                </div>
              </div>
              <p class="text-grey-4 text-body1" style="font-style: italic; line-height: 1.6;">
                "I would say that this is the best and most professional salon in Rambukkana town for men. understands customer needs and gives a professional service. Clean and well maintained."
              </p>
            </q-card-section>
          </q-card>
        </div>

        <!-- Review Card 2 -->
        <div class="col-12 col-md-4">
          <q-card class="bg-dark text-white review-card flat bordered border-dark q-pa-lg h-100">
            <q-card-section>
              <div class="row items-center q-mb-md">
                <q-avatar color="primary" text-color="white" class="text-weight-bold q-mr-md">DP</q-avatar>
                <div>
                  <div class="text-h6 text-weight-bold">Dhanushka Perumbuli</div>
                  <div class="text-warning">
                    <q-icon name="star" size="xs" v-for="i in 5" :key="i" />
                  </div>
                </div>
              </div>
              <p class="text-grey-4 text-body1" style="font-style: italic; line-height: 1.6;">
                "Trending barber shop in the town area. Well maintained, clean place. Quality service with fare fees... Better to make an appointment before you visit and you can avoid the queue. Having ladies salon section too."
              </p>
            </q-card-section>
          </q-card>
        </div>

        <!-- Review Card 3 -->
        <div class="col-12 col-md-4">
          <q-card class="bg-dark text-white review-card flat bordered border-dark q-pa-lg h-100">
            <q-card-section>
              <div class="row items-center q-mb-md">
                <q-avatar color="primary" text-color="white" class="text-weight-bold q-mr-md">AP</q-avatar>
                <div>
                  <div class="text-h6 text-weight-bold">Anuradha Piyadasa</div>
                  <div class="text-warning">
                    <q-icon name="star" size="xs" v-for="i in 5" :key="i" />
                  </div>
                </div>
              </div>
              <p class="text-grey-4 text-body1" style="font-style: italic; line-height: 1.6;">
                "I went there for a beard trim. This place is well maintained. I love the vibe of this place. Their service is professional and prices are very reasonable. This place is suitable for everyone to get good professional service."
              </p>
            </q-card-section>
          </q-card>
        </div>
      </div>
      
      <div class="text-center q-pb-lg">
        <q-btn color="primary" label="Read More on Google" icon-right="open_in_new" type="a" href="https://maps.app.goo.gl/JRmdpjLKN4DHHfx76" target="_blank" no-caps rounded class="q-px-xl q-py-sm text-weight-bold text-subtitle1" />
      </div>
    </div>
  </q-page>
</template>

<script setup>
import { ref, inject } from 'vue'

const slide = ref('1')
const openBookingModal = inject('openBookingModal')
</script>

<style scoped>
.divider {
  width: 60px;
  height: 3px;
  margin: 0 auto;
}

.service-card {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  border: 1px solid #222;
  border-radius: 12px;
  height: 100%;
}

.review-card {
  transition: transform 0.3s ease, border-color 0.3s ease;
  border-radius: 12px;
}

.review-card:hover {
  transform: translateY(-5px);
  border-color: var(--q-primary);
}

.h-100 {
  height: 100%;
}

.border-dark {
  border: 1px solid #222;
}

.service-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 15px 30px rgba(255, 87, 34, 0.15);
  border-color: var(--q-primary);
}

.bg-dark-page {
  background-color: #050505;
}

/* Typography Responsiveness */
.responsive-title {
  font-size: 3.5rem;
  line-height: 1.2;
}

.responsive-subtitle {
  font-size: 1.5rem;
}

@media (max-width: 600px) {
  .responsive-title {
    font-size: 2.2rem;
    margin-top: 20px;
  }
  .responsive-subtitle {
    font-size: 1.1rem;
    margin-bottom: 20px !important;
  }
  .custom-carousel {
    height: 70vh !important;
  }
  .q-btn {
    font-size: 1rem !important;
  }
  .q-pa-xl {
    padding: 24px;
  }
}

/* Animations */
@keyframes slideInBottom {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.slide-in-bottom {
  animation: slideInBottom 0.8s ease forwards;
  opacity: 0;
}

.delay-1 {
  animation-delay: 0.2s;
}

.delay-2 {
  animation-delay: 0.4s;
}
</style>
