<script setup lang="ts">
defineProps(['lista', 'excluir', 'editar'])
</script>

<template>
    <table class="table">
        <thead>
            <tr>
                <th>Nome</th>
                <th>Email</th>
                <th>Cargo</th>
                <th>Salario</th>
                <th>Ações</th>
            </tr>
        </thead>
        <tbody>
            <tr v-for="fun in lista">
                <td>{{ fun.nome }}</td>
                <td>{{ fun.email }}</td>
                <td>{{ fun.cargo }}</td>
                <td>{{ fun.salario }}</td>
                <td>
                    <button @click="excluir(fun)" class="btn btn-danger">
                        Excluir
                    </button>
                    <button @click="editar(fun)" class="btn btn-warning">
                        Editar
                    </button>
                </td>
            </tr>
        </tbody>
    </table>
</template>