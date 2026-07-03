# Telecom Customer Churn — Dashboard Design Exercise

[![Course Assignment](https://img.shields.io/badge/Course-Intro%20to%20AI%20%26%20Machine%20Learning-blueviolet?style=for-the-badge)](#)
[![Author](https://img.shields.io/badge/Author-Mya%20Thida%20Htut-indigo?style=for-the-badge)](#)
[![Tech Stack](https://img.shields.io/badge/UI-Tailwind%20CSS%20%7C%20Chart.js-0ea5e9?style=for-the-badge)](#)

An interactive front-end for presenting customer churn analysis — built around the **Maven Analytics Telecom Churn Dataset** as a dashboard-design and data-storytelling exercise for a course assignment on AI & Machine Learning.

**Note on the numbers:** the model-comparison table and risk simulator below use illustrative, representative figures to demonstrate the dashboard's layout and interactions. They are not the output of a model trained in this repo — this project is a front-end/UI exercise, not a from-scratch ML pipeline.

## Features

- **Exploratory visuals** — contract distribution and average revenue per loyalty cohort, via Chart.js.
- **Model comparison view** — toggle between model configurations to compare accuracy, precision/recall, and confusion matrices side by side.
- **Risk simulator** — adjust customer attributes (contract type, tenure, monthly charges, etc.) and see a live, illustrative churn-risk score update.
- **Dark, glassmorphic UI** built with Tailwind CSS.

## Tech stack

HTML5, Tailwind CSS (CDN), Chart.js, Font Awesome, Google Fonts (Plus Jakarta Sans)

## Live demo

[myathidahtut.github.io/PredictiveAnalyticsDashboard](https://myathidahtut.github.io/PredictiveAnalyticsDashboard/)

## Run it locally

No install required — it's a single static page.

```bash
git clone https://github.com/myathidahtut/PredictiveAnalyticsDashboard.git
cd PredictiveAnalyticsDashboard
# open index.html in a browser
```
