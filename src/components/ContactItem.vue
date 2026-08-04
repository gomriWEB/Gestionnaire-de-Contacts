<script setup>
defineProps({
  contact: {
    type: Object,
    required: true
  }
})

defineEmits(['edit', 'delete'])
</script>

<template>
  <tr>
    <td>{{ contact.name }}</td>
    <td>{{ contact.email }}</td>
    <td>{{ contact.phone }}</td>
    <td class="table-actions">
      <button class="edit-button" type="button" @click="$emit('edit')">
        Modifier
      </button>
      <button class="delete-button" type="button" @click="$emit('delete')">
        Supprimer
      </button>
    </td>
  </tr>
</template>
