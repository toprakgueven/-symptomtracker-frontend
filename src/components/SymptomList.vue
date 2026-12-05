<template>
  <h3>{{ title }}</h3>

  <div>
    <input
        v-model="bezeichnungField"
        placeholder="Bezeichnung"
        type="text"
    />
    <input
        v-model="staerkeField"
        placeholder="Stärke (1-10)"
        type="number"
        min="1"
        max="10"
        @keyup.enter="save()"
    />
    <button type="button" @click="save()">
      {{ editingId !== null ? 'Änderungen speichern' : 'Speichern' }}
    </button>

    <button
        v-if="editingId !== null"
        type="button"
        @click="resetForm()"
    >
      Abbrechen
    </button>
  </div>

  <!-- Filter -->
  <div class="filter-container">
    <input
        v-model="searchField"
        placeholder="Symptom suchen..."
        type="text"
    />

    <select v-model="strengthFilter">
      <option :value="null">Alle Stärken</option>

      <option
          v-for="n in 10"
          :key="n"
          :value="n"
      >
        Stärke {{ n }}
      </option>
    </select>

    <button type="button" @click="resetFilters()">
      Filter zurücksetzen
    </button>
  </div>

  <div>
    <table>
      <thead>
      <tr>
        <th>Bezeichnung</th>
        <th>Stärke</th>
        <th>Aktionen</th>
      </tr>
      </thead>

      <tbody>
      <tr v-if="filteredItems.length === 0">
        <td colspan="3">
          {{ items.length === 0
            ? 'Keine Symptome vorhanden'
            : 'Keine passenden Symptome vorhanden' }}
        </td>
      </tr>

      <tr v-for="item in filteredItems" :key="item.id">
        <td>{{ item.bezeichnung }}</td>
        <td>{{ item.staerke }}</td>
        <td>
          <button
              type="button"
              class="edit-button"
              @click="editSymptom(item)"
          >
            Bearbeiten
          </button>

          <button
              type="button"
              class="delete-button"
              @click="deleteSymptom(item.id)"
          >
            Löschen
          </button>
        </td>
      </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, computed } from 'vue'
import axios from 'axios'
import type { AxiosResponse } from 'axios'
import type { Ref } from 'vue'

type Symptom = {
  id?: number
  bezeichnung: string
  staerke: number
}

defineProps<{
  title: string
}>()

const items: Ref<Symptom[]> = ref([])
const bezeichnungField = ref('')
const staerkeField = ref(1)
const editingId = ref<number | null>(null)

// Filter
const searchField = ref('')
const strengthFilter = ref<number | null>(null)

// Symptome filtern
const filteredItems = computed(() => {
  return items.value.filter(item => {
    const matchesName = item.bezeichnung
        .toLowerCase()
        .includes(searchField.value.trim().toLowerCase())

    const matchesStrength =
        strengthFilter.value === null ||
        item.staerke === strengthFilter.value

    return matchesName && matchesStrength
  })
})

// Filter zurücksetzen
function resetFilters() {
  searchField.value = ''
  strengthFilter.value = null
}

// Symptome laden
async function loadSymptoms() {
  const baseUrl = import.meta.env.VITE_BACKEND_BASE_URL
  const endpoint = baseUrl + '/symptoms'

  const response: AxiosResponse = await axios.get(endpoint)
  items.value = response.data
}

// Formular zurücksetzen
function resetForm() {
  bezeichnungField.value = ''
  staerkeField.value = 1
  editingId.value = null
}

// Symptom zum Bearbeiten auswählen
function editSymptom(item: Symptom) {
  if (item.id === undefined) return

  editingId.value = item.id
  bezeichnungField.value = item.bezeichnung
  staerkeField.value = item.staerke
}

// Symptom speichern oder bearbeiten
async function save() {
  if (bezeichnungField.value.trim() === '') {
    alert('Bitte eine Bezeichnung eingeben.')
    return
  }

  const staerke = Number(staerkeField.value)

  if (!Number.isInteger(staerke) || staerke < 1 || staerke > 10) {
    alert('Bitte eine Stärke zwischen 1 und 10 eingeben.')
    return
  }

  const baseUrl = import.meta.env.VITE_BACKEND_BASE_URL
  const endpoint = baseUrl + '/symptoms'

  const data: Symptom = {
    bezeichnung: bezeichnungField.value.trim(),
    staerke: staerke
  }

  try {
    if (editingId.value !== null) {
      // Vorhandenes Symptom bearbeiten
      const response: AxiosResponse = await axios.put(
          endpoint + '/' + editingId.value,
          data
      )

      items.value = items.value.map(item =>
          item.id === editingId.value ? response.data : item
      )
    } else {
      // Neues Symptom speichern
      const response: AxiosResponse = await axios.post(endpoint, data)
      items.value.push(response.data)
    }

    resetForm()
  } catch (error) {
    console.error(error)
    alert('Das Symptom konnte nicht gespeichert werden.')
  }
}

// Symptom löschen
async function deleteSymptom(id?: number) {
  if (id === undefined) return

  if (!confirm('Möchtest du dieses Symptom wirklich löschen?')) {
    return
  }

  const baseUrl = import.meta.env.VITE_BACKEND_BASE_URL

  try {
    await axios.delete(baseUrl + '/symptoms/' + id)

    items.value = items.value.filter(item => item.id !== id)

    if (editingId.value === id) {
      resetForm()
    }
  } catch (error) {
    console.error(error)
    alert('Das Symptom konnte nicht gelöscht werden.')
  }
}

// Symptome beim Öffnen der Seite laden
onMounted(async () => {
  await loadSymptoms()
})
</script>

<style scoped>
:global(body) {
  font-family: Arial, sans-serif;
  background-color: #f1f5f9;
  color: #1e293b;
  margin: 0;
  padding: 30px;
}

h3 {
  text-align: center;
  color: #1e3a5f;
  font-size: 26px;
}

input,
select {
  padding: 10px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-size: 14px;
  background-color: white;
}

input[type="number"] {
  width: 70px;
}

button {
  background-color: #2563eb;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 10px 15px;
  cursor: pointer;
  font-size: 14px;
  margin: 4px;
}

button:hover {
  opacity: 0.8;
}

table {
  width: 100%;
  max-width: 800px;
  margin: 20px auto;
  border-collapse: collapse;
  background-color: white;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 4px 12px #00000015;
}

th {
  background-color: #2563eb;
  color: white;
}

th,
td {
  padding: 15px;
  text-align: center;
  border-bottom: 1px solid #e2e8f0;
}

tbody tr:nth-child(even) {
  background-color: #f8fafc;
}

tbody tr:hover {
  background-color: #eff6ff;
}

.edit-button {
  background-color: #dcfce7;
  color: #15803d;
}

.delete-button {
  background-color: #fee2e2;
  color: #b91c1c;
}

.filter-container {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 25px 0;
  justify-content: center;
  align-items: center;
}

.filter-container button {
  background-color: #e2e8f0;
  color: #334155;
}

div {
  text-align: center;
}
</style>