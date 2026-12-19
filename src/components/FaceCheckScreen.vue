<script setup>
defineProps({
  faceStatus: { type: String, required: true },
  setCameraVideo: { type: Function, required: true },
})

const emit = defineEmits(['cancel', 'retry'])
</script>

<template>
  <main class="check-layout">
    <section class="check-copy">
      <div class="eyebrow"><span class="eyebrow-line"></span> CAMERA CHECK</div>
      <h1>Center your face to begin<span>.</span></h1>
      <p>Keep your face in the camera view. The practice exam stays locked until a face is detected.</p>
      <button class="text-button cancel-check" type="button" @click="emit('cancel')">
        <span aria-hidden="true">←</span> Cancel camera check
      </button>
    </section>
    <section class="check-preview" aria-label="Camera preview">
      <div class="check-camera-frame">
        <div class="panel-heading"><span>LIVE CAMERA</span><span class="camera-live"><i></i> ACTIVE</span></div>
        <video :ref="setCameraVideo" autoplay muted playsinline aria-label="Your camera preview"></video>
      </div>
      <p class="privacy-note"><span aria-hidden="true">◉</span> Face detection runs on this device. Nothing is recorded or uploaded.</p>
    </section>
    <div class="face-toast" :class="{ 'face-toast-error': faceStatus === 'error' }" role="status" aria-live="polite">
      <span class="toast-mark" aria-hidden="true">{{ faceStatus === 'waiting' ? '!' : faceStatus === 'error' ? '×' : '…' }}</span>
      <div>
        <strong v-if="faceStatus === 'loading'">Preparing face check</strong>
        <strong v-else-if="faceStatus === 'waiting'">No face detected</strong>
        <strong v-else>Face check unavailable</strong>
        <p v-if="faceStatus === 'loading'">Practice simulation only. This session is not recorded.</p>
        <p v-else-if="faceStatus === 'waiting'">Center your face in the camera to begin. This session is not recorded.</p>
        <p v-else>Check your connection, then retry. This session is not recorded.</p>
        <button v-if="faceStatus === 'error'" class="toast-retry" type="button" @click="emit('retry')">Retry face check</button>
      </div>
    </div>
  </main>
</template>