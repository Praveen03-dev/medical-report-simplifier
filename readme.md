# 🩺 AI-Powered Medical Report Simplifier

A simple **full-stack web application** that takes medical lab reports (typed or scanned) and outputs **patient-friendly explanations** of the results.

---

## ✨ Features

- 🧾 **OCR Support** — Extracts text from uploaded medical report images using [Tesseract.js](https://github.com/naptha/tesseract.js).
- 🔍 **Smart Text Cleaning** — Uses **OpenAI GPT model** to fix minor typos in test names & units.
- ⚖️ **Normalization & Guardrails** — Maps test names to standard forms, applies reference ranges, and prevents hallucinated results.
- 🧑‍⚕️ **Patient-Friendly Summary** — GPT generates easy-to-understand explanations (no diagnosis).
- 🌐 **Full-stack** — Node.js + Express backend, Next.js (Pages Router) frontend.
- ☁️ **Deployable** — Designed to run on free platforms like Render (backend) & Vercel (frontend).

---

## 🏗️ Tech Stack

| Layer      | Tech |
|------------|------|
| **Backend** | Node.js, Express, Tesseract.js, OpenAI API (gpt-4/gpt-3.5), Regex parsing |
| **Frontend** | Next.js (Pages Router), Tailwind CSS, Fetch API |
| **Infra** | Dockerfile for container build, .env for secrets |
| **AI** | OpenAI API for text cleanup & generating human-friendly summaries |

---

## 🚀 Getting Started (Local Dev)

### 1. Clone the repo

```bash
git clone https://github.com/your-username/medical-report-simplifier.git
cd medical-report-simplifier

