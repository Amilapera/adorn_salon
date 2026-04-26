<template>
  <q-layout view="hHh Lpr fFf" class="bg-dark text-white">
    <!-- Header for Mobile / Login -->
    <q-header elevated class="bg-black border-bottom" v-if="!isLoggedIn || $q.screen.lt.md">
      <q-toolbar class="q-px-md">
        <q-btn v-if="isLoggedIn" flat dense round icon="menu" aria-label="Menu" @click="toggleDrawer" color="primary" />
        <q-toolbar-title class="text-weight-bolder" style="letter-spacing: 1px;">
          <span class="text-primary">ADORN</span> <span class="text-white" style="font-weight: 300;">ADMIN</span>
        </q-toolbar-title>
        <q-btn flat no-caps icon="home" label="Site" to="/" class="text-grey-4 hover-primary q-ml-sm" v-if="!isLoggedIn" />
      </q-toolbar>
    </q-header>

    <!-- Sidebar Drawer -->
    <q-drawer
      v-if="isLoggedIn"
      v-model="drawer"
      show-if-above
      :width="260"
      class="bg-black border-right flex column"
    >
      <div class="q-pa-md text-center q-pt-xl q-pb-lg">
        <q-icon name="content_cut" size="3rem" color="primary" />
        <div class="text-h6 text-weight-bold q-mt-sm" style="letter-spacing: 2px;">
          <span class="text-primary">ADORN</span> <span class="text-white" style="font-weight: 300;">ADMIN</span>
        </div>
        <div class="text-caption text-grey-6 q-mt-xs">Control Panel</div>
      </div>
      
      <q-list padding class="text-grey-4 q-px-sm" style="flex-grow: 1;">
        <q-item clickable v-ripple :active="tab === 'overview'" @click="tab = 'overview'" active-class="bg-dark text-primary rounded-borders" class="q-mb-xs rounded-borders">
          <q-item-section avatar><q-icon name="dashboard" /></q-item-section>
          <q-item-section class="text-weight-medium">Overview</q-item-section>
        </q-item>
        
        <q-item clickable v-ripple :active="tab === 'bookings'" @click="tab = 'bookings'" active-class="bg-dark text-primary rounded-borders" class="q-mb-xs rounded-borders">
          <q-item-section avatar><q-icon name="calendar_month" /></q-item-section>
          <q-item-section class="text-weight-medium">Bookings</q-item-section>
          <q-item-section side v-if="pendingBookingsCount > 0">
            <q-badge color="warning" text-color="black" :label="pendingBookingsCount" />
          </q-item-section>
        </q-item>
        
        <q-item clickable v-ripple :active="tab === 'contacts'" @click="tab = 'contacts'" active-class="bg-dark text-primary rounded-borders" class="q-mb-xs rounded-borders">
          <q-item-section avatar><q-icon name="mail" /></q-item-section>
          <q-item-section class="text-weight-medium">Messages</q-item-section>
          <q-item-section side v-if="unreadMessagesCount > 0">
            <q-badge color="negative" :label="unreadMessagesCount" />
          </q-item-section>
        </q-item>
        
        <q-item clickable v-ripple :active="tab === 'reviews'" @click="tab = 'reviews'" active-class="bg-dark text-primary rounded-borders" class="q-mb-xs rounded-borders">
          <q-item-section avatar><q-icon name="star" /></q-item-section>
          <q-item-section class="text-weight-medium">Reviews</q-item-section>
          <q-item-section side v-if="pendingReviewsCount > 0">
            <q-badge color="info" :label="pendingReviewsCount" />
          </q-item-section>
        </q-item>
        
        <q-item clickable v-ripple :active="tab === 'gallery'" @click="tab = 'gallery'" active-class="bg-dark text-primary rounded-borders" class="q-mb-xs rounded-borders">
          <q-item-section avatar><q-icon name="photo_library" /></q-item-section>
          <q-item-section class="text-weight-medium">Gallery</q-item-section>
        </q-item>
        
        <q-item clickable v-ripple :active="tab === 'staff'" @click="tab = 'staff'" active-class="bg-dark text-primary rounded-borders" class="q-mb-xs rounded-borders">
          <q-item-section avatar><q-icon name="people" /></q-item-section>
          <q-item-section class="text-weight-medium">Staff</q-item-section>
        </q-item>

        <q-separator dark class="q-my-md opacity-50" />
        
        <q-item clickable v-ripple :active="tab === 'settings'" @click="tab = 'settings'" active-class="bg-dark text-primary rounded-borders" class="q-mb-xs rounded-borders">
          <q-item-section avatar><q-icon name="settings" /></q-item-section>
          <q-item-section class="text-weight-medium">Settings</q-item-section>
        </q-item>
      </q-list>
      
      <div class="q-pa-md">
        <q-btn flat class="full-width text-grey-5 hover-negative" icon="logout" label="Logout" @click="logout" no-caps />
      </div>
    </q-drawer>

    <q-page-container>
      <!-- Login Page -->
      <q-page class="q-pa-md flex flex-center" v-if="!isLoggedIn">
        <q-card class="bg-black border-dark text-white" style="width: 400px; max-width: 90vw;">
          <q-card-section class="text-center q-pb-none q-pt-xl">
            <q-icon name="admin_panel_settings" size="4rem" color="primary" />
            <div class="text-h5 text-weight-bold q-mt-sm">Admin Access</div>
          </q-card-section>

          <q-card-section class="q-pb-xl">
            <q-form @submit="login" class="q-gutter-md">
              <q-input dark outlined v-model="email" type="email" label="Email" color="primary" label-color="grey-5" autofocus :rules="[val => !!val || 'Email is required']">
                <template v-slot:prepend><q-icon name="email" color="primary" /></template>
              </q-input>
              <q-input dark outlined v-model="password" type="password" label="Password" color="primary" label-color="grey-5" :rules="[val => !!val || 'Password is required']">
                <template v-slot:prepend><q-icon name="lock" color="primary" /></template>
              </q-input>
              
              <q-btn type="submit" color="primary" :label="isRegistering ? 'Register' : 'Login'" class="full-width text-weight-bold" size="lg" rounded :loading="authLoading" />
              
              <div class="text-center q-mt-md">
                <q-btn flat no-caps color="grey-5" size="sm" @click="isRegistering = !isRegistering">
                  {{ isRegistering ? 'Already have an account? Login' : 'First time? Register Admin' }}
                </q-btn>
              </div>
            </q-form>
          </q-card-section>
        </q-card>
      </q-page>

      <!-- Dashboard Pages -->
      <q-page class="q-pa-md q-pa-lg-xl bg-dark" v-else>
        <div style="max-width: 1200px; margin: 0 auto;">
          <div class="row justify-between items-center q-mb-xl">
            <div class="text-h4 text-weight-bold text-capitalize">{{ tab }}</div>
            <q-btn icon="refresh" label="Refresh" color="primary" outline @click="fetchData" rounded />
          </div>

          <q-tab-panels v-model="tab" animated class="bg-transparent text-white" transition-prev="fade" transition-next="fade">
            
            <!-- OVERVIEW TAB -->
            <q-tab-panel name="overview" class="q-pa-none">
              <div class="row q-col-gutter-lg q-mb-lg">
                <div class="col-12 col-sm-6 col-md-3">
                  <q-card class="bg-black border-dark text-white q-pa-lg flat h-100 stat-card">
                    <div class="row items-center justify-between">
                      <div>
                        <div class="text-grey-5 text-subtitle2 text-uppercase letter-spacing-1">Total Bookings</div>
                        <div class="text-h3 text-weight-bolder q-mt-sm">{{ bookings.length }}</div>
                      </div>
                      <q-icon name="event_available" size="xl" color="primary" opacity="0.8" />
                    </div>
                  </q-card>
                </div>
                <div class="col-12 col-sm-6 col-md-3">
                  <q-card class="bg-black border-dark text-white q-pa-lg flat h-100 stat-card">
                    <div class="row items-center justify-between">
                      <div>
                        <div class="text-grey-5 text-subtitle2 text-uppercase letter-spacing-1">Pending</div>
                        <div class="text-h3 text-weight-bolder q-mt-sm text-warning">{{ pendingBookingsCount }}</div>
                      </div>
                      <q-icon name="pending_actions" size="xl" color="warning" opacity="0.8" />
                    </div>
                  </q-card>
                </div>
                <div class="col-12 col-sm-6 col-md-3">
                  <q-card class="bg-black border-dark text-white q-pa-lg flat h-100 stat-card">
                    <div class="row items-center justify-between">
                      <div>
                        <div class="text-grey-5 text-subtitle2 text-uppercase letter-spacing-1">Messages</div>
                        <div class="text-h3 text-weight-bolder q-mt-sm text-negative">{{ unreadMessagesCount }}</div>
                      </div>
                      <q-icon name="mail" size="xl" color="negative" opacity="0.8" />
                    </div>
                  </q-card>
                </div>
                <div class="col-12 col-sm-6 col-md-3">
                  <q-card class="bg-black border-dark text-white q-pa-lg flat h-100 stat-card">
                    <div class="row items-center justify-between">
                      <div>
                        <div class="text-grey-5 text-subtitle2 text-uppercase letter-spacing-1">Reviews</div>
                        <div class="text-h3 text-weight-bolder q-mt-sm text-info">{{ pendingReviewsCount }}</div>
                      </div>
                      <q-icon name="star_rate" size="xl" color="info" opacity="0.8" />
                    </div>
                  </q-card>
                </div>
              </div>
            </q-tab-panel>

            <!-- BOOKINGS TAB -->
            <q-tab-panel name="bookings" class="q-pa-none">
              <q-tabs v-model="bookingSubTab" dense class="text-grey" active-color="primary" indicator-color="primary" align="left" narrow-indicator no-caps>
                <q-tab name="upcoming" label="Upcoming" />
                <q-tab name="history" label="History" />
              </q-tabs>

              <q-separator dark />

              <q-tab-panels v-model="bookingSubTab" animated class="bg-transparent">
                <q-tab-panel name="upcoming" class="q-pa-none">
                  <q-card class="bg-black border-dark q-mt-sm">
                    <div v-if="loading" class="q-pa-xl text-center"><q-spinner color="primary" size="3em" /></div>
                    <div v-else-if="upcomingBookings.length === 0" class="q-pa-xl text-center text-grey">No upcoming bookings found.</div>
                    <q-list v-else separator dark>
                      <q-item v-for="booking in upcomingBookings" :key="booking.id" class="q-py-md q-px-lg">
                        <q-item-section>
                          <q-item-label class="text-weight-bold text-h6">{{ booking.name }}</q-item-label>
                          <q-item-label caption class="text-grey-4 q-mt-xs">
                            <q-icon name="phone" size="xs" class="q-mr-xs" /> {{ booking.phone }}
                            <span v-if="booking.email" class="q-ml-md"><q-icon name="email" size="xs" class="q-mr-xs" /> {{ booking.email }}</span>
                          </q-item-label>
                          <q-item-label class="q-mt-sm">
                            <q-badge color="dark" text-color="white" class="q-pa-sm text-subtitle2">
                              <q-icon name="content_cut" class="q-mr-xs" /> {{ booking.service }}
                            </q-badge>
                            <q-badge color="dark" text-color="white" class="q-pa-sm text-subtitle2 q-ml-sm">
                              <q-icon name="face" class="q-mr-xs" /> {{ booking.stylist || 'Any Stylist' }}
                            </q-badge>
                            <q-badge color="dark" text-color="white" class="q-pa-sm text-subtitle2 q-ml-sm">
                              <q-icon name="event" class="q-mr-xs" /> {{ booking.date }} @ {{ booking.time }}
                            </q-badge>
                          </q-item-label>
                        </q-item-section>

                        <q-item-section side top>
                          <q-chip :color="booking.status === 'confirmed' ? 'positive' : (booking.status === 'cancelled' ? 'negative' : 'warning')" text-color="white" class="text-weight-bold text-uppercase q-mb-sm">
                            {{ booking.status }}
                          </q-chip>
                          <div class="row q-gutter-sm">
                            <q-btn color="secondary" outline icon="edit" size="sm" @click="openEditBooking(booking)" padding="xs sm">
                              <q-tooltip>Edit/Reschedule</q-tooltip>
                            </q-btn>
                            <q-btn v-if="booking.status !== 'confirmed'" color="primary" icon="check" size="sm" @click="approveBooking(booking.id)">
                              <q-tooltip>Confirm Booking</q-tooltip>
                            </q-btn>
                            <q-btn color="negative" outline icon="delete" size="sm" @click="deleteBooking(booking.id)" padding="xs sm">
                              <q-tooltip>Delete Booking</q-tooltip>
                            </q-btn>
                          </div>
                        </q-item-section>
                      </q-item>
                    </q-list>
                  </q-card>
                </q-tab-panel>

                <q-tab-panel name="history" class="q-pa-none">
                  <q-card class="bg-black border-dark q-mt-sm">
                    <div v-if="loading" class="q-pa-xl text-center"><q-spinner color="primary" size="3em" /></div>
                    <div v-else-if="pastBookings.length === 0" class="q-pa-xl text-center text-grey">No past bookings found.</div>
                    <q-list v-else separator dark>
                      <q-item v-for="booking in pastBookings" :key="booking.id" class="q-py-md q-px-lg opacity-80">
                        <q-item-section>
                          <q-item-label class="text-weight-bold text-h6">{{ booking.name }}</q-item-label>
                          <q-item-label caption class="text-grey-6 q-mt-xs">{{ booking.service }} | {{ booking.date }}</q-item-label>
                        </q-item-section>
                        <q-item-section side>
                          <q-btn color="negative" flat icon="delete" size="sm" @click="deleteBooking(booking.id)">
                            <q-tooltip>Delete Forever</q-tooltip>
                          </q-btn>
                        </q-item-section>
                      </q-item>
                    </q-list>
                  </q-card>
                </q-tab-panel>
              </q-tab-panels>
            </q-tab-panel>

            <!-- MESSAGES TAB -->
            <q-tab-panel name="contacts" class="q-pa-none">
              <q-card class="bg-black border-dark">
                <div v-if="loading" class="q-pa-xl text-center"><q-spinner color="primary" size="3em" /></div>
                <div v-else-if="contacts.length === 0" class="q-pa-xl text-center text-grey">No messages found.</div>
                <q-list v-else separator dark>
                  <q-item v-for="msg in contacts" :key="msg.id" class="q-py-md q-px-lg">
                    <q-item-section>
                      <q-item-label class="text-weight-bold text-h6">{{ msg.name }}</q-item-label>
                      <q-item-label caption class="text-grey-4 q-mt-xs">
                        <q-icon name="phone" size="xs" class="q-mr-xs" /> {{ msg.phone }}
                        <span v-if="msg.email" class="q-ml-md"><q-icon name="email" size="xs" class="q-mr-xs" /> {{ msg.email }}</span>
                      </q-item-label>
                      <q-item-label class="q-mt-sm text-grey-3" style="white-space: pre-line;">
                        {{ msg.message }}
                      </q-item-label>
                      <q-item-label caption class="q-mt-sm text-grey-6">Received on: {{ new Date(msg.created_at).toLocaleString() }}</q-item-label>
                    </q-item-section>

                    <q-item-section side top>
                      <q-btn 
                        color="primary" outline label="Reply" icon="reply" size="sm" type="a"
                        :href="`mailto:${msg.email}?subject=Re: Your Message to Adorn Salon`"
                        v-if="msg.email" class="q-mb-sm"
                      />
                      <q-chip :color="msg.status === 'read' ? 'positive' : 'negative'" text-color="white" size="sm" class="text-weight-bold text-uppercase cursor-pointer" @click="toggleMessageStatus(msg.id, msg.status)">
                        {{ msg.status }}
                      </q-chip>
                    </q-item-section>
                  </q-item>
                </q-list>
              </q-card>
            </q-tab-panel>

            <!-- REVIEWS TAB -->
            <q-tab-panel name="reviews" class="q-pa-none">
              <q-card class="bg-black border-dark">
                <div v-if="loading" class="q-pa-xl text-center"><q-spinner color="primary" size="3em" /></div>
                <div v-else-if="reviews.length === 0" class="q-pa-xl text-center text-grey">No reviews found.</div>
                <q-list v-else separator dark>
                  <q-item v-for="review in reviews" :key="review.id" class="q-py-md q-px-lg">
                    <q-item-section>
                      <q-item-label class="text-weight-bold text-h6">{{ review.name }}</q-item-label>
                      <q-item-label class="text-warning q-my-xs">
                        <q-icon name="star" size="xs" v-for="i in review.rating" :key="'admin-star-'+i" />
                      </q-item-label>
                      <q-item-label class="text-grey-4 text-body2 q-mt-sm" style="white-space: pre-line;">{{ review.comment }}</q-item-label>
                      <q-item-label caption class="q-mt-sm text-grey-6">{{ new Date(review.created_at).toLocaleString() }}</q-item-label>
                    </q-item-section>

                    <q-item-section side top>
                      <q-chip :color="review.status === 'approved' ? 'positive' : (review.status === 'rejected' ? 'negative' : 'warning')" text-color="white" class="text-weight-bold text-uppercase q-mb-sm">
                        {{ review.status }}
                      </q-chip>
                      <div class="row q-gutter-xs">
                        <q-btn v-if="review.status !== 'approved'" color="positive" flat round icon="check" size="sm" @click="updateReviewStatus(review.id, 'approved')">
                          <q-tooltip>Approve Review</q-tooltip>
                        </q-btn>
                        <q-btn v-if="review.status !== 'rejected'" color="warning" flat round icon="block" size="sm" @click="updateReviewStatus(review.id, 'rejected')">
                          <q-tooltip>Reject Review</q-tooltip>
                        </q-btn>
                        <q-btn color="negative" flat round icon="delete" size="sm" @click="deleteReview(review.id)">
                          <q-tooltip>Delete Permanently</q-tooltip>
                        </q-btn>
                      </div>
                    </q-item-section>
                  </q-item>
                </q-list>
              </q-card>
            </q-tab-panel>

            <!-- GALLERY TAB -->
            <q-tab-panel name="gallery" class="q-pa-none">
              <q-card class="bg-black border-dark q-pa-lg">
                <div class="row justify-between items-center q-mb-lg">
                  <div class="text-h6">Live Gallery Images</div>
                  <q-btn color="primary" label="Upload Image" icon="upload" @click="$refs.fileInput.$el.click()" :loading="uploadingImage" />
                  <q-file v-model="selectedImage" ref="fileInput" accept="image/*" style="display: none" @update:model-value="uploadImage" />
                </div>

                <div v-if="loading" class="q-pa-xl text-center"><q-spinner color="primary" size="3em" /></div>
                <div v-else-if="galleryImages.length === 0" class="q-pa-xl text-center text-grey">No images found.</div>
                
                <div v-else class="row q-col-gutter-md">
                  <div class="col-6 col-md-4 col-lg-3" v-for="img in galleryImages" :key="img.name">
                    <q-card class="bg-dark border-dark">
                      <q-img :src="img.url" ratio="1" class="rounded-borders">
                        <div class="absolute-top-right bg-transparent">
                          <q-btn round dense color="negative" icon="delete" size="sm" @click="deleteImage(img.name)" />
                        </div>
                      </q-img>
                    </q-card>
                  </div>
                </div>
              </q-card>
            </q-tab-panel>

            <!-- STAFF TAB -->
            <q-tab-panel name="staff" class="q-pa-none">
              <q-card class="bg-black border-dark q-pa-lg">
                <div class="row justify-between items-center q-mb-lg">
                  <div class="text-h6">Salon Staff</div>
                  <q-btn color="primary" label="Add Staff" icon="person_add" @click="openStaffModal()" />
                </div>

                <div v-if="loading" class="q-pa-xl text-center"><q-spinner color="primary" size="3em" /></div>
                <div v-else-if="staffMembers.length === 0" class="q-pa-xl text-center text-grey">No staff found.</div>
                <q-list v-else separator dark>
                  <q-item v-for="staff in staffMembers" :key="staff.id" class="q-py-md">
                    <q-item-section avatar>
                      <q-avatar color="dark" text-color="primary" icon="face" />
                    </q-item-section>
                    <q-item-section>
                      <q-item-label class="text-weight-bold text-h6">{{ staff.name }}</q-item-label>
                      <q-item-label class="text-grey-4">{{ staff.role }}</q-item-label>
                    </q-item-section>
                    <q-item-section side>
                      <div class="row q-gutter-sm">
                        <q-btn color="secondary" outline icon="edit" size="sm" @click="openStaffModal(staff)" padding="xs sm" />
                        <q-btn color="negative" outline icon="delete" size="sm" @click="deleteStaff(staff.id)" padding="xs sm" />
                      </div>
                    </q-item-section>
                  </q-item>
                </q-list>
              </q-card>
            </q-tab-panel>

            <!-- SETTINGS TAB -->
            <q-tab-panel name="settings" class="q-pa-none">
              <q-card class="bg-black border-dark q-pa-lg" style="max-width: 600px;">
                <div class="text-h6 q-mb-lg">Security Settings</div>
                <q-form @submit="changePassword" class="q-gutter-md">
                  <q-input dark outlined v-model="newPassword" type="password" label="New Password" color="primary" label-color="grey-5" bg-color="dark" :rules="[val => val.length >= 6 || 'Password must be at least 6 characters']">
                    <template v-slot:prepend><q-icon name="lock" color="primary" /></template>
                  </q-input>
                  
                  <q-input dark outlined v-model="confirmPassword" type="password" label="Confirm Password" color="primary" label-color="grey-5" bg-color="dark" :rules="[val => val === newPassword || 'Passwords do not match']">
                    <template v-slot:prepend><q-icon name="lock_outline" color="primary" /></template>
                  </q-input>
                  
                  <div class="q-mt-lg">
                    <q-btn type="submit" color="primary" label="Update Password" class="text-weight-bold" :loading="passwordLoading" />
                  </div>
                </q-form>
              </q-card>
            </q-tab-panel>

          </q-tab-panels>
        </div>
      </q-page>
    </q-page-container>

    <!-- Edit Booking Dialog -->
    <q-dialog v-model="editModalOpen" transition-show="scale" transition-hide="scale">
      <q-card class="bg-dark text-white" style="width: 400px; max-width: 90vw; border-radius: 12px; border: 1px solid #333;">
        <q-card-section class="row items-center q-pb-none border-bottom">
          <div class="text-h6 text-weight-bold q-py-sm">Edit Booking</div>
          <q-space />
          <q-btn icon="close" flat round dense v-close-popup />
        </q-card-section>
        <q-card-section class="q-pt-md">
          <q-form @submit="saveBooking" class="q-gutter-md">
            <q-input dark outlined v-model="editBookingData.date" label="Date" color="primary" label-color="grey-5" bg-color="black">
              <template v-slot:append>
                <q-icon name="event" class="cursor-pointer" color="primary">
                  <q-popup-proxy cover transition-show="scale" transition-hide="scale"><q-date v-model="editBookingData.date" color="primary" class="bg-dark text-white" mask="YYYY-MM-DD"><div class="row items-center justify-end"><q-btn v-close-popup label="Close" color="primary" flat /></div></q-date></q-popup-proxy>
                </q-icon>
              </template>
            </q-input>
            <q-input dark outlined v-model="editBookingData.time" label="Time" color="primary" label-color="grey-5" bg-color="black">
              <template v-slot:append>
                <q-icon name="access_time" class="cursor-pointer" color="primary">
                  <q-popup-proxy cover transition-show="scale" transition-hide="scale"><q-time v-model="editBookingData.time" color="primary" class="bg-dark text-white"><div class="row items-center justify-end"><q-btn v-close-popup label="Close" color="primary" flat /></div></q-time></q-popup-proxy>
                </q-icon>
              </template>
            </q-input>
            <q-select dark outlined v-model="editBookingData.status" :options="['pending', 'confirmed', 'cancelled']" label="Status" color="primary" label-color="grey-5" bg-color="black" dropdown-icon="expand_more" />
            <div class="q-mt-lg"><q-btn type="submit" color="primary" label="Save Changes" class="full-width text-weight-bold" rounded /></div>
          </q-form>
        </q-card-section>
      </q-card>
    </q-dialog>

    <!-- Staff Modal -->
    <q-dialog v-model="staffModalOpen" transition-show="scale" transition-hide="scale">
      <q-card class="bg-dark text-white" style="width: 400px; max-width: 90vw; border-radius: 12px; border: 1px solid #333;">
        <q-card-section class="row items-center q-pb-none border-bottom">
          <div class="text-h6 text-weight-bold q-py-sm">{{ staffForm.id ? 'Edit Staff' : 'Add Staff' }}</div>
          <q-space />
          <q-btn icon="close" flat round dense v-close-popup />
        </q-card-section>
        <q-card-section class="q-pt-md">
          <q-form @submit="saveStaff" class="q-gutter-md">
            <q-input dark outlined v-model="staffForm.name" label="Name" color="primary" label-color="grey-5" bg-color="black" :rules="[val => !!val || 'Required']" />
            <q-input dark outlined v-model="staffForm.role" label="Role" color="primary" label-color="grey-5" bg-color="black" :rules="[val => !!val || 'Required']" />
            <div class="q-mt-lg"><q-btn type="submit" color="primary" label="Save" class="full-width text-weight-bold" rounded /></div>
          </q-form>
        </q-card-section>
      </q-card>
    </q-dialog>

  </q-layout>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { supabase } from 'src/boot/supabase'
