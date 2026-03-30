<script setup>
import { ref } from 'vue'
import AlertBox from './components/AlertBox.vue';

const alerts = [
  {
    mensaje: 'Operación exitosa',
    tipo: 'success',
  },
  {
    mensaje: 'Operación fallida',
    tipo: 'error'
  },
  {
    mensaje: 'Información importante',
    tipo: 'info'
  }
]

const cantidad = ref(1)

const cantidadDeAlertas = (cantidad) => {
  // slice(0, 3) -> indices 0,1,2
  return alerts.slice(0, cantidad)
}
</script>

<template>
  <main>
    <h1>AlertBox</h1>

    <TransitionGroup name="alert">
      <AlertBox v-for="alert in cantidadDeAlertas(cantidad)" :key="alert.tipo" :mensaje="alert.mensaje"
        :tipo="alert.tipo" />
    </TransitionGroup>


    <div class="buttons">
      <button @click="cantidad++" :disabled="cantidad >= alerts.length">Agregar alerta</button>
      <button @click="cantidad--" :disabled="cantidad < 1">Quitar alerta</button>
    </div>
  </main>
</template>

<style scoped>
.alert-move,
/* apply transition to moving elements */
.alert-enter-active,
.alert-leave-active {
  transition: all 0.5s ease;
}

.alert-enter-from,
.alert-leave-to {
  opacity: 0;
  transform: translateX(30px);
}

/* ensure leaving items are taken out of layout flow so that moving
   animations can be calculated correctly. */
.alert-leave-active {
  position: absolute;
}
</style>
