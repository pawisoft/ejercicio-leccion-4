
<template>
  <div id="app">
    <h1>🎉 Centro de Eventos</h1>

    <!-- 1. Formulario de búsqueda -->
    <form @submit.prevent="buscar">
      <input
        type="text"
        v-model="query"
        placeholder="Buscar..."
        @keyup.enter="buscar"
        @keydown.esc="limpiar"
      />
      <button type="submit">Buscar</button>
    </form>
    <p v-if="resultado">{{ resultado }}</p>
    <p v-else>Sin resultados</p>

    <!-- 2. Tarjetas clicables -->
    <section @click.capture="logCaptura('contenedor')">
      <h2>Tarjetas</h2>
      <div
        v-for="tarjeta in tarjetas"
        :key="tarjeta.id"
        class="tarjeta"
        @click="seleccionarTarjeta(tarjeta.id)"
      >
        <p>Tarjeta {{ tarjeta.id }}</p>
        <button @click.stop="marcarFavorito(tarjeta.id)">Favorito</button>
      </div>
    </section>

    <!-- 3. Panel acción única -->
    <div>
      <h2>Acción única</h2>
      <button
        @click.once="mostrarTips"
        :disabled="tipsMostrados"
      >
        {{ tipsMostrados ? "Tips mostrados" : "Mostrar tips" }}
      </button>
      <p v-if="tipsMostrados">✔ Aquí van los tips...</p>
    </div>

    <!-- 4. Caja scrollable -->
    <div
      class="scroll-box"
      @scroll.passive="onScroll"
    >
      <div v-for="n in 30" :key="n">Elemento {{ n }}</div>
    </div>
    <p>Scroll: {{ scrollPos }} px</p>

    <!-- 5. Enlace bloqueado -->
    <a href="https://example.com" @click.prevent="abrirModalInfo">
      Abrir información
    </a>

    <!-- 6. Registro de eventos -->
    <div class="log">
      <h2>Registro de eventos</h2>
      <ul>
        <li v-for="(evento, index) in logEventos" :key="index">
          {{ evento }}
        </li>
      </ul>
      <button @click="limpiarLog">Limpiar registro</button>
    </div>
    <!-- ... resto de módulos ... -->

    <!-- Tarjetas -->
    <section @click.capture="logCaptura('contenedor')">
      <h2>Tarjetas</h2>
      <Tarjeta
        v-for="tarjeta in tarjetas"
        :key="tarjeta.id"
        :id="tarjeta.id"
        @seleccionar="seleccionarTarjeta"
        @favorito="marcarFavorito"
      />
    </section>

    <!-- Modal -->
    <Modal v-if="mostrarModal" @cerrar="mostrarModal = false">
      <p>ℹ Información importante en modal.</p>
    </Modal>
  </div>
</template>






<script>

import Tarjeta from "./components/Tarjeta.vue";
import Modal from "./components/Modal.vue";

export default {
  name: "App",
  data() {
    return {
      query: "",
      resultado: "",
      tarjetas: [{ id: 1 }, { id: 2 }, { id: 3 }],
      tipsMostrados: false,
      scrollPos: 0,
      logEventos: [],
      mostrarModal: false,
    };
  },
  methods: {
    // --- Formulario ---
    buscar() {
      this.resultado = this.query ? `Resultado: ${this.query}` : "Sin resultados";
      this.addLog("buscar");
    },
    limpiar() {
      this.query = "";
      this.resultado = "";
      this.addLog("limpiar");
    },

    // --- Tarjetas ---
    seleccionarTarjeta(id) {
      this.addLog(`click tarjeta ${id}`);
    },
    marcarFavorito(id) {
      this.addLog(`favorito ${id}`);
    },
    logCaptura(origen) {
      this.addLog(`captura en ${origen}`);
    },

    // --- Acción única ---
    mostrarTips() {
      this.tipsMostrados = true;
      this.addLog("mostrarTips");
    },

    // --- Scroll ---
    onScroll(event) {
      this.scrollPos = event.target.scrollTop;
      this.addLog(`scroll: ${this.scrollPos}px`);
    },

    // --- Enlace bloqueado ---
    abrirModalInfo() {
      this.mostrarModal = true;
      this.addLog("abrirModalInfo");
    },

    // --- Registro ---
    addLog(evento) {
      this.logEventos.unshift(evento);
      if (this.logEventos.length > 10) {
        this.logEventos.pop();
      }
    },
    limpiarLog() {
      this.logEventos = [];
    },
  },
};
</script>

<style>
#app {
  font-family: sans-serif;
  padding: 20px;
}
.tarjeta {
  border: 1px solid #ccc;
  padding: 10px;
  margin: 5px;
}
.scroll-box {
  border: 1px solid #333;
  height: 200px;
  overflow: auto;
  margin: 10px 0;
}
.log {
  margin-top: 20px;
}
.modal {
  background: #eee;
  border: 1px solid #333;
  padding: 20px;
  margin-top: 10px;
}
</style>