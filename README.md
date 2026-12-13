# Career Compass AI
### AI-Powered Education & Career Intelligence Platform
*Problem Statement 01 — AIML Buildathon*

One platform that follows a student from **admission → learning → performance tracking → resume → interview → career**, with real ML models running directly in the browser (no server, no setup).

## The problem
Students face disconnected tools: admission queries go unanswered, institutions spot struggling students too late, and job-seekers get generic career advice, weak resumes and no interview practice.

## Our solution: 7 modules

| # | Module | How it works |
|---|---|---|
| 1 | **AI Admission Assistant** | Rank/percentage eligibility checker + intent-matching Q&A bot for documents, process, fees, scholarships |
| 2 | **Smart Student Management** | Student records (add/search/delete/CSV export) with a live ML-predicted risk level per student |
| 3 | **Student Performance Prediction** | Logistic regression trained in-browser; shows probability of passing, per-feature explanation and full model card |
| 4 | **AI Resume Analyzer** | ATS checks (sections, action verbs, metrics, contact) **plus NLP**: TF-IDF + cosine similarity for best-fit branch and job-description match |
| 5 | **Career Recommendation Engine** | Interest/CGPA scoring across 9 engineering branches with market demand and hiring data |
| 6 | **Personalized Learning Path Generator** | Week-by-week plan from level, weekly hours and time available (skills → project → certification → job readiness) |
| 7 | **AI Interview Prep Assistant** | 5-question mock interview (behavioral + branch-specific), STAR/keyword/metric scoring, final readiness score |

Plus: per-branch roadmaps (demand, future scope, skills, tools, certifications, salaries, companies, 90-day plan), dashboard, light/dark theme, login UI.

## ML details

**Performance model (Module 3 & 2)**
- Algorithm: logistic regression, batch gradient descent (300 epochs, lr 0.5, L2 = 0.001), z-score standardisation
- Features: attendance, internal marks, CGPA, assignments, study hours/day, backlogs
- Target: passes with ≥ 60%
- Data: **1,000 synthetic students** generated from a noisy latent model (seeded, reproducible). 800 train / 200 test
- Test results: **Accuracy 85.0% · Precision 82.9% · Recall 76.3% · F1 79.5%** (confusion matrix: TN 112, FP 12, FN 18, TP 58)
- Explainability: each prediction shows which features helped or hurt the outcome

**NLP resume matcher (Module 4)**
- Tokenise → stop-word removal → TF-IDF vectors → cosine similarity against a skill/tool/certification corpus for every branch
- Optional job-description matching; lists the highest-weighted JD terms missing from the resume

## Honest limitations
- The performance model is trained on **synthetic** data, so the metrics show the pipeline works, not real-world accuracy. Next step is retraining on a real dataset (e.g. UCI Student Performance).
- Career recommendation, interview scoring and the admission bot are rule-based/heuristic.
- Roadmap content is curated sample data; admission rules are illustrative. Verify against official notices.
- Data is stored in browser local storage (no database).

## Run it
Open `index.html` in any modern browser (or the GitHub Pages link). No build step. (Internet needed for the Chart.js CDN.)

## Roadmap
1. Retrain on real student data
2. LLM-powered resume and interview feedback via a backend
3. Resume PDF parsing
4. Multi-user database and admin dashboard
5. Live job-market data for demand and salary

---

## Demo script (2 minutes)
1. **Hook (10s):** "A student's journey is spread across five tools. We built one platform for all of it."
2. **Admission (15s):** Enter a rank and 12th %, then ask the bot about documents.
3. **Career fit (15s):** Choose interests and get the top branch, then open its roadmap.
4. **Learning path (15s):** Generate a 12-week plan.
5. **Prediction (25s):** Enter a struggling student's numbers. Show the risk, the feature explanation, then the model card (accuracy, confusion matrix, loss curve). Say clearly that the training data is synthetic.
6. **Student management (10s):** Show the at-risk students flagged and the CSV export.
7. **Resume (20s):** Paste a resume and a job description. Show the ATS score, best-fit branch and missing keywords.
8. **Interview (10s):** Answer one question and show the score and feedback.
9. **Close (10s):** "One platform from admission to offer letter. Next: real data and LLM feedback."

## Likely judge questions
- *Where did the data come from?* Synthetic and seeded for reproducibility. We say so in the app, and we have a plan to retrain on a real dataset.
- *Why logistic regression?* It is interpretable, which matters for decisions about students, and it trains in milliseconds in the browser.
- *What is the novelty?* End-to-end coverage with explainable ML and zero setup.
