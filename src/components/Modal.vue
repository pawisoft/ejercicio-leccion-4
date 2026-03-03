<template>
  <div class="modal">
    <div class="modal-content">
      <slot>
        <p>ℹ Información importante en modal.</p>
      </slot>
      <button @click="$emit('cerrar')">Cerrar</button>
    </div>
  </div>
</template>

<script>
export default {
  name: "Modal",
  emits: ["cerrar"],
};
</script>

<style>
.modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0,0,0,0.5);
  display: flex;
  align-items: center;
  justify-content: center;
}
.modal-content {
  background: #fff;
  padding: 20px;
  border-radius: 4px;
}
</style>