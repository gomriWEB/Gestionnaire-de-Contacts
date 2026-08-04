<script setup>
import ContactItem from './ContactItem.vue'

defineProps({
  contacts: {
    type: Array,
    required: true
  },
  loading: {
    type: Boolean,
    default: false
  },
  error: {
    type: String,
    default: ''
  }
})

defineEmits(['edit', 'delete'])
</script>

<template>
  <section class="panel list-panel">
    <h2>Liste des contacts</h2>

    <p v-if="loading" class="state-text">Chargement des contacts...</p>
    <p v-else-if="error" class="message error">{{ error }}</p>
    <p v-else-if="contacts.length === 0" class="state-text">
      Aucun contact pour le moment.
    </p>

    <div v-else class="table-wrapper">
      <table>
        <thead>
          <tr>
            <th>Nom</th>
            <th>Email</th>
            <th>Telephone</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          <ContactItem
            v-for="contact in contacts"
            :key="contact.id"
            :contact="contact"
            @edit="$emit('edit', contact)"
            @delete="$emit('delete', contact)"
          />
        </tbody>
      </table>
    </div>
  </section>
</template>
