<template>
  <div class="max-width-container">
    <h2 class="text-h5 font-weight-bold text-primary mb-6">Device Logistics Tracking</h2>

    <v-card flat border rounded="lg">
      <v-expansion-panels variant="accordion">
        <v-expansion-panel v-for="device in tradedDevices" :key="device.imei">
          <v-expansion-panel-title>
            <v-row no-gutters align="center">
              <v-col cols="4">
                <span class="font-weight-bold text-uppercase">{{ device.device_model }}</span>
                <div class="text-caption text-grey">{{ device.imei }}</div>
              </v-col>
              <v-col cols="4">
                <v-chip size="small" color="success" variant="tonal" class="font-weight-bold">TRADED</v-chip>
                <span class="ml-2 text-caption font-weight-bold">₱{{ device.trade_in_price?.toLocaleString() }}</span>
              </v-col>
              <v-col cols="4" class="text-right pr-4">
                <v-icon size="small" color="grey" class="mr-1">mdi-map-marker</v-icon>
                <span class="text-caption font-weight-black">{{ device.location || 'Store' }}</span>
              </v-col>
            </v-row>
          </v-expansion-panel-title>

          <v-expansion-panel-text class="bg-grey-lighten-5">
            <div class="pa-4">
              <h4 class="mb-4 text-subtitle-2 font-weight-bold text-grey-darken-2 text-uppercase">Movement History</h4>
              
              <v-timeline side="end" align="start" density="compact" class="ml-n8">
                <v-timeline-item 
                  v-for="(log, index) in device.history" 
                  :key="index" 
                  :dot-color="getStatusColor(log.status)"
                  :size="index === 0 ? 'small' : 'x-small'"
                >
                  <div class="d-flex flex-column">
                    <span class="text-caption font-weight-bold">{{ formatFullDate(log.timestamp) }}</span>
                    <span class="text-body-2 font-weight-bold" :class="index === 0 ? 'text-primary' : ''">
                      {{ log.status.toUpperCase() }}
                    </span>
                    <span class="text-caption" v-if="log.location_from && log.location_to">
                      {{ log.location_from }} <v-icon size="x-small">mdi-arrow-right</v-icon> {{ log.location_to }}
                    </span>
                    <span class="text-caption text-grey-darken-1">
                      <template v-if="log.status.includes('Received')">
                        Received By: {{ log.handled_by }}
                      </template>
                      <template v-else>
                        Courier: {{ log.courier }} | Rider: {{ log.handled_by }}
                      </template>
                    </span>
                  </div>
                </v-timeline-item>

                <v-timeline-item dot-color="success" size="x-small">
                  <div class="d-flex flex-column">
                    <span class="text-caption font-weight-bold">{{ formatDate(device.traded_at) }}</span>
                    <span class="text-body-2 font-weight-bold text-success text-uppercase">Traded at Store</span>
                    <span class="text-caption">Agent: {{ device.agent }}</span>
                  </div>
                </v-timeline-item>
              </v-timeline>

              <v-divider class="my-4"></v-divider>

              <v-btn 
                prepend-icon="mdi-truck-plus" 
                color="primary" 
                variant="flat" 
                @click="openUpdateDialog(device)"
              >
                Update Movement
              </v-btn>
            </div>
          </v-expansion-panel-text>
        </v-expansion-panel>
      </v-expansion-panels>
    </v-card>

    <v-dialog v-model="dialog" max-width="500px">
      <v-card rounded="lg">
        <v-card-title class="pa-4 font-weight-bold">Update Device Movement</v-card-title>
        <v-divider></v-divider>
        <v-card-text>
          <v-alert v-if="allowedStatusOptions.length === 1" type="info" density="compact" variant="tonal" class="mb-4 text-caption">
            Current status requires a <strong>{{ allowedStatusOptions[0] }}</strong> update.
          </v-alert>

          <v-select
            v-model="form.status"
            label="Logistics Action"
            :items="allowedStatusOptions"
            variant="outlined"
            @update:model-value="handleStatusChange"
          ></v-select>

          <v-row>
            <v-col cols="6">
              <v-combobox
                v-model="form.location_from"
                label="From"
                :items="historyBasedLocations"
                variant="outlined"
                :disabled="form.status === 'Received / Arrived'"
              ></v-combobox>
            </v-col>
            <v-col cols="6">
              <v-combobox
                v-model="form.location_to"
                label="To"
                :items="toOptions"
                variant="outlined"
                :disabled="form.status === 'Received / Arrived'"
              ></v-combobox>
            </v-col>
          </v-row>

          <v-select
            v-if="form.status !== 'Received / Arrived'"
            v-model="form.courier"
            label="Courier"
            :items="['J&T', 'Grab', 'Lalamove', 'Internal Rider', 'Others']"
            variant="outlined"
          ></v-select>

          <v-text-field 
            v-model="form.handled_by" 
            :label="form.status === 'Received / Arrived' ? 'Received By (Staff Name)' : 'Rider/Staff Name'" 
            variant="outlined"
          ></v-text-field>
        </v-card-text>
        <v-card-actions class="pa-4">
          <v-spacer></v-spacer>
          <v-btn variant="text" @click="dialog = false">Cancel</v-btn>
          <v-btn color="primary" variant="flat" :loading="saving" @click="submitUpdate">Save Movement</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const tradedDevices = ref([])
