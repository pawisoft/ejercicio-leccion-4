<template>
  <div class="tarjeta" @click="seleccionarTarjeta">
    <p>Tarjeta {{ id }}</p>
    <button @click.stop="marcarFavorito">Favorito</button>
  </div>
</template>

<script>
export default {
  name: "Tarjeta",
  props: {
    id: {
      type: Number,
      required: true,
    },
  },
  emits: ["seleccionar", "favorito"],
  methods: {
    seleccionarTarjeta() {
      this.$emit("seleccionar", this.id);
    },
    marcarFavorito() {
      this.$emit("favorito", this.id);
    },
  },
};
</script>

<style>
.tarjeta {
  border: 1px solid #ccc;
  padding: 10px;
  margin: 5px;
  cursor: pointer;
}
</style>