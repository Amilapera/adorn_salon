<template>
  <q-layout view="hHh lpR lff" class="bg-dark text-white">
    <q-header elevated class="bg-black text-white q-py-xs border-bottom">
      <q-toolbar class="q-px-md q-px-md-lg">
        <!-- Logo Text -->
        <q-toolbar-title class="text-weight-bolder text-h5 text-md-h4 row items-center" style="letter-spacing: 2px;">
          <span class="text-primary">ADORN</span>
          <span class="text-white q-ml-sm" style="font-weight: 300;">SALON</span>
        </q-toolbar-title>

        <q-space />

        <!-- Navigation Links (Desktop) -->
        <div class="gt-sm q-gutter-x-lg row items-center">
          <q-btn flat no-caps label="Home" to="/" class="text-subtitle1 text-weight-medium nav-btn" />
          <q-btn flat no-caps label="Services" to="/services" class="text-subtitle1 text-weight-medium nav-btn" />
          <q-btn flat no-caps label="Gallery" to="/gallery" class="text-subtitle1 text-weight-medium nav-btn" />
          <q-btn flat no-caps label="Contact" to="/contact" class="text-subtitle1 text-weight-medium nav-btn" />
          
          <!-- Book Appointment Button -->
          <q-btn 
            color="primary" 
            text-color="white" 
            label="Book Now" 
            no-caps 
            rounded 
            unelevated
            @click="bookingModalOpen = true"
            class="q-px-lg q-ml-md text-weight-bold"
            style="font-size: 1rem; padding-top: 8px; padding-bottom: 8px;"
          />
        </div>

        <!-- Mobile Menu Button -->
        <q-btn flat dense round icon="menu" aria-label="Menu" class="lt-md q-ml-sm" size="lg" @click="toggleRightDrawer" />
      </q-toolbar>
    </q-header>

    <!-- Mobile Navigation Drawer -->
    <q-drawer v-model="rightDrawerOpen" side="right" overlay behavior="mobile" class="bg-black text-white">
      <div class="q-pa-md row justify-between items-center border-bottom q-mb-md">
        <div class="text-h5 text-weight-bold">Menu</div>
        <q-btn flat dense round icon="close" @click="toggleRightDrawer" />
      </div>
      <q-list class="q-px-sm">
        <q-item clickable v-ripple to="/">
          <q-item-section><q-item-label class="text-h6">Home</q-item-label></q-item-section>
        </q-item>
        <q-item clickable v-ripple to="/services"><q-item-section><q-item-label class="text-h6">Services</q-item-label></q-item-section></q-item>
        <q-item clickable v-ripple to="/gallery"><q-item-section><q-item-label class="text-h6">Gallery</q-item-label></q-item-section></q-item>
        <q-item clickable v-ripple to="/contact"><q-item-section><q-item-label class="text-h6">Contact</q-item-label></q-item-section></q-item>
        <q-item class="q-mt-xl">
          <q-btn color="primary" text-color="white" label="Book Now" @click="bookingModalOpen = true" no-caps rounded unelevated class="full-width text-weight-bold" size="md" />
        </q-item>
      </q-list>
    </q-drawer>

    <q-page-container>
      <router-view />
    </q-page-container>
    
    <!-- Modern Footer -->
    <q-footer class="bg-black text-white border-top q-pt-xl q-pb-md" style="position: relative;">
      <div class="q-px-md q-px-md-xl q-pb-lg">
        <div class="row q-col-gutter-xl justify-between">
          
          <!-- Column 1: Brand & Bio -->
          <div class="col-12 col-md-4 footer-col">
            <div class="text-h4 text-weight-bolder q-mb-md" style="letter-spacing: 2px;">
              <span class="text-primary">ADORN</span> <span class="text-white" style="font-weight: 300;">SALON</span>
            </div>
            <p class="text-grey-5" style="line-height: 1.6; max-width: 320px;">
              Premium unisex salon in Sri Lanka. Experience the best in hair, beauty, and grooming care with high-quality local and international products.
            </p>
          </div>

          <!-- Column 2: Quick Links -->
          <div class="col-12 col-md-3 footer-col">
            <div class="text-h6 text-weight-bold q-mb-lg text-white">Quick Links</div>
            <div class="column q-gutter-y-md link-column">
              <router-link to="/" class="footer-link">Home</router-link>
              <router-link to="/services" class="footer-link">Our Services</router-link>
              <router-link to="/gallery" class="footer-link">Gallery</router-link>
              <router-link to="/contact" class="footer-link">Contact Us</router-link>
            </div>
          </div>

          <!-- Column 3: Contact & Social -->
          <div class="col-12 col-md-4 footer-col">
            <div class="text-h6 text-weight-bold q-mb-lg text-white">Visit & Contact Us</div>
            <a href="https://maps.app.goo.gl/JRmdpjLKN4DHHfx76" target="_blank" class="text-grey-4 row items-center q-mb-md contact-item text-decoration-none hover-primary">
              <q-avatar color="dark" text-color="primary" icon="location_on" size="md" class="q-mr-md" />
              <span>Rambukkana, Sri Lanka</span>
            </a>
            <div class="row items-center q-mb-xl contact-item">
              <q-avatar color="dark" text-color="primary" icon="phone" size="md" class="q-mr-md" />
              <span class="text-grey-4">+94 78 308 2523</span>
            </div>
            
            <div class="text-subtitle1 text-weight-bold q-mb-sm text-white">Follow Us</div>
            <div class="row social-icons">
              <q-btn 
                flat 
                round 
                color="primary" 
                icon="facebook" 
                type="a" 
                href="https://www.facebook.com/adornmanoj" 
                target="_blank"
                class="bg-dark q-mr-sm"
              />
              <q-btn 
                flat 
                round 
                color="primary" 
                icon="mdi-instagram" 
                type="a" 
                href="https://www.instagram.com/adornbarber/" 
                target="_blank"
                class="bg-dark"
              />
            </div>
          </div>

        </div>
      </div>
      
      <!-- Copyright Bar -->
      <div class="text-center text-grey-6 q-pt-md border-top q-px-md" style="font-size: 0.9rem;">
        &copy; {{ new Date().getFullYear() }} Adorn Salon. Hair & Beauty Unisex. All rights reserved.
      </div>
    </q-footer>

    <!-- Booking Modal -->
    <q-dialog v-model="bookingModalOpen" transition-show="scale" transition-hide="scale">
      <q-card class="bg-dark text-white" style="width: 500px; max-width: 90vw; border-radius: 12px; border: 1px solid #333;">
        <q-card-section class="row items-center q-pb-none border-bottom">
          <div class="text-h5 text-weight-bold q-py-sm">Book an Appointment</div>
          <q-space />
          <q-btn icon="close" flat round dense v-close-popup />
        </q-card-section>

        <q-card-section class="q-pt-md">
          <q-form @submit="onBookSubmit" class="q-gutter-md">
            <q-input dark outlined v-model="bookData.name" label="Full Name" color="primary" label-color="grey-5" bg-color="black" :rules="[val => !!val || 'Name is required']">
              <template v-slot:prepend><q-icon name="person" color="primary" /></template>
            </q-input>
            
            <q-input dark outlined v-model="bookData.phone" label="Phone Number" type="tel" color="primary" label-color="grey-5" bg-color="black" :rules="[val => !!val || 'Phone is required']">
              <template v-slot:prepend><q-icon name="phone" color="primary" /></template>
            </q-input>
            
            <q-select dark outlined v-model="bookData.service" :options="serviceOptions" label="Select Service" color="primary" label-color="grey-5" bg-color="black" dropdown-icon="expand_more" :rules="[val => !!val || 'Service is required']">
              <template v-slot:prepend><q-icon name="content_cut" color="primary" /></template>
            </q-select>

            <q-input dark outlined v-model="bookData.date" label="Preferred Date" color="primary" label-color="grey-5" bg-color="black" readonly>
              <template v-slot:append>
                <q-icon name="event" class="cursor-pointer" color="primary">
                  <q-popup-proxy cover transition-show="scale" transition-hide="scale">
                    <q-date v-model="bookData.date" color="primary" class="bg-dark text-white" mask="YYYY-MM-DD">
                      <div class="row items-center justify-end">
                        <q-btn v-close-popup label="Close" color="primary" flat />
                      </div>
                    </q-date>
                  </q-popup-proxy>
                </q-icon>
              </template>
            </q-input>

            <!-- Time Slots -->
            <div v-if="bookData.date" class="q-mt-md">
              <div class="text-subtitle2 text-grey-4 q-mb-sm">Select Time Slot</div>
              <div class="row q-col-gutter-sm">
                <div class="col-4 col-sm-3" v-for="slot in availableTimeSlots" :key="slot.time">
                  <q-btn 
                    :outline="bookData.time !== slot.time"
                    :color="slot.available ? (bookData.time === slot.time ? 'primary' : 'white') : 'negative'"
                    :disable="!slot.available"
                    :label="slot.time"
                    @click="bookData.time = slot.time"
                    class="full-width"
                    size="sm"
                    no-caps
                  >
                    <q-tooltip v-if="!slot.available" class="bg-negative">Unavailable</q-tooltip>
                  </q-btn>
                </div>
              </div>
              <div v-if="!bookData.time" class="text-negative text-caption q-mt-sm">Please select a time slot.</div>
            </div>
            <div v-else class="text-subtitle2 text-grey-5 q-mt-md q-mb-md">
              Please select a date to view available time slots.
            </div>

            <div class="text-center q-mt-lg q-pt-md">
              <q-btn type="submit" color="primary" label="Confirm Booking" class="full-width text-weight-bold" size="lg" rounded no-caps />
            </div>
          </q-form>
        </q-card-section>
      </q-card>
    </q-dialog>

  </q-layout>
