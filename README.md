# AWS Exam Practice

Browser-based AWS exam practice built with Vue 3 and Vite. Questions are loaded from `src/data/questions.json`.

## Live Demo

https://mrpaul98.github.io/aws_exam_prep/

## Components

- `src/App.vue` manages exam state, camera checks, timing, and screen transitions.
- `src/components/CertificationCatalog.vue` displays certifications and practice exams.
- `src/components/ExamReadyScreen.vue` shows the selected exam setup.
- `src/components/FaceCheckScreen.vue` handles the camera-check view.
- `src/components/ExamSessionScreen.vue` renders questions and navigation.
- `src/components/ExamResultsScreen.vue` shows the score and missed questions.

## Run locally

```sh
npm install
npm run dev
```

Camera and fullscreen access are requested when the user starts a session. The exam remains locked until fullscreen is active, the camera is live, and a face is detected. Face detection runs locally in the browser with MediaPipe; the camera feed is not recorded or uploaded. The WASM runtime and model are downloaded from their public CDNs, so internet access is needed for the face check. Browsers require camera access to be allowed and the app to run on `localhost` or HTTPS.

## Question format

Each item has a numeric `questionNumber`, a `question`, an `options` object keyed by choice letter, and an `answer` string containing the correct choice letters. One letter renders radio buttons; multiple letters (for example, `"BC"`) render checkboxes.

```json
{
	"questionNumber": 17,
	"question": "What does AWS Marketplace allow users to do? (Choose two.)",
	"options": {
		"A": "Sell unused Amazon EC2 Spot Instances.",
		"B": "Sell solutions to other AWS users.",
		"C": "Buy third-party software that runs on AWS."
	},
	"answer": "BC"
}
```

After submission, the results show the score and only the questions answered incorrectly. Correct answers and selected choices are not displayed.

## Full-length exams

The AWS Certified Cloud Practitioner format uses 65 questions and 90 minutes. The question bank is split in order into complete 65-question practice exams. With 1,483 questions, the app offers 22 full-length exams; the remaining 53 questions stay in the JSON bank and are not presented as a shorter exam.

## GitHub Pages

Place this project at the root of its GitHub repository and push to `main` or `master`. In the repository settings, open **Pages** and set the build and deployment source to **GitHub Actions**. The workflow builds the app with the repository-aware Vite base path and deploys `dist` automatically.
