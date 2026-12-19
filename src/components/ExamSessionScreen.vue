<script setup>
const props = defineProps({
  currentQuestion: { type: Object, required: true },
  currentIndex: { type: Number, required: true },
  questions: { type: Array, required: true },
  selectedAnswers: { type: Object, required: true },
  isMultiSelect: { type: Boolean, required: true },
  answeredCount: { type: Number, required: true },
  fullscreenNotice: { type: Boolean, default: false },
  fullscreenError: { type: String, default: '' },
  faceWarningOpen: { type: Boolean, default: false },
  faceWarningCount: { type: Number, default: 0 },
  faceWarningLimit: { type: Number, default: 5 },
  faceWarningClosing: { type: Boolean, default: false },
  setCameraVideo: { type: Function, required: true },
})

const emit = defineEmits(['choose-option', 'move-to', 'finish', 'resume-fullscreen'])

function isAnswered(question) {
  return (props.selectedAnswers[question.questionNumber] ?? []).length > 0
}

function hasSelection(optionKey) {
  return (props.selectedAnswers[props.currentQuestion.questionNumber] ?? []).includes(optionKey)
}
</script>

<template>
  <main class="exam-layout">
    <section class="question-column">
      <div class="question-topline">
        <div class="question-count"><span>QUESTION</span><strong>{{ String(currentIndex + 1).padStart(2, '0') }}</strong><span>OF {{ String(questions.length).padStart(2, '0') }}</span></div>
        <span class="question-type">{{ isMultiSelect ? 'SELECT ALL THAT APPLY' : 'SINGLE ANSWER' }}</span>
      </div>
      <div class="progress-track" role="progressbar" :aria-valuenow="currentIndex + 1" :aria-valuemax="questions.length" aria-label="Exam progress">
        <span :style="{ width: `${((currentIndex + 1) / questions.length) * 100}%` }"></span>
      </div>
      <article class="question-content" :key="currentQuestion.questionNumber">
        <div class="question-number">{{ String(currentQuestion.questionNumber).padStart(2, '0') }} <span>/ ITEM</span></div>
        <h1>{{ currentQuestion.question }}</h1>
        <p class="selection-hint">{{ isMultiSelect ? 'Choose every answer that applies.' : 'Choose the best answer.' }}</p>
        <div class="option-list">
          <label
            v-for="(optionText, optionKey) in currentQuestion.options"
            :key="optionKey"
            class="option-row"
            :class="{ 'option-selected': hasSelection(optionKey) }"
          >
            <input
              :type="isMultiSelect ? 'checkbox' : 'radio'"
              :name="`question-${currentQuestion.questionNumber}`"
              :checked="hasSelection(optionKey)"
              @change="emit('choose-option', optionKey)"
            />
            <span class="option-control" aria-hidden="true"><span></span></span>
            <span class="option-key">{{ optionKey }}</span>
            <span class="option-text">{{ optionText }}</span>
          </label>
        </div>
      </article>
      <div class="question-footer">
        <button class="text-button" type="button" :disabled="currentIndex === 0" @click="emit('move-to', currentIndex - 1)">
          <span aria-hidden="true">←</span> Previous
        </button>
        <span class="autosave-note"><span class="save-check">✓</span> Response saved automatically</span>
        <button v-if="currentIndex < questions.length - 1" class="next-button" type="button" @click="emit('move-to', currentIndex + 1)">
          Next question <span aria-hidden="true">→</span>
        </button>
        <button v-else class="next-button submit-button" type="button" @click="emit('finish')">Finish exam <span aria-hidden="true">↗</span></button>
      </div>
    </section>

    <aside class="exam-aside">
      <div class="camera-panel">
        <div class="panel-heading"><span>CAMERA CHECK</span><span class="camera-live"><i></i> LIVE</span></div>
        <video :ref="setCameraVideo" autoplay muted playsinline aria-label="Your camera preview"></video>
        <div class="camera-caption"><span>Camera active</span><span class="camera-lock" aria-label="Video stays on this device">LOCAL</span></div>
      </div>
      <div class="question-map">
        <div class="panel-heading"><span>QUESTION MAP</span><span class="map-count">{{ answeredCount }} / {{ questions.length }} DONE</span></div>
        <div class="map-grid">
          <button
            v-for="(question, index) in questions"
            :key="question.questionNumber"
            type="button"
            class="map-item"
            :class="{ 'map-current': currentIndex === index, 'map-answered': isAnswered(question) }"
            :aria-label="`Go to question ${index + 1}${isAnswered(question) ? ', answered' : ', unanswered'}`"
            :aria-current="currentIndex === index ? 'step' : undefined"
            @click="emit('move-to', index)"
          >{{ String(index + 1).padStart(2, '0') }}</button>
        </div>
        <p v-if="questions.length > 30" class="map-scroll-hint">SCROLL FOR QUESTIONS 31–{{ questions.length }}</p>
        <div class="map-legend"><span><i class="legend-current"></i> Current</span><span><i class="legend-answered"></i> Answered</span><span><i class="legend-empty"></i> Unanswered</span></div>
      </div>
      <div class="exam-reminder"><span aria-hidden="true">⌁</span><p>Take a breath. Your progress is saved as you go.</p></div>
    </aside>
    <div v-if="fullscreenNotice || faceWarningOpen" class="fullscreen-modal-backdrop">
      <section
        class="fullscreen-modal"
        :class="{ 'face-warning-modal': !fullscreenNotice }"
        role="alertdialog"
        aria-modal="true"
        aria-labelledby="fullscreen-title"
        aria-describedby="fullscreen-description"
      >
        <template v-if="fullscreenNotice">
          <div class="eyebrow"><span class="eyebrow-line"></span> SESSION PAUSED</div>
          <h2 id="fullscreen-title">Close the exam?</h2>
          <p id="fullscreen-description">You left fullscreen. Close this session or return to fullscreen to continue.</p>
          <p v-if="fullscreenError" class="fullscreen-error" role="alert">{{ fullscreenError }}</p>
          <div class="fullscreen-modal-actions">
            <button class="fullscreen-exit-action" type="button" @click="emit('finish')">Yes, close exam</button>
            <button class="primary-button" type="button" @click="emit('resume-fullscreen')">No, return to fullscreen</button>
          </div>
        </template>
        <template v-else>
          <div class="eyebrow"><span class="eyebrow-line"></span> FACE CHECK WARNING</div>
          <h2 id="fullscreen-title">Face not detected</h2>
          <p id="fullscreen-description">Warning {{ faceWarningCount }} of {{ faceWarningLimit }}. Center your face in the camera to continue.</p>
          <p v-if="faceWarningClosing" class="fullscreen-error" role="alert">The warning limit has been reached. This exam is closing.</p>
          <div class="fullscreen-modal-actions">
            <button class="fullscreen-exit-action" type="button" @click="emit('finish')">Close exam</button>
          </div>
        </template>
      </section>
    </div>
  </main>
</template>