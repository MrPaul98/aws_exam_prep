<script setup>
defineProps({
  score: { type: Number, required: true },
  scorePercent: { type: Number, required: true },
  questions: { type: Array, required: true },
  missedQuestions: { type: Array, required: true },
})

const emit = defineEmits(['new-session'])
</script>

<template>
  <main class="results-layout">
    <section class="results-main">
      <div class="eyebrow"><span class="eyebrow-line"></span> SESSION COMPLETE</div>
      <h1>Exam finished<span>.</span></h1>
      <p class="results-summary">You answered {{ score }} of {{ questions.length }} questions correctly.</p>
      <div class="score-strip">
        <div class="score-number">{{ scorePercent }}<span>%</span></div>
        <div class="score-copy"><strong>{{ score }} / {{ questions.length }}</strong><span>questions correct</span></div>
        <div class="score-rule"></div>
        <div class="score-copy"><strong>{{ missedQuestions.length }}</strong><span>questions to revisit</span></div>
      </div>
      <section class="review-section" aria-labelledby="review-heading">
        <div class="review-heading-row">
          <div>
            <div class="eyebrow review-eyebrow"><span class="eyebrow-line"></span> REVIEW</div>
            <h2 id="review-heading">Questions to revisit</h2>
          </div>
          <span class="review-count">{{ missedQuestions.length }} MISSED</span>
        </div>
        <div v-if="missedQuestions.length" class="missed-list">
          <article v-for="question in missedQuestions" :key="question.questionNumber" class="missed-question">
            <span class="missed-number">{{ String(questions.indexOf(question) + 1).padStart(2, '0') }}</span>
            <p>{{ question.question }}</p>
            <span class="missed-mark" aria-label="Incorrect">×</span>
          </article>
        </div>
        <p v-else class="all-correct">No missed questions this session.</p>
      </section>
      <p class="results-privacy">Correct answers are not shown in this review.</p>
    </section>
    <aside class="results-aside">
      <div class="result-stamp"><span>CP</span><i></i><span>AWS</span></div>
      <div class="result-aside-copy"><span>YOUR SESSION</span><strong>Complete</strong><p>Practice makes progress. Come back for another round when you’re ready.</p></div>
      <button class="primary-button restart-button" type="button" @click="emit('new-session')">Start a new session <span aria-hidden="true">↗</span></button>
    </aside>
  </main>
</template>