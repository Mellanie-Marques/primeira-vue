<script setup>
import { ref, onMounted } from "vue";

const pessoas = ref([]);

const buscaTodosUsuarios = async () => {
  try {
    const resposta = await fetch("https://jsonplaceholder.typicode.com/users");
    const json = await resposta.json();
    console.log("Todos os usuários:", json);
    pessoas.value = json.map((user, index) => ({
      id: user.id,
      avatar: `https://i.pravatar.cc/150?img=${index + 1}`,
      first_name: user.name.split(" ")[0],
      last_name: user.name.split(" ")[1] || "",
      email: user.email,
    }));
  } catch (error) {
    console.error("Erro ao buscar usuários:", error);
  }
};

const vEmail = {
  created(el, biding) {
    el.innerHTML = `<a href='mailto:${biding.email}'>${biding.email}</a>`;
  },
};

onMounted(() => {
  buscaTodosUsuarios();
});
</script>

<template>
  <div class="lista-pessoas">
    <h2>Lista de Usuários</h2>
    <div class="pessoas-container">
      <div v-for="p in pessoas" :key="p.id" class="perfil">
        <h3 v-if="p.first_name === 'Nicholas'" class="gerente">Gerente</h3>
        <h3 v-else-if="p.first_name === 'Chelsea'" class="supervisor">
          Supervisor
        </h3>
        <h3 v-else class="operacional">Operacional</h3>
        <img :src="p.avatar" alt="Perfil" />
        <strong>{{ p.first_name + " " + p.last_name }}</strong>
        <span style="font-size: 10px" v-email="p.email"></span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.lista-pessoas {
  padding: 20px;
}

h2 {
  text-align: center;
  margin-bottom: 20px;
}

h3 {
  color: #53a781;
}

h3.gerente {
  color: #53a781;
}

h3.supervisor {
  color: rgb(205, 174, 218);
}

h3.operacional {
  color: rgb(111, 151, 236);
}

.pessoas-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.perfil {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background-color: #f9f9f9;
}

.perfil img {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  margin-bottom: 10px;
}

.perfil strong {
  text-align: center;
  margin-bottom: 5px;
}

.perfil span {
  text-align: center;
  font-size: 0.9em;
  color: #666;
}
</style>
