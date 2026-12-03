<template>
  <h3>{{ title }}</h3>

  <div>
    <input
        v-model="bezeichnungField"
        placeholder="Bezeichnung"
        type="text"
    >
    <input
        v-model="staerkeField"
        placeholder="Stärke (1-10)"
        type="number"
        min="1"
        max="10"
        @keyup.enter="save()"
    >
    <button type="button" @click="save()">
      Speichern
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
      <tr v-if="items.length === 0">
        <td colspan="3">Keine Symptome vorhanden</td>
      </tr>

      <tr v-for="item in items" :key="item.id">
        <td>{{ item.bezeichnung }}</td>
        <td>{{ item.staerke }}</td>
        <td>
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
import { ref, onMounted } from 'vue'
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

// Symptome laden
async function loadSymptoms() {
  const baseUrl = import.meta.env.VITE_BACKEND_BASE_URL
  const endpoint = baseUrl + '/symptoms'

  const response: AxiosResponse = await axios.get(endpoint)
  items.value = response.data
}

// Neues Symptom speichern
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
    const response: AxiosResponse = await axios.post(endpoint, data)
    items.value.push(response.data)

    bezeichnungField.value = ''
    staerkeField.value = 1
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
h3 {
  text-align: center;
}

table {
  margin-left: auto;
  margin-right: auto;
}

th,
td {
  padding: 8px 15px;
}

button {
  color: blue;
  cursor: pointer;
}

.delete-button {
  color: red;
}
</style>