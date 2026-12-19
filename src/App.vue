<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref } from 'vue'
import CertificationCatalog from './components/CertificationCatalog.vue'
import ExamReadyScreen from './components/ExamReadyScreen.vue'
import ExamResultsScreen from './components/ExamResultsScreen.vue'
import ExamSessionScreen from './components/ExamSessionScreen.vue'
import FaceCheckScreen from './components/FaceCheckScreen.vue'
import questions from './data/questions.json'

const phase = ref('home')
const currentIndex = ref(0)
const selectedAnswers = ref({})
const selectedExamId = ref(null)
const cameraStream = ref(null)
const cameraVideo = ref(null)
const remainingSeconds = ref(90 * 60)
const startError = ref('')
const fullscreenNotice = ref(false)
const fullscreenError = ref('')
const faceStatus = ref('loading')
const faceWarningOpen = ref(false)
const faceWarningCount = ref(0)
const faceWarningLimit = 5
const faceWarningClosing = ref(false)
const questionCountPerExam = 65
const examDurationMinutes = 90
const examSessions = Array.from(
  { length: Math.floor(questions.length / questionCountPerExam) },
  (_, index) => {
    const firstQuestion = index * questionCountPerExam
    return {
      id: index + 1,
      title: `Practice Exam ${String(index + 1).padStart(2, '0')}`,
      questions: questions.slice(firstQuestion, firstQuestion + questionCountPerExam),
    }
  },
)
const unassignedQuestionCount = questions.length % questionCountPerExam
let timerId
let faceDetector
let detectionFrameId
let lastDetectionAt = 0
let faceMissingSince = null
let nextFaceWarningAt = 0
let faceWarningCloseTimer

const activeExam = computed(() => examSessions.find((exam) => exam.id === selectedExamId.value))
const activeQuestions = computed(() => activeExam.value?.questions ?? [])
const currentQuestion = computed(() => activeQuestions.value[currentIndex.value])
const isMultiSelect = computed(() => currentQuestion.value.answer.trim().length > 1)
const answeredCount = computed(
  () => Object.values(selectedAnswers.value).filter((answer) => answer.length > 0).length,
)
const missedQuestions = computed(() =>
  activeQuestions.value.filter((question) => {
    const expected = [...question.answer.toUpperCase()].sort()
    const selected = [...(selectedAnswers.value[question.questionNumber] ?? [])].sort()
    return expected.length !== selected.length || expected.some((option, index) => option !== selected[index])
  }),
)
const score = computed(() => activeQuestions.value.length - missedQuestions.value.length)
const scorePercent = computed(() => Math.round((score.value / activeQuestions.value.length) * 100))
const formattedTime = computed(() => {
  const minutes = Math.floor(remainingSeconds.value / 60)
  const seconds = remainingSeconds.value % 60
  return `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`
})

function setCameraVideo(video) {
  cameraVideo.value = video
}

function chooseOption(optionKey) {
  const questionId = currentQuestion.value.questionNumber
  const currentSelection = selectedAnswers.value[questionId] ?? []

  if (isMultiSelect.value) {
    selectedAnswers.value[questionId] = currentSelection.includes(optionKey)
      ? currentSelection.filter((key) => key !== optionKey)
      : [...currentSelection, optionKey]
    return
  }

  selectedAnswers.value[questionId] = [optionKey]
}

function openCertification() {
  phase.value = 'exams'
}

function startExam(examId) {
  selectedExamId.value = examId
  currentIndex.value = 0
  selectedAnswers.value = {}
  remainingSeconds.value = examDurationMinutes * 60
  startError.value = ''
  faceWarningCount.value = 0
  faceWarningOpen.value = false
  faceWarningClosing.value = false
  phase.value = 'ready'
}

function returnToExams() {
  if (phase.value === 'checking' || phase.value === 'exam') return
  startError.value = ''
  phase.value = 'exams'
}

function returnHome() {
  if (phase.value === 'checking' || phase.value === 'exam') return
  startError.value = ''
  selectedExamId.value = null
  phase.value = 'home'
}

function stopFaceDetection() {
  if (detectionFrameId) cancelAnimationFrame(detectionFrameId)
  detectionFrameId = undefined
  faceDetector?.close()
  faceDetector = undefined
}

