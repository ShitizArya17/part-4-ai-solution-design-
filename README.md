# Part 4: AI Solution Design — Manufacturing Defect Detection

## Reference Files Used
- `ai_usecase_reference_catalog.csv` — domain and AI task type selection
- `business_kpi_sample.csv` — KPI targets for business impact measurement
- Source: https://drive.google.com/drive/folders/1akV6po4Nrgkc3yQrJkzA6cJIV-wBvUYs

## Domain
**Manufacturing** — Automated Visual Quality Inspection

## Problem Summary
Manual surface defect inspection is slow (300 items/hour), inconsistent,
and cannot operate 24/7. AI solution: CNN classifies product images into
normal / scratch / dent / stain in real time on production lines.

## AI Task Type
**Image Classification (Multi-class)** — each product image is assigned
to one of four surface condition categories.

## Model
Custom 3-Block CNN with BatchNormalization, Dropout, and softmax output.
Inference time < 100ms per image for real-time deployment.

## Expected Business Impact
| KPI | Before AI | After AI |
|---|---|---|
| Inspection throughput | 300 items/hr | 3,000+ items/hr |
| Defect escape rate | 3% | < 0.5% |
| Cost per inspection | $0.50/item | $0.05/item |
| Availability | 8 hrs/day | 24/7 |

## Key Files
- `solution_report.md` — full 8-task design document
- `diagrams/solution_architecture.png` — system pipeline diagram
