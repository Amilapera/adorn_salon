<template>
  <q-page class="bg-dark text-white q-pb-xl">
    
    <!-- Hero Banner for Contact -->
    <div class="contact-hero flex flex-center text-center q-pa-md relative-position">
      <div class="absolute-full bg-black" style="opacity: 0.6;"></div>
      <div class="relative-position text-white" style="z-index: 1; max-width: 800px;">
        <h1 class="text-h3 text-md-h2 text-weight-bolder q-mb-md">Contact Us</h1>
        <p class="text-h6 text-weight-light text-grey-3">
          We'd love to hear from you. Book your appointment today!
        </p>
      </div>
    </div>

    <div class="q-px-md q-pt-xl q-pb-xl" style="max-width: 1200px; margin: 0 auto;">
      
      <div class="row q-col-gutter-xl q-pb-xl">
        
        <!-- Contact Information Details -->
        <div class="col-12 col-md-5">
          <q-card class="bg-black text-white flat bordered border-dark q-pa-lg h-100">
            <q-card-section>
              <h2 class="text-h4 text-weight-bold q-mb-xl">Get in Touch</h2>
              
              <div class="row items-center q-mb-lg">
                <q-avatar color="dark" text-color="primary" icon="location_on" size="xl" class="q-mr-md" />
                <div>
                  <div class="text-h6 text-weight-bold">Location</div>
                  <a href="https://maps.app.goo.gl/JRmdpjLKN4DHHfx76" target="_blank" class="text-grey-4 text-subtitle1 text-decoration-none hover-primary">Rambukkana, Sri Lanka</a>
                </div>
              </div>

              <div class="row items-center q-mb-lg">
                <q-avatar color="dark" text-color="primary" icon="phone" size="xl" class="q-mr-md" />
                <div>
                  <div class="text-h6 text-weight-bold">Phone Number</div>
                  <div class="text-grey-4 text-subtitle1">+94 78 308 2523</div>
                </div>
              </div>

              <div class="row items-center q-mb-xl">
                <q-avatar color="dark" text-color="primary" icon="schedule" size="xl" class="q-mr-md" />
                <div>
                  <div class="text-h6 text-weight-bold">Business Hours</div>
                  <div class="text-grey-4 text-subtitle1">Open Daily</div>
                </div>
              </div>

              <h3 class="text-h6 text-weight-bold q-mb-md">Follow Our Work</h3>
              <div class="row q-gutter-sm">
                <q-btn 
                  round 
                  color="primary" 
                  icon="facebook" 
                  type="a" 
                  href="https://www.facebook.com/adornmanoj" 
                  target="_blank"
                  class="bg-dark text-white"
                  unelevated
                />
                <q-btn 
                  round 
                  color="primary" 
                  icon="mdi-instagram" 
                  type="a" 
                  href="https://www.instagram.com/adornbarber/" 
                  target="_blank"
                  class="bg-dark text-white"
                  unelevated
                />
              </div>

            </q-card-section>
          </q-card>
        </div>

        <!-- Contact Form -->
        <div class="col-12 col-md-7">
          <q-card class="bg-black text-white flat bordered border-dark q-pa-lg h-100">
            <q-card-section>
              <h2 class="text-h4 text-weight-bold q-mb-lg">Send a Message</h2>
              
              <q-form @submit="onSubmit">
                <div class="row q-col-gutter-md q-mb-md">
                  <div class="col-12 col-sm-4">
                    <q-input 
                      dark 
                      outlined 
                      v-model="formData.name" 
                      label="Your Name *" 
                      color="primary"
                      lazy-rules
                      :rules="[val => val && val.length > 0 || 'Please type your name']"
                    />
                  </div>
                  <div class="col-12 col-sm-4">
                    <q-input 
                      dark 
                      outlined 
                      v-model="formData.email" 
                      label="Email Address" 
                      type="email"
                      color="primary"
                      lazy-rules
                      :rules="[val => (val || formData.phone) ? (!val || /.+@.+\..+/.test(val) ? true : 'Enter a valid email') : 'Email or Phone is required']"
                    />
                  </div>
                  <div class="col-12 col-sm-4">
                    <q-input 
                      dark 
                      outlined 
                      v-model="formData.phone" 
                      label="Phone Number" 
                      color="primary"
                      lazy-rules
                      :rules="[val => (val || formData.email) ? true : 'Phone or Email is required']"
                    />
                  </div>
                </div>
                
                <q-select 
                  dark 
                  outlined 
                  v-model="formData.service" 
                  :options="serviceOptions" 
                  label="Select Service Interested In" 
                  color="primary"
                  class="q-mb-md"
                />

                <q-input 
                  dark 
                  outlined 
                  v-model="formData.message" 
                  type="textarea" 
                  label="Your Message or Request" 
                  color="primary"
                  rows="5"
                />

                <div class="q-pt-md">
                  <q-btn 
                    label="Send Request" 
                    type="submit" 
                    color="primary" 
                    size="lg"
                    no-caps 
                    rounded
                    class="full-width text-weight-bold" 
                  />
                </div>
              </q-form>

            </q-card-section>
          </q-card>
        </div>

      </div>
    </div>
  </q-page>
</template>

<script setup>
import { reactive } from 'vue'
import { supabase } from 'src/boot/supabase'
import { useQuasar } from 'quasar'

const $q = useQuasar()

const formData = reactive({
  name: '',
  email: '',
  phone: '',
  service: null,
  message: ''
})

const serviceOptions = [
  'Hair Cut & Styling',
  'Beard Trim & Grooming',
  'Hair Coloring',
  'Facial & Beauty Therapy',
  'Spa & Relaxation',
  'Other'
]

async function onSubmit() {
  $q.loading.show()
  
  const { error } = await supabase
    .from('contacts')
    .insert([
      { 
        name: formData.name,
        email: formData.email,
        phone: formData.phone,
        service: formData.service,
        message: formData.message
      }
    ])

  $q.loading.hide()

  if (error) {
    $q.notify({ type: 'negative', message: 'Error sending message: ' + error.message })
    return
  }

  $q.notify({ type: 'positive', message: 'Thank you! Your request has been received. We will call you shortly.' })
  
  // Reset form
  formData.name = ''
  formData.email = ''
  formData.phone = ''
  formData.service = null
  formData.message = ''
}
</script>

<style scoped>
.contact-hero {
  height: 40vh;
  min-height: 300px;
  background-image: url('/images/salon_products.png');
  background-size: cover;
  background-position: center;
}

.divider {
  width: 60px;
  height: 3px;
  margin: 0 auto;
}

.border-dark {
  border: 1px solid #222;
  border-radius: 12px;
}

.h-100 {
  height: 100%;
}

/* Custom styling for inputs to make them look more premium */
:deep(.q-field--outlined .q-field__control:before) {
  border-color: #333;
}
:deep(.q-field--outlined .q-field__control:hover:before) {
  border-color: #555;
}

.hover-primary {
  transition: color 0.3s;
}
.hover-primary:hover {
  color: var(--q-primary) !important;
}

@media (max-width: 599px) {
  .contact-hero {
    height: 30vh;
  }
}
</style>