import { useQuasar } from 'quasar'

const $q = useQuasar()
const isLoggedIn = ref(false)
const drawer = ref(true)

const email = ref('')
const password = ref('')
const isRegistering = ref(false)
const authLoading = ref(false)

const tab = ref('overview')
const loading = ref(false)
const editModalOpen = ref(false)
const staffModalOpen = ref(false)

const bookings = ref([])
const contacts = ref([])
const reviews = ref([])
const galleryImages = ref([])
const staffMembers = ref([])

const selectedImage = ref(null)
const uploadingImage = ref(false)

const newPassword = ref('')
const confirmPassword = ref('')
const passwordLoading = ref(false)

const pendingBookingsCount = computed(() => bookings.value.filter(b => b.status === 'pending').length)
const unreadMessagesCount = computed(() => contacts.value.filter(c => c.status === 'unread').length)
const pendingReviewsCount = computed(() => reviews.value.filter(r => r.status === 'pending').length)

const bookingSubTab = ref('upcoming')
const upcomingBookings = computed(() => {
  const today = new Date().toISOString().split('T')[0]
  return bookings.value.filter(b => b.date >= today)
})
const pastBookings = computed(() => {
  const today = new Date().toISOString().split('T')[0]
  return bookings.value.filter(b => b.date < today)
})

