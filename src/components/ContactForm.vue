<script setup>
import { computed, reactive, watch } from 'vue'

const props = defineProps({
  contact: {
    type: Object,
    default: null
  },
  saving: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['save', 'cancel'])

const form = reactive({
  name: '',
  email: '',
  phone: ''
})

const errors = reactive({
  name: '',
  email: '',
  phone: ''
})

const isEditing = computed(() => Boolean(props.contact))
const title = computed(() => (isEditing.value ? 'Modifier un contact' : 'Ajouter un contact'))
const buttonText = computed(() => (isEditing.value ? 'Enregistrer' : 'Ajouter'))

watch(
  () => props.contact,
  (contact) => {
    form.name = contact?.name ?? ''
    form.email = contact?.email ?? ''
    form.phone = contact?.phone ?? ''
    clearErrors()
  },
  { immediate: true }
)

function clearErrors() {
  errors.name = ''
  errors.email = ''
  errors.phone = ''
}

function validateForm() {
  clearErrors()
  let valid = true
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

  if (!form.name.trim()) {
    errors.name = 'Le nom est obligatoire.'
    valid = false
  }

  if (!form.email.trim()) {
    errors.email = "L'email est obligatoire."
    valid = false
  } else if (!emailRegex.test(form.email)) {
    errors.email = "Le format de l'email est incorrect."
    valid = false
  }

  if (!form.phone.trim()) {
    errors.phone = 'Le telephone est obligatoire.'
    valid = false
  }

  return valid
}

function submitForm() {
  if (!validateForm()) {
    return
  }

  emit('save', {
    name: form.name.trim(),
    email: form.email.trim(),
    phone: form.phone.trim()
  })

  if (!isEditing.value) {
    form.name = ''
    form.email = ''
    form.phone = ''
  }
}
</script>

<template>
  <form class="panel form-panel" @submit.prevent="submitForm">
    <h2>{{ title }}</h2>

    <label for="name">Nom</label>
    <input
      id="name"
      v-model="form.name"
      type="text"
      placeholder="Nom du contact"
    />
    <small v-if="errors.name">{{ errors.name }}</small>

    <label for="email">Email</label>
    <input
      id="email"
      v-model="form.email"
      type="email"
      placeholder="email@example.com"
    />
    <small v-if="errors.email">{{ errors.email }}</small>

    <label for="phone">Telephone</label>
    <input
      id="phone"
      v-model="form.phone"
      type="text"
      placeholder="0600000000"
    />
    <small v-if="errors.phone">{{ errors.phone }}</small>

    <div class="form-actions">
      <button class="primary-button" type="submit" :disabled="saving">
        {{ saving ? 'Envoi...' : buttonText }}
      </button>
      <button
        v-if="isEditing"
        class="secondary-button"
        type="button"
        @click="emit('cancel')"
      >
        Annuler
      </button>
    </div>
  </form>
</template>
