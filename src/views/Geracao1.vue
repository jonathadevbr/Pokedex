<script setup>
import { onMounted, ref } from 'vue';

//Variavel para exibir o carregamento
let carregamento = ref(true);

//Vetor contendo os pokémons
let vetor = ref([]);

//Varável para armazenar o termo da pesquisa
let termoPesquisa = ref('');

///async funciona para estrutura ser assíncrona e esperar o carregamento
onMounted(async () => {
    for (let indice = 1; indice <= 151; indice++) {
        //await travamento para esperar o retorno dos dados do fetch
        let requisicao = await fetch('https://pokeapi.co/api/v2/pokemon/' + indice)
        let pokemon = await requisicao.json();
        vetor.value.push(pokemon);
    }
    carregamento.value = false;
})

//Função para pesquisar os pokémons
function pesquisar() {
    //filter percorre o vetor e retorna os elementos que atendem a condição
    //includes verifica se o termo está contido na string
    //toLowerCase converte tudo para minúsculo
    return vetor.value.filter(obj => obj.name.toLowerCase().includes(termoPesquisa.value.toLowerCase()))
}
</script>

<template>

    <div class="carregamento">
        <img src="../assets/carregamento.gif" v-if="carregamento">
    </div>

    <!-- Filtragem -->
    <div class="row">
        <div class="col-12">
            <input v-model="termoPesquisa" type="text" placeholder="Qual pokémon você procura?"
                class="form-control pesquisa">
                
                <p v-if="pesquisar().length == 0">Não foi encontrado nenhum Pokémon</p>
                <p v-if="pesquisar().length == 1">Foi encontrado apenas um Pokémon</p>
                <p v-else >Foram encontrados {{ pesquisar().length }} Pokémons</p>
        </div>
    </div>


    <!-- Listagem -->
    <main class="container" v-if="!carregamento">
        <div class="row">
            <div class="col-12 col-sm-6 col-md4 col-lg-3" v-for="v in pesquisar()">
                <div class="card" :class="v.types[0].type.name">
                    <img :src="v.sprites.front_default">
                    <p>{{ v.name }}</p>
                </div>
            </div>
        </div>
    </main>
</template>