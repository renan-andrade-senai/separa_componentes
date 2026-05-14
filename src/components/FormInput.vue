<script setup lang="ts">
defineProps({
    label: {
        type: String,
        required: true
    },
    tipo: {
        type: String,
        default: 'text'
    }
})

const model = defineModel()
</script>

<template>
    <div class="mb-3">
        <label class="form-label">{{ label }}</label>
        <input :type="tipo" class="form-control" v-model="model">
    </div>
</template>