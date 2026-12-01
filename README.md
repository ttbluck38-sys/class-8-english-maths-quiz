# Class 8 Roman Urdu Study Hub

A responsive, mobile-first static learning website for Class VIII English and Mathematics.

## Pages
- `index.html` — home dashboard and subject shortcuts
- `pages/quiz.html` — subject/unit quiz practice with explanations
- `pages/scoreboard.html` — attempts, correct answers, accuracy and recent answer history
- `pages/units.html` — textbook unit directory
- `pages/about.html` — project, privacy and content status

## Assets
- `assets/css/style.css` — responsive styling and animations
- `assets/js/app.js` — navigation, quiz flow, scoring and local progress
- `assets/js/questions.js` — question bank

## Cloudflare Pages deployment
Framework preset: **None**. Build command: leave blank. Build output directory: `/` (root).

## Accuracy and question-bank status
The English book contents page was read from the uploaded *My English Book 8* PDF. The Maths contents page was OCR-checked from the uploaded scanned PDF; it lists the following units:
1. Operations on Sets
2. Real Numbers
3. Number Systems
4. Financial Arithmetic
5. Polynomials
6. Factorization and Simultaneous Equations
7. Fundamentals of Geometry
8. Practical Geometry
9. Areas and Volumes
10. Demonstrative Geometry
11. Trigonometry
12. Information Handling

The current question bank is a **starter sample**, not 100 questions per unit. Do not advertise it as complete. To reach 100 reliable questions for every unit in both subjects, each chapter needs to be processed and its questions, answers and explanations checked against the textbook. This is an ongoing content task.

## Privacy
Scores are stored in localStorage on the current browser/device. There is no account, cloud leaderboard, API key or cross-device sync. Clearing browser data may erase progress.