const editBookingData = ref({ id: null, date: '', time: '', status: 'pending', originalDate: '', originalTime: '' })
const staffForm = ref({ id: null, name: '', role: '' })

function toggleDrawer() {
  drawer.value = !drawer.value
}

onMounted(async () => {
  const { data: { session } } = await supabase.auth.getSession()
  if (session) {
    isLoggedIn.value = true
    fetchData()
  }
})

async function login() {
  authLoading.value = true
  if (isRegistering.value) {
    const { error } = await supabase.auth.signUp({ email: email.value, password: password.value })
    if (error) $q.notify({ type: 'negative', message: 'Registration failed: ' + error.message })
    else {
      $q.notify({ type: 'positive', message: 'Registration successful! Please login now.' })
      isRegistering.value = false
    }
  } else {
    const { error } = await supabase.auth.signInWithPassword({ email: email.value, password: password.value })
    if (error) $q.notify({ type: 'negative', message: 'Login failed: ' + error.message })
    else {
      isLoggedIn.value = true
      $q.notify({ type: 'positive', message: 'Welcome back!' })
      fetchData()
    }
  }
  authLoading.value = false
}

async function logout() {
  await supabase.auth.signOut()
  isLoggedIn.value = false
  bookings.value = []
  contacts.value = []
  reviews.value = []
  staffMembers.value = []
  email.value = ''
  password.value = ''
}

