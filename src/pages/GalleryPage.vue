<template>
  <q-page class="bg-dark text-white q-pb-xl">
    
    <!-- Hero Banner for Gallery -->
    <div class="gallery-hero flex flex-center text-center q-pa-md relative-position">
      <div class="absolute-full bg-black" style="opacity: 0.6;"></div>
      <div class="relative-position text-white" style="z-index: 1; max-width: 800px;">
        <h1 class="text-h3 text-md-h2 text-weight-bolder q-mb-md">Our Gallery</h1>
        <p class="text-h6 text-weight-light text-grey-3">
          Take a look inside Adorn Salon and see our expert styling in action.
        </p>
      </div>
    </div>

    <div class="q-px-md q-py-xl" style="max-width: 1400px; margin: 0 auto;">

      <!-- Gallery Grid -->
      <div class="gallery-container q-pb-xl">
        <!-- Loop through images and display them in a masonry-style grid -->
        <div v-for="(img, index) in images" :key="index" class="gallery-item" @click="openImage(index)">
          <q-img
            :src="img.src"
            :alt="'Adorn Salon Gallery Image ' + (index + 1)"
            class="gallery-image rounded-borders cursor-pointer"
            loading="lazy"
            spinner-color="primary"
          >
            <!-- Hover Overlay -->
            <div class="absolute-full flex flex-center hover-overlay">
              <q-icon name="zoom_in" size="3rem" color="white" />
            </div>
          </q-img>
        </div>
      </div>

    </div>

    <!-- Image Viewer Modal (Fullscreen Carousel) -->
    <q-dialog v-model="viewerOpen" maximized transition-show="fade" transition-hide="fade" class="bg-black">
      <q-carousel
        v-model="currentSlide"
        animated
        arrows
        navigation
        swipeable
        control-color="white"
        class="bg-black full-height full-width"
      >
        <q-carousel-slide 
          v-for="(img, index) in images" 
          :key="'slide-' + index" 
          :name="index" 
          class="column flex-center p-0"
        >
          <img :src="img.src" style="max-width: 100vw; max-height: 100vh; object-fit: contain;" />
        </q-carousel-slide>
        
        <!-- Close button for the viewer -->
        <template v-slot:control>
          <q-carousel-control position="top-right" :offset="[18, 18]">
            <q-btn round dense color="dark" text-color="white" icon="close" @click="viewerOpen = false" size="lg" />
          </q-carousel-control>
        </template>
      </q-carousel>
    </q-dialog>

  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const viewerOpen = ref(false)
const currentSlide = ref(0)

