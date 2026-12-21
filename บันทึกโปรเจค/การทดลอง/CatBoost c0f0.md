---
tags: [credit-risk, experiment, catboost]
model: CatBoost
data: c0
features: f0
cv_auc: 0.8639
---

# CatBoost c0/f0 — Baseline

กลับไป [[00 ภาพรวมโปรเจค]] · เทียบกับ [[LightGBM c0f0]]

## ตั้งค่า
| หัวข้อ | ค่า |
|---|---|
| ไฟล์ | `notebooks/06_catboost_c0f0.ipynb` |
| ข้อมูล / Feature | ต้นฉบับ (c0) / ไม่เพิ่ม (f0) |
| เติมค่าว่าง / สเกล | ไม่เติม / ไม่ปรับ |
| โมเดล | `CatBoostClassifier(random_seed=42, verbose=0)` ค่าตั้งต้น (1,000 ต้น) |
| วัดผล | StratifiedKFold 5 fold, random_state=42 |
| เวลารัน | ~2 นาที (ช้าสุดในกลุ่มต้นไม้) |

## สมมุติฐาน
- ค่าตั้งต้นของ CatBoost ดีมาก อาจชนะ LightGBM

## ผล
| fold | train | valid |
|---|---|---|
| 1 | 0.8957 | 0.8618 |
| 2 | 0.8952 | 0.8635 |
| 3 | 0.8951 | 0.8685 |
| 4 | 0.8968 | 0.8591 |
| 5 | 0.8945 | 0.8664 |
| **เฉลี่ย** | 0.896 | **0.8639** (std 0.0037 นิ่งสุด) |

| เกณฑ์ | TN | FP | FN | TP | recall | precision |
|---|---|---|---|---|---|---|
| 0.5 | 138,504 | 1,470 | 8,107 | 1,919 | 19.1% | 56.6% |
| 0.07 | 113,980 | 25,994 | 2,439 | 7,587 | 75.7% | 22.6% |

Importance (PredictionValuesChange): Revolving 0.26, age 0.13, DebtRatio 0.12, 30-59 วัน 0.11, MonthlyIncome 0.09, OpenCredit 0.08, 90 วัน 0.08, 60-89 วัน 0.05, RealEstate 0.04, Dependents 0.03

## ข้อสรุป
- ❌ สมมุติฐานไม่ถูก: 0.8639 ต่ำกว่า LightGBM (0.8648) นิดเดียว ถือว่าพอ ๆ กัน
- std ต่ำสุด (0.0037) = ผลนิ่งที่สุดทุก fold, overfit gap 0.03 เท่า LightGBM
- importance กระจายกว่าตัวอื่น (age, DebtRatio ขึ้นมา) เพราะวัดคนละแบบ → เหมาะเอาไปผสม (Blending) กับ LightGBM
