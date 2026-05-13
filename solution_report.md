# AI Solution Design Report
## Automated Visual Quality Inspection using CNN
### Domain: Manufacturing

---

## Task 1: Business Domain
**Manufacturing** — Automotive / Electronics / Consumer Goods Production

---

## Task 2: Business Problem

### What problem is being solved?
Manual quality inspection on production lines is a bottleneck. Human
inspectors visually check each product for surface defects (scratches,
dents, stains). Fatigue, inconsistency, and limited throughput mean
defective products reach customers, causing returns and warranty claims.

### Stakeholders
| Stakeholder | Role |
|---|---|
| Production line operators | Direct users |
| Quality assurance managers | Define acceptance criteria |
| Factory management | ROI and deployment decisions |
| Customers | End beneficiaries of higher quality |
| Maintenance engineers | Camera/system upkeep |

### Current Manual Process
1. Product passes on conveyor belt
2. Inspector visually examines each item
3. Defective items manually removed
4. Inspection log updated manually

### Limitations
- One inspector checks ~300 items/hour max
- Fatigue causes miss rates up to 15% after 4 hours
- Subjective — different inspectors have different thresholds
- Cannot operate 24/7 without shift rotation cost
- No automated data logging or defect trend analysis

---

## Task 3: AI Task Type

**Selected: Image Classification (Multi-class)**

The input is a product surface image; the output is one of four states:
normal, scratch, dent, or stain. Each class has visually distinct patterns
that a CNN can learn through convolutional feature extraction.

Reference: ai_usecase_reference_catalog.csv — Manufacturing row confirms
image classification as the appropriate AI task type for defect detection.

---

## Task 4: Data Requirement Plan

| Attribute | Details |
|---|---|
| Data type | Unstructured (images) |
| Format | JPEG/PNG, RGB, 128×128px minimum |
| Volume needed | 10,000+ images per class for robust training |
| Labels | normal, scratch, dent, stain |
| Collection method | Factory cameras above conveyor belts |
| Public datasets | MVTec Anomaly Detection dataset (reference) |

### Input Features
Raw pixel values of product surface image (128×128×3 = 49,152 inputs),
processed through convolutional layers to extract spatial features.

### Target Variable
Defect class: normal (0), scratch (1), dent (2), stain (3)

### Data Quality Risks
| Risk | Mitigation |
|---|---|
| Lighting variation across shifts | Brightness augmentation during training |
| Camera angle drift | Regular calibration checks |
| Class imbalance (more normal than defective) | Oversampling + augmentation |
| Label errors from human annotators | Cross-validation by 2 annotators |

---

## Task 5: Model Recommendation

**Recommended: Custom CNN with BatchNormalization and Dropout**

| Option | Decision |
|---|---|
| Simple CNN | Baseline — good starting point |
| **Our 3-Block CNN** | **Selected — good accuracy/speed balance for production** |
| ResNet-50 Transfer Learning | Better accuracy but heavier, slower inference |
| EfficientNet | Best accuracy but needs more training data |

### Architecture
- 3 Convolutional Blocks (32 → 64 → 128 filters)
- BatchNormalization after each block (faster, stable training)
- MaxPooling (spatial downsampling, translation invariance)
- Dropout (0.25 between blocks, 0.5 before classifier)
- Dense(256, relu) → Dense(4, softmax)
- Total: ~2.1M parameters

### Why this architecture?
Block 1 detects low-level features (edges, lines — key for scratch borders).
Block 2 detects shapes (circles for dents, texture patterns for stains).
Block 3 combines features into defect-level representations.
Inference time < 100ms per image enables real-time conveyor-belt deployment.

---

## Task 6: Evaluation Plan

### Technical Metrics
| Metric | Target | Reason |
|---|---|---|
| Overall Accuracy | > 92% | Overall correctness |
| Per-class F1 Score | > 0.90 per class | Detect each defect type reliably |
| Confusion Matrix | Low off-diagonal | Distinguish defect types, not just defect/normal |
| Inference time | < 100ms | Real-time production requirement |

### Business Metrics (from business_kpi_sample.csv)
- Defect escape rate: reduce from 3% to < 0.5%
- Inspection throughput: 300 → 3,000+ items/hour
- Cost per inspection: reduce by 70%
- False rejection rate: < 5% (avoid scrapping good products)

### Failure Cases and Mitigations
1. Novel defect type not in training → flag as "unknown" for human review
2. Poor lighting / dirty camera lens → automated image quality score check
3. Scratch confused with stain → collect more borderline training examples
4. Background change after factory renovation → periodic retraining

### Human Review Process
- All "uncertain" predictions (max softmax < 70%) → human inspector queue
- 5% random sample of "normal" predictions reviewed daily for false negatives
- Monthly model performance audit against labelled holdout set

---

## Task 7: Responsible AI Considerations

### Bias in Data
If training images only cover one product type, the model may fail on new
products with different surface textures. Mitigation: collect data across
all product variants before deployment.

### Incorrect Predictions
False negatives (defective product classified as normal) are the critical
failure — a scratched car part reaching a customer.
Mitigation: Conservative threshold — classify as defective if any defect
class probability exceeds 30%, not just when defect > 50%.

### Privacy Concerns
Product images are not personal data, but production data may reveal
competitive manufacturing processes. Mitigation: store images encrypted;
restrict model access to authorised personnel only.

### Over-reliance on AI
Workers may stop visually checking flagged items, trusting the model blindly.
Mitigation: periodic audit sampling, clear communication that AI assists
human QA managers who retain final authority.

### Impact on Workers
Automated inspection may reduce the need for manual inspection roles.
Mitigation: retrain inspection workers as AI system operators and data
quality reviewers — new roles created by the AI deployment.

### Human Oversight
- QA manager reviews all model rejections before scrapping products
- Retraining trigger: if weekly accuracy drops below 88%, halt and retrain
- Ethics review for any expansion of the system to employee monitoring

---

## Task 8: Final Solution Summary

| Section | Details |
|---|---|
| Problem | Manual QC is slow, inconsistent, cannot run 24/7 |
| AI Solution | 3-Block CNN classifying surface images into normal/scratch/dent/stain |
| Data Required | Product surface images (128×128 RGB), 10K+ per class |
| Model | Custom CNN — BatchNorm + Dropout, 4-class softmax output |
| Key Metrics | Accuracy > 92%, F1 > 0.90, inference < 100ms |
| Business Impact | 10× throughput, 70% cost reduction, < 0.5% defect escape rate |
| Key Risks | Novel defect types, poor lighting, worker displacement |
| Mitigation | Uncertainty threshold routing to humans, periodic retraining, worker upskilling |
| Deployment | Edge device (Raspberry Pi 4 or Jetson Nano) above conveyor camera |
| Maintenance | Quarterly retraining with new production data |

*Reference files used: ai_usecase_reference_catalog.csv (domain/task selection),
business_kpi_sample.csv (KPI targets for throughput and cost reduction)*
