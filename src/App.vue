<script setup lang="ts">
import { ref } from 'vue';
import type Funcionario from './models/Funcionario';
import ListaFuncionario from './components/ListaFuncionario.vue';
import FormFuncionario from './components/FormFuncionario.vue';

const funcionario = ref({} as Funcionario)
const fEdicao = ref({} as Funcionario)

const lista = ref([] as Funcionario[])

const ordem = ref('N')

function editar(fun: Funcionario) {
    fEdicao.value = fun
    funcionario.value = {...fun}
}

function salvar() {
    if (validacao()) {
        if (fEdicao.value.nome) {
            const index = lista.value.indexOf(fEdicao.value);
            if (index > -1) {
                lista.value[index] = funcionario.value
                fEdicao.value = {} as Funcionario
                funcionario.value = {} as Funcionario
            }            
        } else {
            lista.value.push(funcionario.value)
            funcionario.value = {} as Funcionario
        }
        ordenar()
    }
}

function ordenar() {
    if (ordem.value == 'N') {
        lista.value.sort((a,b) => a.nome.localeCompare(b.nome))
    } else if (ordem.value == 'C') {
        lista.value.sort((a,b) => a.cargo.localeCompare(b.cargo))
    } else {
        lista.value.sort((a,b) => a.salario - b.salario)
    }
}

function excluir(fun :Funcionario) {
    lista.value = lista.value.filter(f => f !== fun);
}

function validacao() {
    if (!funcionario.value.nome) {
        alert('Nome não pode ser vazio')
        return false
    }
    if (!funcionario.value.cargo) {
        alert('Cargo não pode ser vazio')
        return false
    }
    if (!funcionario.value.email || !funcionario.value.email.includes('@')) {
        alert('Email inválido')
        return false
    }
    if (lista.value.some(f => funcionario.value.email == f.email && f.email != fEdicao.value.email)) {
        alert('Email já cadastrado')
        return false
    }
    if (funcionario.value.salario <= 0) {
        alert('Salario tem que ser maior que zero')
        return false
    }
    return true

}

</script>

<template>
<div class="container">
    <div class="row">
        <div class="col">
            <FormFuncionario v-model:ordem="ordem" v-model:funcionario="funcionario" @ordenar="ordenar" :salvar="salvar"/>
        </div>
    </div>
    <ListaFuncionario :lista="lista" :excluir="excluir" :editar="editar"/>
</div>
</template>

<style scoped></style>