async function fetchData() {
  loading.value = true
  
  const [bRes, cRes, rRes, sRes] = await Promise.all([
    supabase.from('bookings').select('*').order('created_at', { ascending: false }),
    supabase.from('contacts').select('*').order('created_at', { ascending: false }),
    supabase.from('reviews').select('*').order('created_at', { ascending: false }),
    supabase.from('staff').select('*').order('name')
  ])
  
  if (bRes.data) bookings.value = bRes.data
  if (cRes.data) contacts.value = cRes.data
  if (rRes.data) reviews.value = rRes.data
  if (sRes.data) staffMembers.value = sRes.data

  await fetchGalleryImages()
  loading.value = false
}

async function fetchGalleryImages() {
  const { data, error } = await supabase.storage.from('salon_gallery').list()
  if (!error && data) {
    galleryImages.value = data
      .filter(file => file.name !== '.emptyFolderPlaceholder')
      .map(file => ({
        name: file.name,
        url: supabase.storage.from('salon_gallery').getPublicUrl(file.name).data.publicUrl
      }))
  }
}

async function uploadImage(file) {
  if (!file) return
  uploadingImage.value = true
  const fileExt = file.name.split('.').pop()
  const fileName = `${Math.random()}.${fileExt}`
  const { error } = await supabase.storage.from('salon_gallery').upload(fileName, file)
  uploadingImage.value = false
  selectedImage.value = null

  if (error) $q.notify({ type: 'negative', message: 'Upload failed: ' + error.message })
  else {
    $q.notify({ type: 'positive', message: 'Image uploaded successfully!' })
    fetchGalleryImages()
  }
}

