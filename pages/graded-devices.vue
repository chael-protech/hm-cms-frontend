<template>
  <div class="max-width-container">
    <v-row class="align-center mb-6">
      <v-col cols="12" md="4">
        <h2 class="text-h5 font-weight-bold text-primary">Graded Devices Diagnostics</h2>
      </v-col>
      
      <v-col cols="12" md="8" class="d-flex align-center">
        <v-text-field
          v-model="search"
          prepend-inner-icon="mdi-magnify"
          label="Search IMEI, Model, or Status..."
          variant="outlined"
          density="compact"
          hide-details
          clearable
          class="bg-white mr-4"
        ></v-text-field>

        <v-btn color="primary" @click="fetchData" :loading="loading" prepend-icon="mdi-refresh">
          Refresh Data
        </v-btn>
      </v-col>
    </v-row>

    <v-card flat border rounded="lg">
      <v-data-table 
        :headers="computedHeaders" 
        :items="processedDevices" 
        :loading="loading" 
        :search="search"
        :custom-filter="customSearchFilter"
        fixed-header
        height="calc(100vh - 250px)"
        hover
        class="custom-table"
      >
        <template v-for="header in dynamicHeaders" v-slot:[`item.${header.key}`]="{ value }">
          <div v-if="!value || value === 'N/A'" class="text-grey-lighten-1">N/A</div>
          
          <span v-else-if="header.key.includes('date') || (value && typeof value === 'object' && value.seconds)" class="no-wrap">
            {{ formatDate(value) }}
          </span>

          <div v-else-if="typeof value === 'object'" class="d-flex flex-column py-1 no-wrap">
            <div v-for="(val, subKey) in value" :key="subKey" class="text-caption">
              <span class="font-weight-bold text-grey-darken-2">{{ formatKey(subKey) }}:</span>
              <span :class="getStatusClass(val)" class="ml-1">{{ val }}</span>
            </div>
          </div>

          <span v-else :class="getStatusClass(value)" class="no-wrap">{{ value }}</span>
        </template>

        <template v-slot:[`item.final_rating`]="{ item }">
          <div class="d-flex flex-column align-center no-wrap">
            <v-rating
              :model-value="item.star_count"
              color="amber-darken-2"
              density="compact"
              readonly
              size="small"
              length="4"
            ></v-rating>
            <span class="text-caption mt-1 font-weight-black text-grey-darken-4">
              Func: {{ item.calculated_score }}%
            </span>
          </div>
        </template>
      </v-data-table>
    </v-card>
  </div>
</template>

<script setup>
const devices = ref([]);
const categoryWeights = ref({});
const loading = ref(false);
const search = ref('');

async function fetchData() {
  loading.value = true;
  try {
    const [devicesData, weightsData] = await Promise.all([
      $fetch('http://localhost:8080/api/graded-devices'),
      $fetch('http://localhost:8080/api/category-weights')
    ]);
    devices.value = devicesData;
    categoryWeights.value = weightsData;
  } catch (e) { console.error("Fetch error:", e); }
  finally { loading.value = false; }
}

const processedDevices = computed(() => {
  return devices.value.map(device => {
    let totalFunctionalScore = 0;

    // Iterating through each category weight defined in DB (e.g., wifi: 10, sim: 10)
    Object.entries(categoryWeights.value).forEach(([category, weight]) => {
      if (['cosmetics', 'physical'].includes(category.toLowerCase())) return;

      const deviceCategoryData = device[category];
      if (deviceCategoryData && typeof deviceCategoryData === 'object') {
        const entries = Object.entries(deviceCategoryData);
        
        // Filter ONLY fields that indicate a status (Pass, Fail, Yes, No, etc.)
        const statusFields = entries.filter(([key, val]) => 
          typeof val === 'string' && 
          ['pass', 'fail', 'yes', 'no', 'available', 'not available', 'connected', 'disconnected'].includes(val.toLowerCase())
        );

        if (statusFields.length > 0) {
          // Count how many passed within this specific category
          const passedCount = statusFields.filter(([_, val]) => 
            ['pass', 'yes', 'available', 'connected'].includes(val.toLowerCase())
          ).length;

          // LOGIC: (Passed Tests / Total Tests) * Category Weight
          // Example: (3 / 4) * 10 = 7.5 points for this category
          const proportionalScore = (passedCount / statusFields.length) * weight;
          totalFunctionalScore += proportionalScore;
        }
      }
    });

    // COSMETIC STAR LOGIC (Based on physical_front and physical_back)
    const phys = device.physical || {};
    const front = phys.physical_front || ""; 
    const back = phys.physical_back || "";
    let stars = 1;

    if (front === "Excellent" && back === "Excellent") {
      stars = 4;
    } else if ((front === "Excellent" && back === "CornerCrack") || (back === "Excellent" && front === "CornerCrack")) {
      stars = 3;
    } else if (front === "CornerCrack" || back === "CornerCrack" || front === "MultipleCracks" || back === "MultipleCracks") {
      stars = 2;
    } else {
      stars = 1;
    }

    return {
      ...device,
      // Use .toFixed(2) to get the exact decimals like 70.36 or 74.56
      calculated_score: totalFunctionalScore.toFixed(2),
      star_count: stars
    };
  });
});

