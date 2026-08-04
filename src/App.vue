<script setup>
import { onMounted, ref } from 'vue'
import ContactForm from './components/ContactForm.vue'
import ContactList from './components/ContactList.vue'

const API_URL = 'http://localhost:3000/contacts'

const contacts = ref([])
const selectedContact = ref(null)
const loading = ref(false)
const saving = ref(false)
const error = ref('')
const message = ref('')

function showMessage(text) {
  message.value = text
  window.clearTimeout(showMessage.timer)
  showMessage.timer = window.setTimeout(() => {
    message.value = ''
  }, 3000)
}

async function loadContacts() {
  loading.value = true
  error.value = ''

  try {
    const response = await fetch(API_URL)

    if (!response.ok) {
      throw new Error('Erreur API')
    }

    contacts.value = await response.json()
  } catch (apiError) {
    error.value = 'Impossible de charger les contacts.'
  } finally {
    loading.value = false
  }
}

async function saveContact(contactData) {
  saving.value = true
  error.value = ''
  message.value = ''

  try {
    if (selectedContact.value) {
      const response = await fetch(`${API_URL}/${selectedContact.value.id}`, {
        method: 'PUT',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          id: selectedContact.value.id,
          ...contactData
        })
      })

      if (!response.ok) {
        throw new Error('Erreur modification')
      }

      const updatedContact = await response.json()
      contacts.value = contacts.value.map((contact) =>
        contact.id === updatedContact.id ? updatedContact : contact
      )
      selectedContact.value = null
      showMessage('Contact modifie avec succes.')
    } else {
      const response = await fetch(API_URL, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(contactData)
      })

      if (!response.ok) {
        throw new Error('Erreur ajout')
      }

      const createdContact = await response.json()
      contacts.value = [...contacts.value, createdContact]
      showMessage('Contact ajoute avec succes.')
    }
  } catch (apiError) {
    error.value = "L'operation a echoue. Verifiez que l'API est lancee."
  } finally {
    saving.value = false
  }
}

function editContact(contact) {
  selectedContact.value = { ...contact }
  message.value = ''
}

function cancelEdit() {
  selectedContact.value = null
}

async function deleteContact(contact) {
  const confirmed = window.confirm(`Supprimer ${contact.name} ?`)

  if (!confirmed) {
    return
  }

  error.value = ''
  message.value = ''

  try {
    const response = await fetch(`${API_URL}/${contact.id}`, {
      method: 'DELETE'
    })

    if (!response.ok) {
      throw new Error('Erreur suppression')
    }

    contacts.value = contacts.value.filter((item) => item.id !== contact.id)

    if (selectedContact.value?.id === contact.id) {
      selectedContact.value = null
    }

    showMessage('Contact supprime avec succes.')
  } catch (apiError) {
    error.value = "La suppression n'a pas marche."
  }
}

onMounted(loadContacts)
</script>

<template>
  <main class="page">
    <section class="header">
      <div>
        <p class="eyebrow">Projet Vue.js</p>
        <h1>Gestionnaire de Contacts</h1>
      </div>
      <button class="refresh-button" type="button" @click="loadContacts">
        Actualiser
      </button>
    </section>

    <p v-if="message" class="message success">{{ message }}</p>

    <section class="layout">
      <ContactForm
        :contact="selectedContact"
        :saving="saving"
        @save="saveContact"
        @cancel="cancelEdit"
      />

      <ContactList
        :contacts="contacts"
        :loading="loading"
        :error="error"
        @edit="editContact"
        @delete="deleteContact"
      />
    </section>
  </main>
</template>
