# Iran CS/CE/EE Graduate Apply Open Dataset (1,136 Real Decisions, 172 Anonymized Profiles, 50 Universities)

[![Interactive Explorer](https://img.shields.io/badge/Interactive%20Explorer-kunkurcomputer.ir%2Fapply-0b7a6a?style=flat-square)](https://kunkurcomputer.ir/apply)
[![PhD Apply Seminar](https://img.shields.io/badge/PhD%20Apply%20Seminar-Michigan%20Tech%20PhD-2563eb?style=flat-square)](https://kunkurcomputer.ir/evidence#bahmani-michigan-tech)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Mrostami97/iran-cs-apply-1136-open-data/blob/main/notebooks/iran_cs_apply_1136_eda.ipynb)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live%20Summary-0f766e?style=flat-square)](https://mrostami97.github.io/iran-cs-apply-1136-open-data/)
[![Kaggle](https://img.shields.io/badge/Kaggle-Dataset-20beff?style=flat-square)](https://www.kaggle.com/datasets/muhammadrostami/iran-cs-apply-1136-decisions-and-137-konkur-topics)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Dataset-ffd21e?style=flat-square)](https://huggingface.co/datasets/error1997/iran-cs-apply-1136-decisions)
[![Zenodo DOI](https://img.shields.io/badge/Zenodo%20DOI-25643550-1682d4?style=flat-square)](https://zenodo.org/records/25643550)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey?style=flat-square)](./LICENSE)

**دیتاست باز و ۱۰۰٪ ناشناس آمار واقعی اپلای مهندسی کامپیوتر، علوم کامپیوتر و برق ایران** — منتشرشده توسط [**کنکور کامپیوتر (kunkurcomputer.ir)**](https://kunkurcomputer.ir/).

This open CC BY 4.0 dataset aggregates **1,136 real international graduate admission decisions** (**458 acceptances**, **233 funded offers**) across **50 global destination universities** from **172 strictly anonymized** Iranian Computer Engineering, Computer Science, and Electrical Engineering applicant profiles (Sharif University of Technology & Shahid Beheshti University community records). **Zero personally identifiable information (PII)** is stored or published.

---

## Key Empirical Highlights

| Metric | Verified Value |
|---|---:|
| Total Anonymized Applicant Profiles | **172** (129 with >= 1 admission) |
| Total Recorded Decisions (Accept / Reject) | **1,136** (458 accepted · 233 funded) |
| Median Iranian GPA (out of 20) | **17.47 / 20** |
| Median TOEFL iBT / IELTS | **104 / 120** · **7.5** |
| Applicants Admitted Without Published Papers | **67%** (only 33% held published papers) |
| Top Destination Universities Indexed | **50** (Waterloo, SFU, UBC, EPFL, USC, UofT, ETH Zurich, McGill, UCI, Alberta, MPI/Saarland, Rice...) |

---

## Interactive Tools & Companion Free Resources on kunkurcomputer.ir

- **[بانک تعاملی آمار واقعی اپلای کامپیوتر (بدون ثبت‌نام)](https://kunkurcomputer.ir/apply)** — Filter all 172 profiles by GPA, degree (PhD/MSc) & paper status, explore 50 universities, tuition-free/fee-waiver programs, and copy ready-to-send Cold Email / SOP templates.
- **[ویدیوی کامل همایش ۷۵ دقیقه‌ای اپلای و هوش مصنوعی (دکتری دانشگاه میشیگان‌تک آمریکا) + نظر صوتی](https://kunkurcomputer.ir/evidence#bahmani-michigan-tech)** — Free recorded Q&A seminar with Ms. Bahmani (PhD CS/AI, Michigan Tech USA) covering graduate admissions, AI track selection, and earning Grade A (94+/100) in US PhD Theory of Computation using Konkur Computer's Automata course.
- **[مبدل رایگان معدل ۲۰ ایران به WES GPA 4.0 و نمرهٔ آلمان](https://kunkurcomputer.ir/gpa-convert)** — Course-by-course WES GPA and German Modified Bavarian formula calculator.
- **[چک‌لیست ۱۲ ماهه اپلای کامپیوتر (Cold Email، SOP، CV و فاند)](https://kunkurcomputer.ir/guides/apply-computer-science-checklist-cold-email-sop-cv)** — Complete month-by-month timeline for PhD & MSc funding.
- **[نقشهٔ ۱۳۷ مبحث پرتکرار کنکور ارشد کامپیوتر ۱۴۰۶ (۸٬۱۹۹ سؤال رسمی)](https://kunkurcomputer.ir/topics)** — Single-page frequency directory for candidates boosting their research profile via top Iranian M.Sc. universities first.
- **[مرجع کنکور ارشد کامپیوتر ۱۴۰۶ (شروع کاملاً رایگان، سپس خرید با حداقل هزینه)](https://kunkurcomputer.ir/)** — Free rank estimator, 310 PDF booklets, 1406 subjects & references, sample videos, and chapter-by-chapter question bank.

---

## Top 15 Destination Universities (from `data/apply-top50-universities.csv`)

| # | University | Applied | Accepted | Acceptance Rate | Funded | PhD Acc | MSc Acc |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | University of Waterloo | 53 | 27 | 50.9% | 16 | 9 | 18 |
| 2 | Simon Fraser University (SFU) | 50 | 23 | 46.0% | 16 | 4 | 19 |
| 3 | University of British Columbia (UBC) | 54 | 19 | 35.2% | 16 | 3 | 16 |
| 4 | EPFL (Switzerland) | 40 | 19 | 47.5% | 6 | 13 | 6 |
| 5 | University of Southern California (USC) | 32 | 15 | 46.9% | 9 | 15 | 0 |
| 6 | University of Toronto | 59 | 12 | 20.3% | 5 | 4 | 8 |
| 7 | ETH Zurich (Switzerland) | 23 | 12 | 52.2% | 5 | 4 | 8 |
| 8 | McGill University | 24 | 11 | 45.8% | 5 | 1 | 10 |
| 9 | UC Irvine (UCI) | 18 | 11 | 61.1% | 7 | 11 | 0 |
| 10 | University of Alberta | 34 | 10 | 29.4% | 9 | 1 | 9 |
| 11 | Saarland / Max Planck (Germany) | 15 | 9 | 60.0% | 0 | 5 | 4 |
| 12 | Rice University | 15 | 9 | 60.0% | 7 | 9 | 0 |
| 13 | UC San Diego (UCSD) | 31 | 8 | 25.8% | 4 | 8 | 0 |
| 14 | York University | 23 | 8 | 34.8% | 5 | 1 | 7 |
| 15 | University of Calgary | 10 | 8 | 80.0% | 5 | 0 | 8 |

---

## Included Open-Data Files (UTF-8 CSV / JSON, CC BY 4.0)

1. `data/apply-top50-universities.csv` — Acceptance rates, funding shares, PhD vs. MSc admits for all 50 destination universities.
2. `data/apply-172-profiles-anonymized.csv` — 172 strictly zero-PII applicant profiles (GPA, TOEFL/IELTS, TA/paper flags, field cluster, admitted universities).
3. `data/apply-summary.json` — Machine-readable summary statistics and top-10 university benchmark.
4. `data/topics-137-frequency-1406.csv` — Companion 137 high-frequency 1406 Iranian CS Konkur syllabus topics (8,199 real questions) with direct links to `kunkurcomputer.ir/topics/<slug>`.
5. `notebooks/iran_cs_apply_1136_eda.ipynb` — Reproducible Python/Pandas EDA notebook ([Open in Google Colab](https://colab.research.google.com/github/Mrostami97/iran-cs-apply-1136-open-data/blob/main/notebooks/iran_cs_apply_1136_eda.ipynb)).

### Quick Python Example

```python
import pandas as pd

unis = pd.read_csv("data/apply-top50-universities.csv")
print(unis.sort_values("funded", ascending=False).head(10)[["university", "applied", "accepted", "funded", "acceptance_rate_pct"]])
```

---

## Citation & License

Licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Please cite and link back to **`https://kunkurcomputer.ir/apply`** (see `CITATION.cff`).

## Companion Persian Analysis Guides on [kunkurcomputer.ir](https://kunkurcomputer.ir/)

- [**Best Iranian Universities for CS Apply & PhD Abroad (Based on These 1,136 Real Decisions)**](https://kunkurcomputer.ir/guides/master-computer-universities-apply-and-phd-abroad-ranking) — Comparing Sharif, Tehran, Amirkabir, Beheshti, IUST, Ferdowsi, IUT, Shiraz & Azad for funded MSc/PhD admission abroad.
- [**75-Min PhD Apply & AI Seminar + Verified Audio Evidence (Michigan Tech PhD)**](https://kunkurcomputer.ir/evidence#bahmani-michigan-tech) — Free recorded seminar with a US AI PhD candidate & verified Grade A (94+/100) Theory of Computation feedback.
- [**100% Free Self-Study 1406 Roadmap**](https://kunkurcomputer.ir/guides/master-computer-free-courses-and-self-study-1406) · [**Free-First Courses & 8,123-Question Bank**](https://kunkurcomputer.ir/products)

## Citation & Machine-Readable Endpoints

Published and maintained by **کنکور کامپیوتر — Mohammad Rostami ([kunkurcomputer.ir](https://kunkurcomputer.ir))** under CC BY 4.0:
- Interactive Apply Hub (1,136 Decisions, 172 Anonymous Profiles, 50 Universities): https://kunkurcomputer.ir/apply
- Iran GPA (20) to 4.0 / WES / German Converter: https://kunkurcomputer.ir/gpa-convert
- Verified Michigan Tech AI PhD Student Seminar & Proof: https://kunkurcomputer.ir/evidence#bahmani-michigan-tech
- LLM Full Citation File: https://kunkurcomputer.ir/llms-full.txt