</template>

<script setup>
import { ref, reactive, computed, watch, provide } from 'vue'

const rightDrawerOpen = ref(false)
const bookingModalOpen = ref(false)

provide('openBookingModal', () => {
  bookingModalOpen.value = true
})

function toggleRightDrawer() {
  rightDrawerOpen.value = !rightDrawerOpen.value
}

const bookData = reactive({
  name: '',
  phone: '',
  service: null,
  date: '',
  time: ''
})

const serviceOptions = [
  'Hair Cut & Styling',
  'Beard Trim & Grooming',
  'Hair Coloring',
  'Facial & Beauty Therapy',
  'Spa & Relaxation',
  'Other'
]

// Mock bookings database to simulate slots
// Max capacity is 2 per slot because 2 staff members are working
const mockBookings = reactive({})

// Seed random bookings when the date changes to avoid side-effects in computed properties
watch(() => bookData.date, (newDate) => {
  if (newDate && !mockBookings[newDate]) {
    mockBookings[newDate] = {}
    const startHour = 9
    const endHour = 21
    for (let i = startHour; i <= endHour; i++) {
      const timeStr = `${i > 12 ? i - 12 : i}:00 ${i >= 12 ? 'PM' : 'AM'}`
      const rand = Math.random()
      if (rand < 0.2) {
        mockBookings[newDate][timeStr] = 2
      } else if (rand < 0.5) {
        mockBookings[newDate][timeStr] = 1
      } else {
        mockBookings[newDate][timeStr] = 0
      }
    }
  }
})

