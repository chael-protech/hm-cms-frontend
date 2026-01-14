<template>
  <v-app>
    <client-only>
      <v-navigation-drawer v-model="drawer" permanent color="#F8F9FA" width="260">
        <div class="pa-6 text-center">
          <NuxtLink to="/dashboard" class="brand-link">
            <h2 class="text-primary font-weight-bold mb-0">SureGrade CMS</h2>
          </NuxtLink>
          <p class="text-primary text-caption mt-0"><b>v1.0</b></p>
        </div>
        <v-divider class="mb-2 mx-4"></v-divider>
        <v-list density="compact" nav>
          <v-list-item prepend-icon="mdi-view-dashboard" title="Dashboard" to="/dashboard" color="primary"></v-list-item>
          <v-list-item prepend-icon="mdi-currency-php" title="Pricing" to="/pricing" color="primary"></v-list-item>
          <v-list-item prepend-icon="mdi-weight" title="Functional Weight" to="/functional-weight" color="primary"></v-list-item>
          <v-list-item prepend-icon="mdi-cellphone" title="Graded Devices" to="/graded-devices" color="primary"></v-list-item>
          <v-list-item prepend-icon="mdi-truck-delivery" title="Logistics" to="/logistics" color="primary"></v-list-item>
        </v-list>
        <template #append>
          <div class="pa-4">
            <v-btn block color="error" variant="tonal" prepend-icon="mdi-logout" @click="handleLogout">
              Logout
            </v-btn>
          </div>
        </template>
      </v-navigation-drawer>
    </client-only>

    <v-app-bar flat border-b color="white">
      <v-app-bar-title class="text-uppercase text-grey-darken-1 font-weight-bold">
        {{ $route.path.split('/').pop()?.replace('-', ' ') || 'Dashboard' }}
      </v-app-bar-title>
      
      <v-spacer></v-spacer>

      <div v-if="user" class="d-flex align-center mr-4">
        <span class="text-body-2 mr-3 font-weight-medium text-grey-darken-2">
          {{ user.name }}
        </span>
        
        <v-avatar 
          size="35" 
          class="elevation-1"
          :style="{ backgroundColor: randomColor, display: 'flex', alignItems: 'center', justifyContent: 'center' }"
        >
          <v-img 
            v-if="user.picture && !imgLoadError" 
            :src="user.picture" 
            @error="imgLoadError = true"
            alt="User"
          ></v-img>

          <span v-if="!user.picture || imgLoadError" class="text-white font-weight-bold initials-text">
            {{ userInitials }}
          </span>
        </v-avatar>
      </div>
    </v-app-bar>

    <v-main class="bg-grey-lighten-4">
      <v-container fluid class="pa-6">
        <slot />
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
const user = useCookie('user_session')
const drawer = ref(true)
const imgLoadError = ref(false)
const randomColor = ref('#9E9E9E') // Default color

/**
 * Generate user initials (e.g., "Kevin Chael Calma" -> "KC")
 */
const userInitials = computed(() => {
  if (user.value?.name) {
    const parts = user.value.name.trim().split(' ')
    if (parts.length > 1) {
      return (parts[0][0] + parts[parts.length - 1][0]).toUpperCase()
    }
    return parts[0].substring(0, 2).toUpperCase()
  }
  return '??'
})

/**
 * Picks a truly random color from the list on every mount/refresh
 */
const setRandomColor = () => {
  const colors = [
    '#1976D2', '#388E3C', '#F57C00', '#D32F2F', 
    '#7B1FA2', '#0097A7', '#00B8D4', '#E91E63', 
    '#673AB7', '#FF5722', '#4CAF50'
  ]
  const randomIndex = Math.floor(Math.random() * colors.length)
  randomColor.value = colors[randomIndex]
}

// Run the randomizer when the component is loaded
onMounted(() => {
  setRandomColor()
})

function handleLogout() {
  user.value = null
  navigateTo('/')
}
</script>

<style scoped>
.brand-link { 
  text-decoration: none; 
  color: inherit; 
  display: block; 
  transition: transform 0.2s ease; 
}
.brand-link:hover { transform: scale(1.02); }
.v-list-item--active { 
  background-color: rgba(var(--v-theme-primary), 0.1) !important; 
  font-weight: bold; 
}

.initials-text {
  font-size: 13px;
  line-height: 1;
  text-align: center;
  width: 100%;
}
</style>