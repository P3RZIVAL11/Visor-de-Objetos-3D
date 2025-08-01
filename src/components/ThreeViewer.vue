<template>
  <div ref="container" class="viewer"></div>
  <input type="file" @change="handleTextureUpload" />
</template>

<script setup>
import * as THREE from 'three'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import { onMounted, ref } from 'vue'

const container = ref(null)
let scene, camera, renderer, controls, model

onMounted(() => {
  initScene()
  animate()
})

function initScene() {
  // Verifica que el div está disponible
  if (!container.value) {
    console.error('Container no definido')
    return
  }

  // Crear escena
  scene = new THREE.Scene()
  scene.background = new THREE.Color(0xffffff)

  // Crear cámara
  camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 100)
  camera.position.set(0, 2, 5)

  // Crear renderizador
  renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setSize(window.innerWidth, window.innerHeight)
  container.value.appendChild(renderer.domElement)

  // Luz
  const light = new THREE.DirectionalLight(0xffffff, 1)
  light.position.set(2, 2, 2)
  scene.add(light)

  // Controles
  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.dampingFactor = 0.05

  // Cargar modelo
  const loader = new GLTFLoader()
 loader.load('/models/Taza2.glb', gltf => {
  model = gltf.scene
  scene.add(model)
}, undefined, error => {
  console.error('Error cargando modelo:', error)
})



}



function animate() {
  requestAnimationFrame(animate)
  controls?.update()
  renderer.render(scene, camera)
}

function handleTextureUpload(event) {
  const file = event.target.files[0]
  if (!file) return

  const reader = new FileReader()
  reader.onload = function (e) {
    const texture = new THREE.TextureLoader().load(e.target.result, () => {
      applyTextureToModel(texture)
    })
  }
  reader.readAsDataURL(file)
}

function applyTextureToModel(texture) {
  if (!model) return

  model.traverse(child => {
    if (child.isMesh && child.name === 'Cylinder') {
      if (Array.isArray(child.material)) {
        child.material.forEach(mat => {
          if (mat.name === 'Material_Coraje') {
            mat.map = texture
            mat.needsUpdate = true
          }
        })
      } else if (child.material.name === 'Material_Coraje') {
        child.material.map = texture
        child.material.needsUpdate = true
      }
    }
  })
}
</script>

<style scoped>
.viewer {
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  position: relative;
}

input[type="file"] {
  position: absolute;
  top: 20px;
  left: 20px;
  z-index: 10;
}
</style>
