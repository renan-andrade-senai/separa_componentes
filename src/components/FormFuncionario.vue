<script setup lang="ts">
import Funcionario from '@/models/Funcionario';
import { ref } from 'vue';
import FormInput from './FormInput.vue';

const emit = defineEmits(['ordenar'])
defineProps(['salvar'])

function ordenar() {
    emit('ordenar')
}

const ordem = defineModel('ordem')
const funcionario = defineModel<Funcionario>('funcionario', {required: true})
</script>

<template>
    <form @submit.prevent="salvar">
        <FormInput label="Nome" v-model="funcionario.nome"/>
        <FormInput label="Email" v-model="funcionario.email" tipo="email"/>
        <FormInput label="Cargo" v-model="funcionario.cargo"/>
        <FormInput label="Salário" v-model="funcionario.salario" tipo="number"/>
        
        <select class="form-select mb-3" v-model="ordem" @change="ordenar">
            <option value="N">Nome</option>
            <option value="C">Cargo</option>
            <option value="S">Salário</option>
        </select>
        <button type="submit" class="btn btn-primary">Salvar</button>
    </form>
</template>