const dialog = ref(false)
const saving = ref(false)
const selectedDevice = ref(null)

const form = ref({
  status: '',
  location_from: '',
  location_to: '',
  courier: '',
  handled_by: ''
})

/**
 * Logic: Get unique locations based on HISTORY + Initial Locations
 */
const historyBasedLocations = computed(() => {
  const locs = new Set();
  
  // 1. Add QCD and Protech always
  locs.add('QCD');
  locs.add('Protech');

  // 2. Scan all history logs across all devices
  tradedDevices.value.forEach(device => {
    // Add current static location
    if (device.location) locs.add(device.location);
    
    // Add every location ever mentioned in logs
    device.history?.forEach(log => {
      if (log.location_from) locs.add(log.location_from);
      if (log.location_to) locs.add(log.location_to);
    });
  });

  return Array.from(locs).sort();
})

/**
 * Logic: Strict Flow (In Transit -> Received -> In Transit)
 */
const allowedStatusOptions = computed(() => {
  const lastHistory = selectedDevice.value?.history?.[0];
  if (!lastHistory || lastHistory.status.includes('Received')) {
    return ['Picked Up / In Transit'];
  }
  return ['Received / Arrived'];
})

/**
 * Logic: 'To' dropdown based on selection
 */
const toOptions = computed(() => {
  const currentFrom = form.value.location_from;
  // Exclude current 'From' from 'To' list
  return historyBasedLocations.value.filter(l => l !== currentFrom);
})

/**
 * Pre-fills form based on status switch
 */
function handleStatusChange(newStatus) {
  const lastLog = selectedDevice.value?.history?.[0];
  if (newStatus === 'Received / Arrived' && lastLog) {
    form.value.location_from = lastLog.location_from;
    form.value.location_to = lastLog.location_to;
    form.value.courier = lastLog.courier;
  } else {
    form.value.location_from = selectedDevice.value?.location || '';
    form.value.location_to = '';
    form.value.courier = '';
  }
}

async function fetchTradedData() {
  try {
    const data = await $fetch('http://localhost:8080/api/logistics/traded-devices')
    tradedDevices.value = await Promise.all(data.map(async (device) => {
      try {
        if (device.imei) {
          const history = await $fetch(`http://localhost:8080/api/logistics/history/${device.imei}`)
          return { ...device, history: history || [] }
        }
      } catch (err) { console.error(err) }
      return { ...device, history: [] }
    }))
  } catch (e) { console.error(e) }
}

function openUpdateDialog(device) {
  selectedDevice.value = device;
  form.value.status = allowedStatusOptions.value[0];
  handleStatusChange(form.value.status);
  form.value.handled_by = '';
  dialog.value = true;
}

async function submitUpdate() {
  if (!form.value.location_to || !form.value.handled_by) return alert("Fill all fields");
  saving.value = true;
  try {
    await $fetch('http://localhost:8080/api/logistics/update', {
      method: 'POST',
      body: { ...form.value, imei: selectedDevice.value.imei }
    });
    dialog.value = false;
    await fetchTradedData();
  } catch (e) { alert("Save error"); } finally { saving.value = false; }
}

function getStatusColor(status) {
  if (status.includes('Received')) return 'success';
  if (status.includes('Transit')) return 'orange';
  return 'grey';
}

function formatDate(d) {
  if (!d || d === 'N/A') return 'N/A'
  const date = new Date(d.seconds ? d.seconds * 1000 : d)
  return isNaN(date.getTime()) ? 'N/A' : `${String(date.getMonth() + 1).padStart(2, '0')}/${String(date.getDate()).padStart(2, '0')}/${date.getFullYear()}`
}

function formatFullDate(d) {
  if (!d) return 'N/A'
  const date = new Date(d.seconds ? d.seconds * 1000 : d)
  return date.toLocaleString('en-US', { month: 'short', day: '2-digit', year: 'numeric', hour: '2-digit', minute: '2-digit' })
}

onMounted(fetchTradedData)
</script>