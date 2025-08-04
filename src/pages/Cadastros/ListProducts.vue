<template>

</template>

<script setup>
import {ref, onMounted} from "vue";

const products = ({
})

const create = () => {
    console.log("Criar produto com filtros:", products);
}

const getDados = () => {
    console.log("Obtendo dados dos produtos");
}
</script>