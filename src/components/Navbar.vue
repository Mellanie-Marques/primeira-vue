<script setup>
const menus = [
  { id: 1, nome: "Home" },
  { id: 2, nome: "Sobre" },
  { id: 3, nome: "Contato" },
];
</script>

<template>
  <nav>
    <span>Tutorial Vue</span>
    <ul>
      <li v-for="menu in menus" :key="menu.id">
        <a href="#">{{ menu.nome }}</a>
      </li>
    </ul>
  </nav>
</template>

<style scoped>
nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 5px;
  background-color: #479b94;
  color: white;
}
ul {
  list-style: none;
  display: flex;
  gap: 15px;
}
ul li a {
  color: white;
  text-decoration: none;
}
</style>