function cancelCameraCheck(message = '') {
  stopFaceDetection()
  cameraStream.value?.getTracks().forEach((track) => track.stop())
  cameraStream.value = null
  phase.value = 'ready'
  startError.value = message
  if (document.fullscreenElement) document.exitFullscreen().catch(() => {})
}

function pauseExamTimer() {
  window.clearInterval(timerId)
  timerId = undefined
}

function startExamTimer() {
  if (timerId || faceWarningOpen.value || fullscreenNotice.value) return
  timerId = window.setInterval(() => {
    if (remainingSeconds.value <= 1) {
      remainingSeconds.value = 0
      finishExam()
      return
    }
    remainingSeconds.value -= 1
  }, 1000)
}

function handleFullscreenChange() {
  if (phase.value === 'checking' && !document.fullscreenElement) {
    cancelCameraCheck('Fullscreen is required to begin the exam.')
    return
  }
  if (phase.value === 'exam' && !document.fullscreenElement) {
    fullscreenNotice.value = true
    fullscreenError.value = ''
    pauseExamTimer()
  }
}

async function enterExam() {
  const cameraIsLive = cameraStream.value?.getVideoTracks().some((track) => track.readyState === 'live')
  if (!document.fullscreenElement || !cameraIsLive) {
    cancelCameraCheck('Fullscreen and an active camera are required to begin the exam.')
    return
  }

  phase.value = 'exam'
  fullscreenNotice.value = false
  fullscreenError.value = ''
  faceMissingSince = null
  nextFaceWarningAt = 0
  await nextTick()
  if (cameraVideo.value) {
    cameraVideo.value.srcObject = cameraStream.value
    cameraVideo.value.play().catch(() => {})
  }

  startExamTimer()
}

async function resumeExamFullscreen() {
  fullscreenError.value = ''

  try {
    await document.documentElement.requestFullscreen()
    if (!document.fullscreenElement) throw new Error('Fullscreen was not entered')
    fullscreenNotice.value = false
    if (!faceWarningOpen.value) startExamTimer()
  } catch {
    fullscreenError.value = 'Fullscreen could not be restored. Try again to continue the exam.'
  }
}

function handleExamFaceDetection(faceDetected, timestamp) {
  if (faceDetected) {
    faceMissingSince = null
    nextFaceWarningAt = 0
    if (!faceWarningClosing.value) {
      faceWarningOpen.value = false
      if (!fullscreenNotice.value) startExamTimer()
    }
    return
  }

  if (faceWarningClosing.value) return
  if (faceMissingSince === null) {
    faceMissingSince = timestamp
    return
  }

  if (timestamp - faceMissingSince < 2500 || timestamp < nextFaceWarningAt) return

  faceWarningCount.value += 1
  faceWarningOpen.value = true
  pauseExamTimer()
  nextFaceWarningAt = timestamp + 5000

  if (faceWarningCount.value >= faceWarningLimit) {
    faceWarningClosing.value = true
    faceWarningCloseTimer = window.setTimeout(() => finishExam(), 1800)
  }
}

function scanForFace(timestamp) {
  if ((phase.value !== 'checking' && phase.value !== 'exam') || !faceDetector) return
  detectionFrameId = requestAnimationFrame(scanForFace)

  if (timestamp - lastDetectionAt < 180) return
  lastDetectionAt = timestamp

  const video = cameraVideo.value
  if (!video || video.readyState < HTMLMediaElement.HAVE_CURRENT_DATA || video.videoWidth === 0) {
    if (phase.value === 'exam') handleExamFaceDetection(false, timestamp)
    return
  }

  try {
    const result = faceDetector.detectForVideo(video, timestamp)
    const faceDetected = result.detections.length > 0
    if (phase.value === 'checking' && faceDetected) enterExam()
    else if (phase.value === 'exam') handleExamFaceDetection(faceDetected, timestamp)
  } catch {
    if (phase.value === 'checking') {
      stopFaceDetection()
      faceStatus.value = 'error'
    } else if (phase.value === 'exam') {
      handleExamFaceDetection(false, timestamp)
    }
  }
}

