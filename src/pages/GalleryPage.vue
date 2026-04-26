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
        <div v-if="loading" class="text-center full-width q-py-xl">
          <q-spinner color="primary" size="3em" />
        </div>
        <div v-else-if="images.length === 0" class="text-center full-width text-grey q-py-xl">
          No images uploaded yet.
        </div>
        <!-- Loop through images and display them in a masonry-style grid -->
        <div v-else v-for="(img, index) in images" :key="index" class="gallery-item" @click="openImage(index)">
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
import { ref, onMounted } from 'vue'
import { supabase } from 'src/boot/supabase'

const viewerOpen = ref(false)
const currentSlide = ref(0)
const loading = ref(true)
const images = ref([])

onMounted(async () => {
  const { data, error } = await supabase.storage.from('salon_gallery').list()
  
  if (error) {
    console.error('Error fetching gallery images', error)
  } else if (data) {
    images.value = data
      .filter(file => file.name !== '.emptyFolderPlaceholder')
      .map(file => ({
        src: supabase.storage.from('salon_gallery').getPublicUrl(file.name).data.publicUrl
      }))
  }
  
  loading.value = false
})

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
