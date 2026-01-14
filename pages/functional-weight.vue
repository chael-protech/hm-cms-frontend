<template>
  <div class="max-width-container">
    <div class="d-flex align-center mb-6">
      <h2 class="text-h5 font-weight-bold text-primary">Functional Weight Settings</h2>
      <v-spacer></v-spacer>
      
      <v-chip :color="totalWeight === 100 ? 'success' : 'error'" variant="flat" class="mr-4 font-weight-black">
        FUNCTIONAL TOTAL: {{ totalWeight }}%
      </v-chip>

      <v-btn color="success" prepend-icon="mdi-plus" class="mr-2" @click="openAddDialog">
        Add Category
      </v-btn>
      <v-btn color="primary" prepend-icon="mdi-pencil-box-multiple" @click="openBatchEdit">
        Adjust All Weights
      </v-btn>
    </div>

    <v-card flat border rounded="lg">
      <v-data-table :headers="headers" :items="weights" :loading="loading" hover class="custom-table">
        <template #item.category="{ item }">
          <div class="d-flex align-center">
            <span class="text-uppercase font-weight-bold text-grey-darken-3">{{ item.category }}</span>
            <v-chip v-if="item.category.toLowerCase() === 'cosmetics'" size="x-small" color="grey-lighten-2" class="ml-2 text-grey-darken-2">
              EXCLUDED
            </v-chip>
          </div>
        </template>
        
        <template #item.weight_percentage="{ item }">
          <v-chip variant="flat" 
            :color="item.category.toLowerCase() === 'cosmetics' ? 'grey-lighten-4' : (totalWeight === 100 ? 'blue-lighten-5' : 'red-lighten-5')" 
            :class="item.category.toLowerCase() === 'cosmetics' ? 'text-grey' : (totalWeight === 100 ? 'text-blue-darken-3' : 'text-red-darken-3')" 
            size="small" class="font-weight-black px-4">
            {{ item.weight_percentage }}%
          </v-chip>
        </template>

        <template #item.updated_at="{ item }">
          <client-only>
            <span class="text-caption text-grey-darken-1">{{ formatDate(item.updated_at) }}</span>
          </client-only>
        </template>

        <template #item.updated_by="{ item }">
          <div class="d-flex align-center justify-end">
            <v-icon start size="x-small" color="grey-lighten-1">mdi-account-circle</v-icon>
            <span class="text-caption font-weight-bold text-grey-darken-2">{{ item.updated_by || '---' }}</span>
          </div>
        </template>
      </v-data-table>

      <v-divider></v-divider>
      <div v-if="totalWeight !== 100" class="pa-4 bg-red-lighten-5 text-red-darken-2 text-center font-weight-bold">
        <v-icon start>mdi-alert</v-icon>
        Functional Total is {{ totalWeight }}% (Cosmetics excluded). Please adjust to reach exactly 100%.
      </div>
    </v-card>

    <v-dialog v-model="addDialog" max-width="400px" persistent>
      <v-card rounded="lg">
        <v-card-title class="pa-4 bg-success text-white">Add New Functional Test</v-card-title>
        <v-card-text class="pa-6">
          <v-text-field v-model="newCategory.category" label="Category Name" variant="outlined" density="compact" class="mb-4"></v-text-field>
          <v-text-field v-model.number="newCategory.weight_percentage" label="Initial Weight (%)" type="number" variant="outlined" density="compact"></v-text-field>
        </v-card-text>
        <v-card-actions class="pa-4">
          <v-spacer></v-spacer>
          <v-btn variant="text" @click="addDialog = false">Cancel</v-btn>
          <v-btn color="success" variant="flat" :loading="addLoading" @click="handleAdd">Create</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-dialog v-model="dialog" max-width="500px" persistent>
      <v-card rounded="lg">
        <v-card-title class="pa-4 bg-primary text-white d-flex align-center">
          <v-icon start>mdi-format-list-checks</v-icon>
          <span>Batch Weight Adjustment</span>
          <v-spacer></v-spacer>
          <v-btn icon="mdi-close" variant="text" size="small" @click="dialog = false"></v-btn>
        </v-card-title>

        <v-card-text class="pa-6" style="max-height: 60vh; overflow-y: auto;">
          <div v-for="item in editableWeights" :key="item.id" class="mb-6">
            <div class="d-flex justify-space-between align-center mb-1">
              <div>
                <span class="text-caption font-weight-bold text-uppercase text-grey-darken-1">{{ item.category }}</span>
                <v-chip v-if="item.category.toLowerCase() === 'cosmetics'" size="x-small" color="orange-lighten-4" text-color="orange-darken-4" class="ml-2">NON-FUNCTIONAL</v-chip>
              </div>
              <span class="text-caption font-weight-black text-primary">{{ item.weight_percentage }}%</span>
            </div>
            <v-slider v-model="item.weight_percentage" min="0" max="100" step="1" hide-details color="primary">
              <template v-slot:append>
                <v-text-field v-model.number="item.weight_percentage" type="number" variant="outlined" density="compact" hide-details style="width: 80px" class="no-spinner-centered"></v-text-field>
              </template>
            </v-slider>
          </div>
        </v-card-text>
        
        <v-divider></v-divider>

        <v-card-text class="pa-6 bg-grey-lighten-4">
          <v-alert :color="projectedTotal === 100 ? 'success' : 'error'" variant="flat" class="white--text mb-0" rounded="lg">
            <div class="d-flex justify-space-between align-center">
              <div>
                <div class="text-subtitle-1 font-weight-bold">Functional Total:</div>
                <div class="text-caption">(Excluding Cosmetics)</div>
              </div>
              <span class="text-h4 font-weight-black">{{ projectedTotal }}%</span>
            </div>
          </v-alert>
        </v-card-text>

        <v-card-actions class="pa-4">
          <v-spacer></v-spacer>
          <v-btn variant="text" @click="dialog = false">Cancel</v-btn>
          <v-btn color="primary" variant="flat" :loading="saveLoading" :disabled="projectedTotal !== 100" @click="saveAll">Save Changes</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-snackbar v-model="snackbar.show" :color="snackbar.color" location="top right">{{ snackbar.text }}</v-snackbar>
  </div>