async function initializeFaceDetection() {
  stopFaceDetection()
  faceStatus.value = 'loading'

  try {
    const { FaceDetector, FilesetResolver } = await import('@mediapipe/tasks-vision')
    const visionFiles = await FilesetResolver.forVisionTasks(
      'https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@1.5.0/wasm',
    )
    const detector = await FaceDetector.createFromOptions(visionFiles, {
      baseOptions: {
        modelAssetPath:
          'https://storage.googleapis.com/mediapipe-models/face_detector/blaze_face_short_range/float16/1/blaze_face_short_range.tflite',
      },
      runningMode: 'VIDEO',
      minDetectionConfidence: 0.6,
    })

    if (phase.value !== 'checking') {
      detector.close()
      return
    }

    faceDetector = detector
    faceStatus.value = 'waiting'
    lastDetectionAt = 0
    detectionFrameId = requestAnimationFrame(scanForFace)
  } catch {
    if (phase.value === 'checking') faceStatus.value = 'error'
  }
}

async function beginExam() {
  startError.value = ''

  if (!navigator.mediaDevices?.getUserMedia) {
    startError.value = 'Camera access is not available in this browser. Use a secure browser context and try again.'
    return
  }

  if (!document.documentElement.requestFullscreen) {
    startError.value = 'Fullscreen mode is not available in this browser.'
    return
  }

  const fullscreenAttempt = document.documentElement.requestFullscreen()
  const cameraAttempt = navigator.mediaDevices.getUserMedia({ video: true, audio: false })
  const [fullscreenResult, cameraResult] = await Promise.allSettled([
    fullscreenAttempt,
    cameraAttempt,
  ])

  if (cameraResult.status === 'rejected') {
    if (document.fullscreenElement) await document.exitFullscreen().catch(() => {})
    startError.value = 'Camera permission is required to begin. Allow camera access and try again.'
    return
  }

  if (fullscreenResult.status === 'rejected' || !document.fullscreenElement) {
    cameraResult.value.getTracks().forEach((track) => track.stop())
    if (document.fullscreenElement) await document.exitFullscreen().catch(() => {})
    startError.value = 'Fullscreen could not be started. Use the Start exam button and allow fullscreen.'
    return
  }

  const cameraIsLive = cameraResult.value.getVideoTracks().some((track) => track.readyState === 'live')
  if (!cameraIsLive) {
    cameraResult.value.getTracks().forEach((track) => track.stop())
    await document.exitFullscreen().catch(() => {})
    startError.value = 'An active camera is required to begin. Check your camera and try again.'
    return
  }

  cameraStream.value = cameraResult.value
  phase.value = 'checking'
  faceStatus.value = 'loading'
  await nextTick()
  if (cameraVideo.value) {
    cameraVideo.value.srcObject = cameraStream.value
    cameraVideo.value.play().catch(() => {})
  }
  initializeFaceDetection()
}

function moveTo(index) {
  currentIndex.value = Math.min(Math.max(index, 0), activeQuestions.value.length - 1)
}

async function finishExam() {
  if (phase.value !== 'exam') return
  phase.value = 'results'
  pauseExamTimer()
  window.clearTimeout(faceWarningCloseTimer)
  faceWarningCloseTimer = undefined
  faceWarningOpen.value = false
  fullscreenNotice.value = false
  stopFaceDetection()
  cameraStream.value?.getTracks().forEach((track) => track.stop())
  cameraStream.value = null
  if (document.fullscreenElement) await document.exitFullscreen().catch(() => {})
}

function startNewSession() {
  window.location.reload()
}

function protectsExamContent() {
  return phase.value === 'exam' || phase.value === 'results'
}

function handleKeydown(event) {
  const key = event.key.toLowerCase()
  const copyShortcut =
    ((event.ctrlKey || event.metaKey) && ['a', 'c', 'x'].includes(key)) ||
    (event.ctrlKey && key === 'insert')
  if (protectsExamContent() && copyShortcut) {
    event.preventDefault()
    return
  }

  if (phase.value !== 'exam') return
  if (fullscreenNotice.value || faceWarningOpen.value || event.altKey || event.ctrlKey || event.metaKey) return
  if (event.key === 'ArrowLeft') moveTo(currentIndex.value - 1)
  if (event.key === 'ArrowRight') moveTo(currentIndex.value + 1)
}

function blockExamClipboard(event) {
  if (protectsExamContent()) event.preventDefault()
}