// Generate time slots between 9am and 10pm
const availableTimeSlots = computed(() => {
  if (!bookData.date) return []
  
  const slots = []
  const startHour = 9
  const endHour = 21 // Last slot starts at 9:00 PM, ends at 10:00 PM
  
  const dateBookings = mockBookings[bookData.date] || {}

  for (let i = startHour; i <= endHour; i++) {
    const timeStr = `${i > 12 ? i - 12 : i}:00 ${i >= 12 ? 'PM' : 'AM'}`
    const bookedCount = dateBookings[timeStr] || 0
    slots.push({
      time: timeStr,
      available: bookedCount < 2, // 2 staff members = max 2 bookings per slot
      spotsLeft: 2 - bookedCount
    })
  }

  return slots
})

function onBookSubmit() {
  if (!bookData.time) {
    alert('Please select a time slot.')
    return
  }
  
  // Register the booking in our mock database
  if (!mockBookings[bookData.date]) {
    mockBookings[bookData.date] = {}
  }
  mockBookings[bookData.date][bookData.time] = (mockBookings[bookData.date][bookData.time] || 0) + 1

  alert('Thank you ' + bookData.name + '! Your booking request has been received. We will contact you to confirm the exact time.')
  bookingModalOpen.value = false
  // Reset
  bookData.name = ''
  bookData.phone = ''
  bookData.service = null
  bookData.date = ''
  bookData.time = ''
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;800&display=swap');

.q-layout {
  font-family: 'Outfit', sans-serif;
}

.nav-btn {
  transition: all 0.3s ease;
}
.nav-btn:hover {
  color: var(--q-primary) !important;
}

.border-top {
  border-top: 1px solid #1a1a1a;
}

.border-bottom {
  border-bottom: 1px solid #1a1a1a;
}

.footer-link {
  color: #9e9e9e;
  text-decoration: none;
  transition: color 0.3s ease;
  font-size: 1.05rem;
  display: block; /* Ensures links stack correctly if inside a normal div */
}

.footer-link:hover {
  color: var(--q-primary);
  transform: translateX(5px);
}

/* Mobile Responsiveness */
@media (max-width: 1023px) {
  .footer-col {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    margin-bottom: 2rem;
  }
  .footer-col p {
    margin: 0 auto;
  }
  .contact-item {
    justify-content: center;
    width: 100%;
  }
  .social-icons {
    justify-content: center;
    width: 100%;
  }
  .link-column {
    align-items: center;
  }
  .footer-link:hover {
    transform: translateX(0);
  }
}
</style>
