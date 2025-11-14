<script setup>
import Cabwçalho from "./components/Cabwçalho.vue";
import Navbar from "./components/Navbar.vue";
import Usuario from "./components/Usuario.vue";
import ListaUsuario from "./components/ListaUsuario.vue";
</script>

<template>
  <header>
    <Navbar v-once></Navbar>
  </header>
  <Cabwçalho />

  <main>
    <Usuario />
    <ListaUsuario />
  </main>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Verdana, Geneva, Tahoma, sans-serif;
}
header {
  line-height: 1.5;
}
</style>