async function deleteImage(name) {
  $q.dialog({ title: 'Confirm', message: 'Are you sure you want to delete this image?', cancel: true, persistent: true, color: 'negative' }).onOk(async () => {
    $q.loading.show()
    const { error } = await supabase.storage.from('salon_gallery').remove([name])
    $q.loading.hide()
    if (error) $q.notify({ type: 'negative', message: 'Failed to delete image' })
    else {
      $q.notify({ type: 'positive', message: 'Image deleted' })
      fetchGalleryImages()
    }
  })
}

async function approveBooking(id) {
  $q.loading.show()
  const { error } = await supabase.from('bookings').update({ status: 'confirmed' }).eq('id', id)
  $q.loading.hide()
  if (error) $q.notify({ type: 'negative', message: 'Error approving booking' })
  else {
    $q.notify({ type: 'positive', message: 'Booking confirmed!' })
    // TODO: Send SMS/Email notification here with updated status
    const b = bookings.value.find(x => x.id === id)
    if (b) b.status = 'confirmed'
  }
}

function openEditBooking(booking) {
  editBookingData.value = { id: booking.id, date: booking.date, time: booking.time, status: booking.status, originalDate: booking.date, originalTime: booking.time }
  editModalOpen.value = true
}

async function saveBooking() {
  $q.loading.show()
  const isTimeChanged = editBookingData.value.date !== editBookingData.value.originalDate || editBookingData.value.time !== editBookingData.value.originalTime;
  const { error } = await supabase.from('bookings').update({ 
    date: editBookingData.value.date, time: editBookingData.value.time, status: editBookingData.value.status, ...(isTimeChanged && { is_rescheduled: true })
  }).eq('id', editBookingData.value.id)
  $q.loading.hide()
  
  if (error) $q.notify({ type: 'negative', message: 'Error saving booking' })
  else {
    $q.notify({ type: 'positive', message: 'Booking updated!' })
    editModalOpen.value = false
    const b = bookings.value.find(x => x.id === editBookingData.value.id)
    if (b) { b.date = editBookingData.value.date; b.time = editBookingData.value.time; b.status = editBookingData.value.status; if(isTimeChanged) b.is_rescheduled = true }
  }
}

