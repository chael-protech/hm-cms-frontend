<template>
  <v-app>
    <v-container class="fill-height justify-center bg-grey-lighten-4" fluid>
      <v-card width="450" class="pa-10 text-center" elevation="4" rounded="lg">
        <v-img
          src="https://cdn-icons-png.flaticon.com/512/2991/2991148.png"
          width="50"
          class="mx-auto mb-4"
        ></v-img>
        
        <h1 class="text-h4 font-weight-bold mb-2">SureGrade CMS</h1>
        <p class="text-body-1 text-grey-darken-1 mb-8">
          v1.0
        </p>

        <v-divider class="mb-8"></v-divider>

        <div v-if="loading">
          <v-progress-circular indeterminate color="primary"></v-progress-circular>
          <p class="mt-4">Verifying your account...</p>
        </div>

        <div v-else>
          <p class="mb-4 text-subtitle-2 text-uppercase font-weight-medium">
            Sign in with your corporate account
          </p>
          <div id="googleButton" class="d-flex justify-center"></div>
        </div>

        <v-alert
          v-if="errorMessage"
          type="error"
          variant="tonal"
          class="mt-6 text-left"
          density="compact"
        >
          {{ errorMessage }}
        </v-alert>
      </v-card>
    </v-container>
  </v-app>
</template>

<script setup>
// Inalis natin ang default layout para hindi lumabas ang sidebar sa login page
definePageMeta({
  layout: false
})

const user = useCookie('user_session', { maxAge: 60 * 60 * 24 })
const config = useRuntimeConfig()
const loading = ref(false)
const errorMessage = ref('')

// Function na tatawag sa iyong TypeScript Backend (Port 8080)
async function handleCredentialResponse(response) {
  loading.value = true
  errorMessage.value = ''
  
  try {
    const idToken = response.credential

    // Ipadala ang token sa backend service mo para i-check sa Google at Firestore
    const data = await $fetch('http://localhost:8080/api/auth/google', {
      method: 'POST',
      body: { token: idToken }
    })

    if (data.success) {
      // I-save ang profile sa cookie
      user.value = {
        name: data.name,
        email: data.email,
        picture: data.picture
      }
      
      // REDIRECT: Pumunta sa dashboard page
      await navigateTo('/dashboard')
    }
  } catch (error) {
    console.error("Auth Error:", error)
    // Kung ang error ay 403 (Forbidden), ibig sabihin wala sa Firestore
    errorMessage.value = error.data?.message || "Unauthorized access. Please contact your admin."
    
    // Siguraduhing null ang user cookie kung fail
    user.value = null
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  // Kung may active session na, idiretso na sa dashboard
  if (user.value) {
    navigateTo('/dashboard')
    return
  }

  // I-load ang Google Identity Services script
  const script = document.createElement('script')
  script.src = 'https://accounts.google.com/gsi/client'
  script.async = true
  script.defer = true
  document.head.appendChild(script)

  script.onload = () => {
    google.accounts.id.initialize({
      client_id: config.public.googleClientId,
      callback: handleCredentialResponse,
      auto_select: false,
    })

    google.accounts.id.renderButton(
      document.getElementById('googleButton'),
      { 
        theme: 'outline', 
        size: 'large', 
        width: '320',
        text: 'signin_with',
        shape: 'rectangular'
      }
    )
  }
})
</script>