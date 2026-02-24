<template>
    <transition name="fade">
        <div v-if="visible" :class="['alert', `alert-${type}`, 'alert-dismissible', 'fade', 'show']" role="alert">
            {{ message }}
            <button type="button" class="btn-close" aria-label="Close" @click="close"></button>
        </div>
    </transition>
</template>

<script setup>
import { ref } from "vue";

const props = defineProps({
    initialMessage: { type: String, default: "" },
    initialType: { type: String, default: "success" },
    duration: { type: Number, default: 3000 },
});

// Estado interno
const visible = ref(false)
const message = ref(props.initialMessage)
const type = ref(props.initialType)
let timeoutId = null

// Función para mostrar alerta
const show = (msg, alertType = "success", duration = props.duration) => {
    message.value = msg
    type.value = alertType
    visible.value = true

    clearTimeout(timeoutId)
    timeoutId = setTimeout(() => {
        visible.value = false
    }, duration)
}

// Función para cerrar manualmente
const close = () => {
    visible.value = false
    clearTimeout(timeoutId)
}

// Exponer función `show` para que el padre pueda usarla
defineExpose({ show })
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
    transition: opacity 0.3s;
}

.fade-enter-from,
.fade-leave-to {
    opacity: 0;
}
</style>