async function deleteBooking(id) {
  $q.dialog({
    title: 'Delete Booking',
    message: 'Are you sure you want to delete this booking?',
    cancel: true,
    persistent: true,
    color: 'negative'
  }).onOk(async () => {
    $q.loading.show()
    const { error } = await supabase.from('bookings').delete().eq('id', id)
    $q.loading.hide()
    if (error) $q.notify({ type: 'negative', message: 'Failed to delete booking' })
    else {
      bookings.value = bookings.value.filter(b => b.id !== id)
      $q.notify({ type: 'positive', message: 'Booking deleted' })
    }
  })
}

async function toggleMessageStatus(id, currentStatus) {
  const newStatus = currentStatus === 'unread' ? 'read' : 'unread'
  $q.loading.show()
  const { error } = await supabase.from('contacts').update({ status: newStatus }).eq('id', id)
  $q.loading.hide()
  if (!error) {
    const c = contacts.value.find(x => x.id === id)
    if (c) c.status = newStatus
  }
}

async function updateReviewStatus(id, newStatus) {
  $q.loading.show()
  const { error } = await supabase.from('reviews').update({ status: newStatus }).eq('id', id)
  $q.loading.hide()
  if (error) $q.notify({ type: 'negative', message: 'Failed to update review status' })
  else {
    const r = reviews.value.find(x => x.id === id)
    if (r) r.status = newStatus
    $q.notify({ type: 'positive', message: `Review ${newStatus}!` })
  }
}