onMounted(() => {
  document.addEventListener('fullscreenchange', handleFullscreenChange)
  document.addEventListener('copy', blockExamClipboard)
  document.addEventListener('cut', blockExamClipboard)
  document.addEventListener('contextmenu', blockExamClipboard)
  document.addEventListener('selectstart', blockExamClipboard)
  document.addEventListener('dragstart', blockExamClipboard)
  window.addEventListener('keydown', handleKeydown)
})

onBeforeUnmount(() => {
  pauseExamTimer()
  window.clearTimeout(faceWarningCloseTimer)
  stopFaceDetection()
  cameraStream.value?.getTracks().forEach((track) => track.stop())
  document.removeEventListener('fullscreenchange', handleFullscreenChange)
  document.removeEventListener('copy', blockExamClipboard)
  document.removeEventListener('cut', blockExamClipboard)
  document.removeEventListener('contextmenu', blockExamClipboard)
  document.removeEventListener('selectstart', blockExamClipboard)
  document.removeEventListener('dragstart', blockExamClipboard)
  window.removeEventListener('keydown', handleKeydown)
})
</script>

<template>
  <div class="app-shell" :class="{ 'exam-protected': phase === 'exam' || phase === 'results' }">
    <header class="topbar">
      <a class="wordmark" href="#" aria-label="Cloud practice home" @click.prevent="returnHome">
        <span class="wordmark-mark">C</span>
        <span>cloud<span class="wordmark-light">practice</span></span>
      </a>
      <div class="topbar-meta">
        <span class="live-dot"></span>
        <span>AWS CERTIFICATION PRACTICE</span>
      </div>
      <div v-if="phase === 'exam'" class="topbar-session">
        <span class="session-label">PRACTICE SESSION</span>
        <span class="session-divider"></span>
        <span class="timer" :class="{ 'timer-low': remainingSeconds < 300 }" aria-live="polite">
          {{ formattedTime }}
        </span>
      </div>
      <div v-else class="topbar-right">FOUNDATIONAL · CLOUD</div>
    </header>

    <CertificationCatalog
      v-if="phase === 'home' || phase === 'exams'"
      :view="phase"
      :exam-sessions="examSessions"
      :question-count-per-exam="questionCountPerExam"
      :unassigned-question-count="unassignedQuestionCount"
      @return-home="returnHome"
      @open-certification="openCertification"
      @start-exam="startExam"
    />
    <ExamReadyScreen
      v-else-if="phase === 'ready'"
      :active-exam="activeExam"
      :active-questions="activeQuestions"
      :exam-duration-minutes="examDurationMinutes"
      :start-error="startError"
      @return-to-exams="returnToExams"
      @start="beginExam"
    />
    <FaceCheckScreen
      v-else-if="phase === 'checking'"
      :face-status="faceStatus"
      :set-camera-video="setCameraVideo"
      @cancel="cancelCameraCheck()"
      @retry="initializeFaceDetection"
    />
    <ExamSessionScreen
      v-else-if="phase === 'exam'"
      :current-question="currentQuestion"
      :current-index="currentIndex"
      :questions="activeQuestions"
      :selected-answers="selectedAnswers"
      :is-multi-select="isMultiSelect"
      :answered-count="answeredCount"
      :fullscreen-notice="fullscreenNotice"
      :fullscreen-error="fullscreenError"
      :face-warning-open="faceWarningOpen"
      :face-warning-count="faceWarningCount"
      :face-warning-limit="faceWarningLimit"
      :face-warning-closing="faceWarningClosing"
      :set-camera-video="setCameraVideo"
      @choose-option="chooseOption"
      @move-to="moveTo"
      @finish="finishExam"
      @resume-fullscreen="resumeExamFullscreen"
    />
    <ExamResultsScreen
      v-else
      :score="score"
      :score-percent="scorePercent"
      :questions="activeQuestions"
      :missed-questions="missedQuestions"
      @new-session="startNewSession"
    />

    <footer class="site-footer">
      <span>INDEPENDENT STUDY TOOL</span>
      <span class="footer-center">Questions are loaded from your local question bank.</span>
      <span>cloudpractice <i>·</i> 2026</span>
    </footer>
  </div>
</template>
