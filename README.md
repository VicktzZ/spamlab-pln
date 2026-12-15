# SpamLab — Naive Bayes Email Spam Filter (TypeScript)

Zero-dependency **Multinomial Naive Bayes** spam classifier written from scratch in **TypeScript**, exposed through a Next.js API (`/api/classify`) and interactive web UI.

**Live Demo:** https://spamlab-pln.vercel.app · **Source:** https://github.com/VicktzZ/spamlab-pln

---

## Highlights

- **From-scratch NLP & ML:** Custom tokenizer, Laplace-smoothed Naive Bayes training/inference, and 5-fold cross-validation (`lib/naive-bayes.ts`).
- **Bilingual Corpus:** Curated Portuguese and English spam/ham dataset (`lib/dataset.ts`) with URL-shortener detection (`bit.ly`) and false-positive hardening.
- **Server-Rendered Metrics:** Accuracy and confusion matrix rendered on the server (`app/page.tsx`) alongside interactive word-level feature highlighting (`components/Classifier.tsx`).
- **Unit Tests:** Native `node --test` suite covering tokenization, classification, highlighting, and 5-fold cross-validation (`tests/`).

---

## Running Locally

```bash
npm install
npm run dev        # http://localhost:3000
npm test           # unit tests (node --test, zero external test deps)
```

---

## API Usage

```bash
curl -X POST https://spamlab-pln.vercel.app/api/classify \
  -H "Content-Type: application/json" \
  -d '{"text":"CONGRATULATIONS! Click the link now to claim your prize"}'
```

`GET /api/classify` returns model evaluation metrics (accuracy and confusion matrix).

---

## Project Structure

- `lib/naive-bayes.ts` — Tokenization, training, classification, and cross-validation
- `lib/dataset.ts` — Bilingual corpus (PT/EN) and train/test split
- `lib/model.ts` — Singleton serverless model initialization
- `app/api/classify/route.ts` — REST endpoint (`GET` metrics / `POST` inference)
- `app/page.tsx` — Server Component rendering baseline metrics
- `components/Classifier.tsx` — Interactive form with token contribution highlighting
- `tests/` — Unit and cross-validation test suite