// Combine the direct Google Maps images and the local ones we generated
const images = [
  { src: 'https://lh3.googleusercontent.com/gps-cs-s/APNQkAG-UZvRDqp3hqgoLrQSaGfar2gaYkQx5_mpR_ECDJwQIxxf-ehZy2iLjKKzcJStP75tULGO-52e-Mkb_00FoVYLCY7VFusstfRUS-n-J9Izfgrg4Y2i5QVE-bgr9XgNtJskbBx4=s0' },
  { src: 'https://lh3.googleusercontent.com/gps-cs-s/APNQkAENXNMWhbYaXczIGyRxI8CokCdXjNr_4bgkO4uDlvAoNEEnR0O5ngcbXIj7n_02xG4ecBadizkuSLh3oHCRpR7s4VtepCY42W04HX8aZclcZpQ-8Hev_b1RTnXwO4mirIUBpseu=s0' },
  { src: 'https://lh3.googleusercontent.com/gps-cs-s/APNQkAE6Z3-YA_Wpyc2su45riXT7oHIqju8fXFaA_iM86hTcHoCsjXFwxATqezKNsZ07RGk9wmiVi1hOOeezhGF4wnIDIc5suDtTDTKbLNoRHQUMxiH5y9uspEMjyZSA_QhXWYnKP45d=s2048' },
  { src: 'https://lh3.googleusercontent.com/gps-cs-s/APNQkAEHan508EEYcg9MA8sLkbT8G2OtxgA-MSXUj-ZLLtSLh3vhp2nMOPC-Q6D8AfpkJ1oyvHhZ10ak3Xu-RowlAFVLxkS1Md8zSygtMnwEGKKIVADeEupbRnmMXZnbYOIPeg-iMJl2OG6Rx_FY=s0' },
  { src: 'https://lh3.googleusercontent.com/gps-cs-s/APNQkAG46xWZMgv6pf_RscIygiQOp-0Dly534VzUTiVJTXsgKME8lslCOG-WQCGcnYzu9pOaoZouWCIAfXq8u8_icFSKqJKAVhZ3GRPnpLEuuFYo6I_A-PhmMmAaD4YVvpg7gEeGwNRk=s0' },
  { src: 'https://lh3.googleusercontent.com/gps-cs-s/APNQkAHLDyck8EAkz9Aw9gOZOjGLSEJpZkErls7JOzpSAccfCDipVyNrjNEfcR2UKDen1usj9WnWM0c1D3vQqtkvxh_Z6KewArzqv43Dd23LT_4atj14jbRTFE_bqXZnZdGVWD_mdhEd4w=s0' },
  { src: 'https://lh3.googleusercontent.com/gps-cs-s/APNQkAHSKfRrqmWwzC-qamtUMs9yo50sV_pKIDoYIEwibaEc4qxb1nqnm9uSHHCWXs5D2CndCviGGjYFaEDZyuCCpxYsMkUFW5M4P7th60vgUpY2XlpQUnBfrJOa0TDOrXHbxQ4hOKaq=s0' },
  { src: 'https://lh3.googleusercontent.com/gps-cs-s/APNQkAEjxhB9zi_nCpuH_T76l4v-vFMEKrj3WOs4ujZU7Eqc7G6Ho8r2usK43yG8llv8qzcLh7bZ5sJIUOLGlW559aOcCrAgK063ZXC5DKPp_f5Z0p8o7E4ncctkm6GAHrvPvnFj2Bc7WA=s0' },
  { src: 'https://lh3.googleusercontent.com/gps-cs-s/APNQkAGcy5nqkowEEB-JfFmsS7-sRxk_8GBiAGoavc1AsqNuCp15JeLlzq6fVfAZqPNHcfHjoSs3vrXUoS9WW53ZvMbXilJcQ93_k6B2Co3CWEHgFsMP5UpETLJ-1QRw5bGRH1N1Cr29=s2048' },
  { src: '/images/1.jpg' },
  { src: '/images/2.jpg' },
  { src: '/images/3.jpg' },
  { src: '/images/4.jpg' },
  { src: '/images/5.jpg' },
  { src: '/images/6.jpg' },
  { src: '/images/7.jpg' },
  { src: '/images/8.jpg' },
  { src: '/images/9.jpg' },
  { src: '/images/10.jpg' }
].sort(() => Math.random() - 0.5)

function openImage(index) {
  currentSlide.value = index
  viewerOpen.value = true
}
</script>

<style scoped>
.gallery-hero {
  height: 40vh;
  min-height: 300px;
  background-image: url('/images/mens_salon_interior.png');
  background-size: cover;
  background-position: center;
}

.divider {
  width: 60px;
  height: 3px;
  margin: 0 auto;
}

/* CSS Grid for a Masonry-like layout */
.gallery-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  grid-auto-rows: 250px;
  gap: 1.5rem;
}

.gallery-item {
  width: 100%;
  height: 100%;
  overflow: hidden;
  border-radius: 8px;
  transition: transform 0.3s ease;
}

.gallery-item:hover {
  transform: scale(1.02);
  z-index: 10;
  box-shadow: 0 10px 30px rgba(255, 87, 34, 0.2);
}

.gallery-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* Transparent black overlay that appears on hover with the zoom icon */
.hover-overlay {
  background: rgba(0, 0, 0, 0.6) !important;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.gallery-item:hover .hover-overlay {
  opacity: 1;
}

/* Make some images span multiple rows for a masonry effect */
.gallery-item:nth-child(1),
.gallery-item:nth-child(4),
.gallery-item:nth-child(8) {
  grid-row: span 2;
}

@media (max-width: 600px) {
  .gallery-hero {
    height: 30vh;
  }
  .gallery-container {
    grid-template-columns: 1fr;
    grid-auto-rows: auto;
  }
  .gallery-item {
    height: 300px;
    grid-row: span 1 !important;
  }
}
</style>