async function deleteReview(id) {
  $q.dialog({
    title: 'Delete Review',
    message: 'Are you sure you want to permanently delete this review?',
    cancel: true,
    persistent: true,
    color: 'negative'
  }).onOk(async () => {
    $q.loading.show()
    const { error } = await supabase.from('reviews').delete().eq('id', id)
    $q.loading.hide()
    if (error) $q.notify({ type: 'negative', message: 'Failed to delete review' })
    else {
      reviews.value = reviews.value.filter(r => r.id !== id)
      $q.notify({ type: 'positive', message: 'Review deleted successfully' })
    }
  })
}

function openStaffModal(staff = null) {
  if (staff) {
    staffForm.value = { ...staff }
  } else {
    staffForm.value = { id: null, name: '', role: '' }
  }
  staffModalOpen.value = true
}

async function saveStaff() {
  $q.loading.show()
  let err;
  if (staffForm.value.id) {
    const { error } = await supabase.from('staff').update({ name: staffForm.value.name, role: staffForm.value.role }).eq('id', staffForm.value.id)
    err = error
  } else {
    const { error } = await supabase.from('staff').insert([{ name: staffForm.value.name, role: staffForm.value.role }])
    err = error
  }
  $q.loading.hide()

  if (err) {
    $q.notify({ type: 'negative', message: 'Error saving staff' })
  } else {
    $q.notify({ type: 'positive', message: 'Staff saved successfully!' })
    staffModalOpen.value = false
    // Refresh staff list
    const { data } = await supabase.from('staff').select('*').order('name')
    if (data) staffMembers.value = data
  }
}

