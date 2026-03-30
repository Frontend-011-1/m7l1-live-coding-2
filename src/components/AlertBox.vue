<script setup>
import { Icon } from '@iconify/vue';

const props = defineProps({
  mensaje: String,
  tipo: {
    validator(value, props) {
      // valor de la prop debe coincidir con uno de los valores indicados
      return ['success', 'error', 'info'].includes(value)
    }
  }
})

const getIcon = () => {
  switch (props.tipo) {
    case 'success':
      return 'lucide:circle-check'
    case 'error':
      return 'lucide:circle-x'
    case 'info':
      return 'lucide:glasses'
  }
}
</script>

<template>
  <div class="alert" :class="`alert--${tipo}`">
    <div class="alert__header">
      <!-- TODO: definir qué iconos mostrar -->
      <Icon :icon="getIcon()" class="alert__icon" />
      <h2 class="alert__title">{{ mensaje }}</h2>
    </div>
  </div>
</template>

<style scoped>
.alert {
  padding: 0.5rem 1rem;
  margin: 10px;
  border-radius: 10px;
}

.alert__header {
  display: flex;
  align-items: center;
  gap: 0.6rem;
}

.alert__icon {
  width: 30px;
  height: 30px;
}

.alert__title {
  font-size: 1.3rem;
  font-weight: 500;
}

.alert--success {
  background-color: rgba(0, 128, 0, 0.167);
  color: rgb(0, 66, 0);
}

.alert--error {
  background-color: rgba(255, 0, 0, 0.167);
  color: rgb(109, 0, 0);
}

.alert--info {
  background-color: rgba(0, 255, 255, 0.16);
  color: rgb(0, 94, 94);
}
</style>