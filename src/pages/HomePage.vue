<template>
  <q-page padding>
  <q-page class="q-pa-md">
    <h1 class="text-h5">Početna</h1>
    <p>{{ tekst }}</p>
    <p>Ovo je početna stranica FieldLog aplikacije. Ima "/" u URL-u.</p>
    <q-btn label="Novo opažanje" to="/novo-opazanje" color="grey-9" />
  </q-page>

  </q-page>
</template>

<script setup>
import {ref} from 'vue'
import {currentUser} from '../services/auth'

const tekst = ref('')

if (currentUser.value != null) {
  tekst.value = `Dobro došli, ${currentUser.value.ime}`
} else {
  tekst.value = "Dobro došli u FieldLog"
}

</script>