</template>

<script setup>
const userSession = useCookie('user_session')
const weights = ref([]); const editableWeights = ref([]); const loading = ref(false); 
const dialog = ref(false); const addDialog = ref(false); const addLoading = ref(false);
const saveLoading = ref(false); const snackbar = ref({ show: false, text: '', color: 'success' });
const newCategory = ref({ category: '', weight_percentage: 0 });

const headers = [
  { title: 'CATEGORY NAME', key: 'category', align: 'start', width: '40%' },
  { title: 'WEIGHT (%)', key: 'weight_percentage', align: 'center', width: '15%' },
  { title: 'LAST UPDATED', key: 'updated_at', align: 'start', width: '25%' },
  { title: 'UPDATED BY', key: 'updated_by', align: 'end', width: '20%' },
];

// Logic: I-filter ang 'cosmetics' bago i-sum ang total
const totalWeight = computed(() => {
  return weights.value
    .filter(item => item.category.toLowerCase() !== 'cosmetics')
    .reduce((sum, item) => sum + (Number(item.weight_percentage) || 0), 0)
})

const projectedTotal = computed(() => {
  return editableWeights.value
    .filter(item => item.category.toLowerCase() !== 'cosmetics')
    .reduce((sum, item) => sum + (Number(item.weight_percentage) || 0), 0)
})

function formatDate(d) {
  if (!d) return '---';
  const date = (d.seconds || d._seconds) ? new Date((d.seconds || d._seconds) * 1000) : new Date(d);
  return isNaN(date.getTime()) ? '---' : new Intl.DateTimeFormat('en-US', { month: 'short', day: 'numeric', year: 'numeric', hour: '2-digit', minute: '2-digit' }).format(date);
}

async function fetchWeights() {
  loading.value = true;
  try { weights.value = await $fetch('http://localhost:8080/api/functional-weights'); }
  catch (e) { showSnack('Failed to load', 'error'); }
  finally { loading.value = false; }
}

function openAddDialog() { newCategory.value = { category: '', weight_percentage: 0 }; addDialog.value = true; }

async function handleAdd() {
  if (!newCategory.value.category) return showSnack('Name required', 'error');
  addLoading.value = true;
  try {
    await $fetch('http://localhost:8080/api/functional-weights', {
      method: 'POST',
      body: { ...newCategory.value, updated_by: userSession.value?.name || 'Unknown' }
    });
    showSnack('Added!', 'success'); addDialog.value = false; await fetchWeights();
  } catch (e) { showSnack('Failed', 'error'); }
  finally { addLoading.value = false; }
}

function openBatchEdit() { editableWeights.value = JSON.parse(JSON.stringify(weights.value)); dialog.value = true; }

async function saveAll() {
  if (projectedTotal.value !== 100) return;
  saveLoading.value = true;
  try {
    const promises = editableWeights.value.map(item => $fetch(`http://localhost:8080/api/functional-weights/${item.id}`, {
      method: 'PATCH', body: { weight_percentage: Number(item.weight_percentage), updated_by: userSession.value?.name || 'Admin' }
    }));
    await Promise.all(promises);
    showSnack('Updated Successfully!', 'success'); dialog.value = false; await fetchWeights();
  } catch (e) { showSnack('Failed to save changes', 'error'); }
  finally { saveLoading.value = false; }
}

function showSnack(t, c = 'success') { snackbar.value = { show: true, text: t, color: c }; }
onMounted(fetchWeights);
</script>

<style scoped>
.max-width-container { max-width: 1100px; margin: 0 auto; padding-top: 24px; }
.custom-table :deep(thead th) { background-color: #f8f9fa !important; font-weight: 800 !important; }
.no-spinner-centered :deep(input) { text-align: center; }
/* Remove arrow buttons from numeric input */
.no-spinner-centered :deep(input::-webkit-outer-spin-button),
.no-spinner-centered :deep(input::-webkit-inner-spin-button) {
  -webkit-appearance: none; margin: 0;
}
</style>