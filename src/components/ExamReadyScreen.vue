<script setup>
defineProps({
  activeExam: { type: Object, required: true },
  activeQuestions: { type: Array, required: true },
  examDurationMinutes: { type: Number, required: true },
  startError: { type: String, default: '' },
})

const emit = defineEmits(['return-to-exams', 'start'])
</script>

<template>
  <main class="ready-layout">
    <section class="ready-copy">
      <button class="back-link" type="button" @click="emit('return-to-exams')"><span aria-hidden="true">←</span> All exams</button>
      <div class="eyebrow"><span class="eyebrow-line"></span> AWS CERTIFIED CLOUD PRACTITIONER</div>
      <h1>{{ activeExam.title }}<br />is ready<span>.</span></h1>
      <p class="ready-description">
        A focused practice session built around real exam-style questions. Settle in, take your time, and see how you did when you finish.
      </p>
      <div class="session-facts">
        <div class="fact">
          <span class="fact-value">{{ activeQuestions.length }}</span>
          <span class="fact-label">QUESTIONS</span>
        </div>
        <div class="fact-rule"></div>
        <div class="fact">
          <span class="fact-value">{{ examDurationMinutes }}<span class="fact-unit"> min</span></span>
          <span class="fact-label">TIME LIMIT</span>
        </div>
        <div class="fact-rule"></div>
        <div class="fact">
          <span class="fact-value">A–E</span>
          <span class="fact-label">CHOICES</span>
        </div>
      </div>
      <div class="start-row">
        <button class="primary-button" type="button" @click="emit('start')">Start exam <span aria-hidden="true">↗</span></button>
        <span class="start-caption">Camera, face check and fullscreen required</span>
      </div>
      <p v-if="startError" class="error-message" role="alert">{{ startError }}</p>
      <p class="privacy-note"><span aria-hidden="true">◉</span> Practice simulation only. This session is not recorded.</p>
    </section>

    <aside class="ready-aside" aria-label="Exam overview">
      <div class="aside-heading">
        <span class="aside-index">01</span>
        <span>SESSION OVERVIEW</span>
      </div>
      <div class="overview-panel">
        <div class="overview-topline">
          <span>EXAM MODE</span>
          <span class="mode-tag">PRACTICE</span>
        </div>
        <div class="overview-title">AWS Certified<br />Cloud Practitioner</div>
        <div class="overview-divider"></div>
        <div class="overview-row"><span>Question set</span><strong>{{ activeExam.title }}</strong></div>
        <div class="overview-row"><span>Exam length</span><strong>{{ activeQuestions.length }} questions · {{ examDurationMinutes }} min</strong></div>
        <div class="overview-row"><span>Question types</span><strong>Single &amp; multiple choice</strong></div>
        <div class="overview-row"><span>Camera check</span><strong><span class="status-pip"></span> At session start</strong></div>
      </div>
      <div class="aside-note">
        <span class="note-mark">i</span>
        <p>Allow camera access and fullscreen when your browser asks. Both are needed to start.</p>
      </div>
      <div class="aside-decoration" aria-hidden="true"><span>{{ String(activeQuestions.length).padStart(2, '0') }}</span><i></i><span>90:00</span></div>
    </aside>
  </main>
</template>