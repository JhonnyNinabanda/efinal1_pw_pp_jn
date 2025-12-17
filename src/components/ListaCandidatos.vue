<template>
  <div class="card">
    <h2>Lista de Candidatos</h2>

    <ul>
      <li v-for="(candidato, index) in candidatos" :key="index">
        {{ candidato.titulo }} {{ candidato.nombre }}
        {{ candidato.apellido }} - {{ candidato.email }} -
        {{ candidato.telefono }}
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  props: {
    candidatos: {
      type: Array,
      required: true
    }
  }
};
</script>

<style scoped>
.card {
  padding: 20px;
  border: 1px solid #ccc;
  width: 400px;
}
</style>
