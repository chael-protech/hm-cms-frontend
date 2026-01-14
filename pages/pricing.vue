<template>
  <div>
    <div class="d-flex align-center mb-6">
      <h2 class="text-h5 font-weight-bold text-primary">Pricing Management</h2>
      <v-spacer></v-spacer>
      <v-btn color="success" prepend-icon="mdi-plus" class="mr-2" @click="openAdd">ADD NEW PRICING</v-btn>
      <v-btn color="primary" prepend-icon="mdi-refresh" @click="fetchPricing" :loading="loading">REFRESH DATA</v-btn>
    </div>

    <v-card flat class="mb-4">
      <v-text-field 
        v-model="search" 
        prepend-inner-icon="mdi-magnify" 
        label="Search Brand, Model, SKU, or Country..." 
        variant="outlined" 
        hide-details 
        clearable 
        rounded="lg" 
        bg-color="white"
      ></v-text-field>
    </v-card>

    <v-card flat border rounded="lg">
      <v-data-table :headers="headers" :items="pricingList" :loading="loading" :search="search" hover>
        <template #item.country="{ item }">
          <v-chip size="small" variant="tonal" color="secondary" class="font-weight-bold">
            {{ item.country || 'Philippines' }}
          </v-chip>
        </template>

        <template #item.sku="{ item }">
          <code class="text-primary font-weight-bold">{{ item.sku }}</code>
        </template>
        
        <template #item.price="{ item }">
          <span class="font-weight-bold">{{ formatCurrency(item.price, item.country) }}</span>
        </template>
        
        <template #item.price_effective_date="{ item }">
          <client-only>{{ formatDate(item.price_effective_date) }}</client-only>
        </template>

        <template #item.price_expiry_date="{ item }">
          <client-only>
            <span :class="isExpired(item.price_expiry_date) ? 'text-error font-weight-bold' : ''">
              {{ formatDate(item.price_expiry_date) }}
              <v-icon v-if="isExpired(item.price_expiry_date)" size="x-small" color="error" class="ml-1">mdi-alert-circle</v-icon>
            </span>
          </client-only>
        </template>

        <template #item.actions="{ item }">
          <v-btn icon="mdi-pencil" variant="text" size="small" color="primary" @click="openEdit(item)"></v-btn>
        </template>
      </v-data-table>
    </v-card>

    <v-snackbar v-model="snackbar.show" :color="snackbar.color" location="top right" rounded="lg">
      <div class="d-flex align-center">
        <v-icon :icon="snackbar.icon" class="mr-3"></v-icon>
        <span class="font-weight-bold">{{ snackbar.text }}</span>
      </div>
    </v-snackbar>

    <v-dialog v-model="dialog" max-width="550px" persistent>
      <v-card rounded="lg">
        <v-card-title class="pa-4 bg-primary text-white">
          {{ isEdit ? 'Update Pricing Record' : 'Add New Pricing Record' }}
        </v-card-title>
        
        <v-card-text class="pa-6">
          <v-row dense>
            <v-col cols="12">
              <v-select
                v-model="userCountry"
                :items="['Philippines', 'Sri Lanka', 'United States']"
                label="Target Country"
                variant="outlined"
                density="compact"
              ></v-select>
            </v-col>
            <v-col cols="12" sm="6">
              <v-text-field v-model="form.device_brand" label="Brand" variant="outlined" :readonly="isEdit" density="compact"></v-text-field>
            </v-col>
            <v-col cols="12" sm="6">
              <v-text-field v-model="form.device_model" label="Model" variant="outlined" :readonly="isEdit" density="compact"></v-text-field>
            </v-col>
            <v-col cols="12">
              <v-text-field v-model="form.sku" label="SKU" variant="outlined" :readonly="isEdit" density="compact"></v-text-field>
            </v-col>
            <v-col cols="12">
              <v-text-field 
                v-model="form.price" 
                label="Price" 
                type="number" 
                variant="outlined" 
                :prefix="getCurrencySymbol(userCountry)" 
                class="no-spinner" 
                density="compact"
              ></v-text-field>
            </v-col>
            
            <v-col cols="12" sm="6">
              <v-menu v-model="dateMenu" :close-on-content-click="false">
                <template v-slot:activator="{ props }">
                  <v-text-field 
                    :model-value="formatDate(form.price_effective_date)" 
                    label="Effective Date" 
                    variant="outlined" 
                    prepend-inner-icon="mdi-calendar" 
                    readonly 
                    v-bind="props" 
                    density="compact"
                  ></v-text-field>
                </template>
                <v-date-picker v-model="form.price_effective_date" color="primary" @update:model-value="dateMenu = false"></v-date-picker>
              </v-menu>
            </v-col>

            <v-col cols="12" sm="6">
              <v-menu v-model="expiryMenu" :close-on-content-click="false">
                <template v-slot:activator="{ props }">
                  <v-text-field 
                    :model-value="formatDate(form.price_expiry_date)" 
                    label="Expiry Date" 
                    variant="outlined" 
                    prepend-inner-icon="mdi-calendar-clock" 
                    readonly 
                    v-bind="props" 
                    density="compact" 
                    clearable 
                    @click:clear="form.price_expiry_date = null"
                  ></v-text-field>
                </template>
                <v-date-picker 
                  v-model="form.price_expiry_date" 
                  color="error" 
                  :min="form.price_effective_date" 
                  @update:model-value="expiryMenu = false"
                ></v-date-picker>
              </v-menu>
            </v-col>
          </v-row>
        </v-card-text>

        <v-card-actions class="pa-4">
          <v-spacer></v-spacer>
          <v-btn variant="text" @click="dialog = false">Cancel</v-btn>
          <v-btn color="primary" variant="flat" :loading="saveLoading" @click="handleSave">
            {{ isEdit ? 'Save Changes' : 'Create Record' }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </div>
</template>

<script setup>
const pricingList = ref([])
const loading = ref(false)
const dialog = ref(false)
const isEdit = ref(false)
const dateMenu = ref(false)
const expiryMenu = ref(false)
const saveLoading = ref(false)
const search = ref('')
const userCountry = ref('Philippines')
const userSession = useCookie('user_session')

const snackbar = ref({ show: false, text: '', color: 'success', icon: 'mdi-check-circle' })

const form = ref({ 
  id: '', device_brand: '', device_model: '', sku: '', price: 0, 
  price_effective_date: new Date(), price_expiry_date: null 
})

const headers = [

  { title: 'Brand', key: 'device_brand' },
  { title: 'Model', key: 'device_model' },
  { title: 'SKU', key: 'sku' },
  { title: 'Country', key: 'country' },
  { title: 'Price', key: 'price', align: 'center' },
  { title: 'Effective', key: 'price_effective_date', align: 'center' },
  { title: 'Expiry', key: 'price_expiry_date', align: 'center' },
  { title: 'Actions', key: 'actions', sortable: false, align: 'end' },
]

// --- CURRENCY LOGIC ---
const configMap = {
  'Philippines': { locale: 'en-PH', currency: 'PHP', symbol: '₱' },
  'Sri Lanka': { locale: 'en-LK', currency: 'LKR', symbol: 'Rs.' },
  'United States': { locale: 'en-US', currency: 'USD', symbol: '$' }
}

function getCurrencySymbol(country) {
  return configMap[country]?.symbol || '₱'
}

function formatCurrency(price, country) {
  if (price === undefined || price === null) return '---'
  
  if (country === 'Sri Lanka') {
    // Sinusunod ang format sa image_df3722.png
    return `LKR ${Number(price).toLocaleString('en-US', { 
      minimumFractionDigits: 2, 
      maximumFractionDigits: 2 
    })}`
  }

  const config = configMap[country || 'Philippines'] || configMap['Philippines']
  return new Intl.NumberFormat(config.locale, {
    style: 'currency',
    currency: config.currency
  }).format(price)
}

// --- HELPERS ---
async function detectLocation() {
  try {
    const data = await $fetch('https://ipapi.co/json/')
    if (data.country_name && configMap[data.country_name]) {
      userCountry.value = data.country_name
    }
  } catch (e) { console.warn("Location detection failed.") }
}

function formatDate(dateInput) {
  if (!dateInput) return '---';
  let date;
  // Handle Firestore Timestamp
  if (typeof dateInput === 'object' && (dateInput.seconds || dateInput._seconds)) {
    const secs = dateInput.seconds || dateInput._seconds;
    date = new Date(secs * 1000);
  } else {
    date = new Date(dateInput);
  }
  
  if (isNaN(date.getTime())) return '---';
  // Format: "Dec 22, 2025"
  return new Intl.DateTimeFormat('en-US', { month: 'short', day: 'numeric', year: 'numeric' }).format(date);
}

function isExpired(expiryDate) {
  if (!expiryDate) return false;
  const date = (expiryDate._seconds || expiryDate.seconds) ? new Date(expiryDate.seconds * 1000) : new Date(expiryDate);
  return date < new Date();
}

// --- API ---
async function fetchPricing() {
  loading.value = true;
  try { pricingList.value = await $fetch('http://localhost:8080/api/pricing'); }
  catch (e) { console.error(e); }
  finally { loading.value = false; }
}

function openAdd() {
  isEdit.value = false;
  form.value = { device_brand: '', device_model: '', sku: '', price: 0, price_effective_date: new Date(), price_expiry_date: null };
  dialog.value = true;
}

function openEdit(item) {
  isEdit.value = true;
  userCountry.value = item.country || 'Philippines';
  const parseDate = (v) => {
    if(!v) return null;
    return (v.seconds || v._seconds) ? new Date((v.seconds || v._seconds) * 1000) : new Date(v);
  }
  form.value = { 
    ...item, 
    price_effective_date: parseDate(item.price_effective_date) || new Date(), 
    price_expiry_date: parseDate(item.price_expiry_date) 
  };
  dialog.value = true;
}

async function handleSave() {
  const updaterInfo = userSession.value ? `${userSession.value.name} (${userSession.value.email})` : 'Unknown Admin';
  saveLoading.value = true;
  const url = isEdit.value ? `http://localhost:8080/api/pricing/${form.value.id}` : `http://localhost:8080/api/pricing`;
  
  try {
    await $fetch(url, {
      method: isEdit.value ? 'PATCH' : 'POST',
      body: { 
        ...form.value, 
        country: userCountry.value,
        price_effective_date: new Date(form.value.price_effective_date).toISOString(),
        price_expiry_date: form.value.price_expiry_date ? new Date(form.value.price_expiry_date).toISOString() : null,
        old_data: isEdit.value ? pricingList.value.find(i => i.id === form.value.id) : null,
        updated_by: updaterInfo 
      }
    });
    dialog.value = false;
    await fetchPricing();
  } catch (e) { console.error(e) }
  finally { saveLoading.value = false; }
}

onMounted(() => { fetchPricing(); detectLocation(); });
</script>

<style scoped>
.no-spinner :deep(input::-webkit-outer-spin-button), 
.no-spinner :deep(input::-webkit-inner-spin-button) { -webkit-appearance: none; margin: 0; }
.no-spinner :deep(input[type='number']) { -moz-appearance: textfield; }
</style>