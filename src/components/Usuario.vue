<script setup>
import {
  ref,
  reactive,
  onMounted,
  onBeforeMount,
  onUpdated,
  onBeforeUpdate,
  onUnmounted,
  onBeforeUnmount,
  computed,
  watch,
  watchEffect,
} from "vue";

//const nome = ref("Maria");
//const datanascimento = ref(0);
//const idade = ref(0);

//const pessoa = reactive({
//nome: "Maria",
//datanascimento: 0,
//});

//const pessoa = reactive({
// avatar: "",
//email: "",
//first_name: "",
//last_name: "",
//});

const pessoa = ref({
  avatar: "",
  first_name: "",
  last_name: "",
  email: "",
});
const codigoUsuario = ref(0);

const buscaInformavoes = async (id) => {
  try {
    const resposta = await fetch(
      `https://jsonplaceholder.typicode.com/users/${id}`
    );
    const json = await resposta.json();
    console.log("Dados recebidos:", json);
    return {
      avatar: `https://i.pravatar.cc/150?img=${id}`,
      first_name: json.name.split(" ")[0],
      last_name: json.name.split(" ")[1] || "",
      email: json.email,
    };
  } catch (error) {
    console.error("Erro ao buscar dados:", error);
    return null;
  }
};

//const buscarUsuario = async () => {
//console.log("Buscando usuário:", codigoUsuario.value);
//const dados = await buscaInformavoes(codigoUsuario.value);
//console.log("Dados após busca:", dados);
//console.log("Pessoa antes:", pessoa.value);
//if (dados) {
//pessoa.value = dados;
//console.log("Pessoa após atualização:", pessoa.value);
//} else {
// console.log("Nenhum dado retornado");
//}
//};

//const habilitaBotao = computed(() => {
//console.log(
//"codigoUsuario.value:",
//codigoUsuario.value,
//"tipo:",
//typeof codigoUsuario.value
//);
///return Number(codigoUsuario.value) > 0;
//});

const nomeCompleto = computed(() => {
  return pessoa.value.first_name + " " + pessoa.value.last_name;
});

watch(codigoUsuario, (novo, antigo) => {
  console.log(`codigoUsuario mudou de ${antigo} para ${novo}`);
  if (novo <= 0) {
    alert("Código inválido. Por favor, insira um código maior que zero.");
    codigoUsuario.value = 0;
  }
});

watchEffect(async () => {
  pessoa.value = await buscaInformavoes(codigoUsuario.value || 1);
});

//onBeforeMount(() => {
//console.log("Componente vai ser montado");
//});
//onMounted(async () => {
//  const dados = await buscaInformavoes();
//  if (dados) {
//    pessoa.value = dados;
//  }
//});

//onBeforeUpdate(() => {
//console.log("Componente vai ser atualizado");
//});
//onUpdated(() => {
// console.log("Componente foi atualizado");
//});
//onBeforeUnmount(() => {
//console.log("Componente vai ser desmontado");
//});
//onUnmounted(() => {
//console.log("Componente foi desmontado");
//});

//function calcularIdade() {
//idade.value = 2025 - datanascimento.value;
//}
</script>

<template>
  <form class="form">
    <label for="codigoUsuario">Código do Usuário:</label><br />
    <input
      class="input"
      type="number"
      id="codigoUsuario"
      name="codigoUsuario"
      v-model.number="codigoUsuario"
    /><br />
  </form>
  <!----<button v-bind:disabled="!habilitaBotao" @click="buscarUsuario" class="botao">
    Buscar
  </button>-->
  <div class="perfil">
    <img v-bind:src="pessoa.avatar" alt="Perfil" />
    <strong>{{ nomeCompleto }}</strong>
    <span>{{ pessoa.email }}</span>
  </div>
</template>

<style scoped>
.form {
  display: flex;
  flex-direction: column;
  width: 300px;
  margin: 20px auto;
  background-color: white;
}
.input {
  border: 1px solid #ccc;
  border-radius: 4px;
  padding: 8px;
}
p {
  text-align: center;
  font-size: 1.2em;
}
.botao {
  display: block;
  margin: 10px auto;
  padding: 10px 20px;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}
/*.botao:hover {
  background-color: #369870;
}*/
button:disabled,
button[disabled] {
  border: 1px solid #ccc;
  background-color: #ccc;
  color: white;
  cursor: default;
}
.perfil {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 20px;
}
.perfil img {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  margin-bottom: 10px;
}
</style>