async function deleteStaff(id) {
  $q.dialog({ title: 'Confirm', message: 'Are you sure you want to delete this staff member?', cancel: true, persistent: true, color: 'negative' }).onOk(async () => {
    $q.loading.show()
    const { error } = await supabase.from('staff').delete().eq('id', id)
    $q.loading.hide()
    if (error) $q.notify({ type: 'negative', message: 'Failed to delete staff' })
    else {
      $q.notify({ type: 'positive', message: 'Staff deleted' })
      staffMembers.value = staffMembers.value.filter(s => s.id !== id)
    }
  })
}

async function changePassword() {
  passwordLoading.value = true
  const { error } = await supabase.auth.updateUser({ password: newPassword.value })
  passwordLoading.value = false

  if (error) {
    $q.notify({ type: 'negative', message: 'Error updating password: ' + error.message })
  } else {
    $q.notify({ type: 'positive', message: 'Password updated successfully!' })
    newPassword.value = ''
    confirmPassword.value = ''
  }
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;800&display=swap');

.q-layout { font-family: 'Outfit', sans-serif; }
.border-bottom { border-bottom: 1px solid #1a1a1a; }
.border-right { border-right: 1px solid #1a1a1a; }
.border-dark { border: 1px solid #222; }

.hover-primary { transition: color 0.3s ease; }
.hover-primary:hover { color: var(--q-primary) !important; }

.hover-negative { transition: color 0.3s ease, background 0.3s; }
.hover-negative:hover { color: var(--q-negative) !important; background: rgba(255,0,0,0.1); }

.stat-card {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.stat-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.5);
  border-color: #333;
}
.letter-spacing-1 { letter-spacing: 1px; }

.q-item.q-router-link--active, .q-item--active {
  background: #111;
  color: var(--q-primary);
  border-left: 3px solid var(--q-primary);
}
</style>