const dynamicHeaders = computed(() => {
  if (devices.value.length === 0) return [];
  const allKeys = new Set();
  devices.value.forEach(item => {
    Object.keys(item).forEach(key => { if (key !== 'id') allKeys.add(key); });
  });

  const sortedKeys = Array.from(allKeys).sort((a, b) => {
    const rootPriority = ['device_model', 'imei', 'ios_version', 'lock_device', 'date_tested'];
    if (rootPriority.includes(a) && !rootPriority.includes(b)) return -1;
    if (!rootPriority.includes(a) && rootPriority.includes(b)) return 1;
    return a.localeCompare(b);
  });

  return sortedKeys.map(key => ({
    title: key.replace(/_/g, ' ').toUpperCase(),
    key: key,
    align: 'start',
    width: 'auto'
  }));
});

const computedHeaders = computed(() => {
  const headers = [...dynamicHeaders.value];
  headers.push({ title: 'RATING', key: 'final_rating', align: 'center', width: 'auto', sortable: true });
  return headers;
});

function formatDate(d) {
  if (!d || d === 'N/A') return 'N/A';

  let date;

  // 1. Handle String format: YYYYMMDD (trade_id_date)
  if (typeof d === 'string' && d.length === 8 && /^\d+$/.test(d)) {
    const year = d.substring(0, 4);
    const month = d.substring(4, 6);
    const day = d.substring(6, 8);
    return `${month}/${day}/${year}`; 
  }

  // 2. Handle Firestore Timestamp object (mula sa conversion ng backend)
  if (d && typeof d === 'object' && d.seconds) {
    date = new Date(d.seconds * 1000);
  } 
  // 3. Handle ISO Strings (yung may 'T' at 'Z') or standard Date strings
  else {
    date = new Date(d);
  }

  // Final check if valid date object was created
  if (isNaN(date.getTime())) return 'N/A';

  const m = String(date.getMonth() + 1).padStart(2, '0');
  const day = String(date.getDate()).padStart(2, '0');
  const y = date.getFullYear();
  
  return `${m}/${day}/${y}`;
}

function formatKey(key) { return key.replace(/_/g, ' '); }

function getStatusClass(val) {
  const v = String(val).toLowerCase();
  if (['pass', 'yes', 'available', 'connected', 'excellent'].includes(v)) return 'text-success font-weight-bold';
  if (['fail', 'no', 'liquid damage', 'cornercrack', 'multiplecracks'].includes(v)) return 'text-error font-weight-bold';
  return '';
}

function customSearchFilter(value, query) {
  if (query == null || value == null) return false;
  const s = query.toString().toLowerCase();
  if (typeof value === 'object') {
    return Object.values(value).some(v => v != null && v.toString().toLowerCase().includes(s));
  }
  return value.toString().toLowerCase().includes(s);
}

onMounted(fetchData);
</script>

<style scoped>
.max-width-container { width: 100%; padding: 20px; }
.no-wrap { white-space: nowrap; }
.custom-table :deep(thead th) { background-color: #f8f9fa !important; font-weight: 800 !important; z-index: 2 !important; white-space: nowrap; }
.custom-table :deep(td) { vertical-align: top !important; padding: 12px 16px !important; }
</style>