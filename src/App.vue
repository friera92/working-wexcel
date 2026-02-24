<script setup lang="ts">
import { ref } from 'vue'
import Alert from './Alert.vue'

const fileInput = ref<HTMLInputElement | null>(null)
const response = ref(null)
const filename = ref('')
const size = ref(0)
const content_type = ref('')

const alerta = ref(null)

const disabled = ref(false)

const handleUpload = async () => {
  if (!fileInput.value.files.length) {
    mostrarError("Selecciona un archivo");
    return
  }

  const formData = new FormData();
  formData.append("file", fileInput.value.files[0]);

  try {
    const res = await fetch("http://127.0.0.1:8000/upload-excel/", {
      method: "POST",
      body: formData,
    });
    response.value = await res.json();
    if (response.value) {
      filename.value = response.value.filename
      size.value = response.value.size
      content_type.value = response.value.content_type
      mostrarExito()
    }
  } catch (error) {
    console.error(error);
    mostrarError("Error al subir el archivo");
  }
};

const mostrarExito = () => {
  alerta.value.show("Archivo subido con éxito!", "success")
}

const mostrarError = (msg) => {
  alerta.value.show(msg, "danger")
}

</script>

<template>
  <div>
    <Alert ref="alerta" />
  </div>
  <h1 class="fw-normal fst-lighter mt-4 mb-4">Upload your excel file and left the rest to me...</h1>
  <div class="row align-items-start mt-3 fileupload boxshadow">
    <div class="col">
      <div class="input-group mb-3">
        <input type="file" class="form-control" id="excelfile" accept=".xlsx, application/vnd.ms-excel"
          ref="fileInput" />
      </div>
      <button class="btn btn-primary" :disabled="disabled" @click="handleUpload">Upload my file</button>
    </div>
  </div>
  <div class="row mt-5">
    <div class="card p-0 boxshadow">
      <div class="card-header">
        <h5 class="card-title">Información básica del archivo</h5>
      </div>
      <div class="card-body">
        <p class="card-text"><strong>File Name:</strong> {{ filename }}</p>
        <p class="card-text"><strong>File Size:</strong> {{ size }} bytes</p>
        <p class="card-text"><strong>Content Type:</strong> {{ content_type }}</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.fileupload {
  border: solid 1px rgba(194, 194, 194, 0.436);
  border-radius: 0.5em;
  padding: 2em;
}

.boxshadow {
  box-shadow: 1px 1px 2px;
}
</style>
