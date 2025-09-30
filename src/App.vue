<script setup>
//Importação dos elementos do Vue Router
import { RouterLink, RouterView } from 'vue-router';

//Importação do Bootstrap
import 'bootstrap/dist/css/bootstrap.min.css';

//Importar css
import './assets/styles.css';

//Importar componentes de navegação
import NavBar from './components/NavBar.vue';
</script>

<template>
  <!-- NavBar -->
  <NavBar />

  <!-- Rota das páginas -->
  <RouterView />
</template>
