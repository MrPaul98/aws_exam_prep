<script setup>
defineProps({
  view: { type: String, required: true },
  examSessions: { type: Array, required: true },
  questionCountPerExam: { type: Number, required: true },
  unassignedQuestionCount: { type: Number, required: true },
})

const emit = defineEmits(['return-home', 'open-certification', 'start-exam'])
</script>

<template>
  <main v-if="view === 'home'" class="home-layout">
    <section class="home-intro">
      <div class="eyebrow"><span class="eyebrow-line"></span> EXAM LIBRARY</div>
      <h1>Choose your next<br />certification<span>.</span></h1>
      <p>Browse available practice exams and open a session when you’re ready.</p>
      <div class="home-count"><strong>01</strong><span>CERTIFICATION AVAILABLE</span></div>
    </section>
    <section class="home-list" aria-label="Available exams">
      <div class="home-list-heading"><span>AVAILABLE NOW</span><span>01 CERTIFICATION</span></div>
      <button class="exam-card" type="button" @click="emit('open-certification')">
        <span class="exam-card-mark" aria-hidden="true">CP</span>
        <span class="exam-card-info">
          <span class="exam-card-kicker">AWS CERTIFICATION · FOUNDATIONAL</span>
          <strong>AWS Certified Cloud Practitioner</strong>
          <span class="exam-card-description">Cloud fundamentals · Single and multiple choice</span>
        </span>
        <span class="exam-card-meta">
          <span><strong>{{ examSessions.length }}</strong> PRACTICE EXAMS</span>
          <span><strong>{{ questionCountPerExam }}</strong> QUESTIONS EACH</span>
        </span>
        <span class="exam-card-action" aria-hidden="true">↗</span>
      </button>
    </section>
  </main>

  <main v-else class="exam-list-layout">
    <section class="exam-list-intro">
      <button class="back-link" type="button" @click="emit('return-home')"><span aria-hidden="true">←</span> All certifications</button>
      <div class="eyebrow"><span class="eyebrow-line"></span> AWS CERTIFIED CLOUD PRACTITIONER</div>
      <h1>Choose a practice<br />exam<span>.</span></h1>
      <p>Each session uses {{ questionCountPerExam }} questions and the official 90-minute time limit.</p>
      <div class="home-count"><strong>{{ examSessions.length }}</strong><span>FULL-LENGTH EXAMS</span></div>
    </section>
    <section class="exam-list-panel" aria-label="Practice exams">
      <div class="home-list-heading"><span>AVAILABLE NOW</span><span>{{ questionCountPerExam }} QUESTIONS · 90 MINUTES EACH</span></div>
      <div class="practice-exam-grid">
        <button
          v-for="exam in examSessions"
          :key="exam.id"
          class="practice-exam-card"
          type="button"
          @click="emit('start-exam', exam.id)"
        >
          <span class="practice-exam-number">{{ String(exam.id).padStart(2, '0') }}</span>
          <span class="practice-exam-copy">
            <strong>{{ exam.title }}</strong>
            <span>{{ exam.questions.length }} questions · 90 minutes</span>
          </span>
          <span class="exam-card-action" aria-hidden="true">↗</span>
        </button>
      </div>
      <p v-if="examSessions.length > 10" class="exam-scroll-hint">
        SCROLL TO VIEW EXAMS 11–{{ examSessions.length }}
      </p>
      <p v-if="unassignedQuestionCount" class="bank-remainder">
        {{ unassignedQuestionCount }} extra questions remain in the bank; only complete {{ questionCountPerExam }}-question exams are listed.
      </p>
    </section>
  </main>
</template>