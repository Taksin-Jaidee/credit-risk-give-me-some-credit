---
tags: [credit-risk, experiment, logistic]
model: Logistic Regression
data: c0
features: f0
cv_auc: 0.6985
---

# Logistic c0/f0 (median) — Baseline

กลับไป [[00 ภาพรวมโปรเจค]]

## ตั้งค่า
| หัวข้อ | ค่า |
|---|---|
| ไฟล์ | `notebooks/02_logistic_median_c0f0.ipynb` |
| ข้อมูล | ต้นฉบับ ไม่ clean (c0) |
| Feature | ไม่เพิ่ม (f0) |
| เติมค่าว่าง | median (`SimpleImputer(strategy="median")`) |
| ปรับสเกล | StandardScaler |
| โมเดล | `LogisticRegression(max_iter=1000)` (L2, C=1.0) |
| วัดผล | StratifiedKFold 5 fold, shuffle, random_state=42 |

## สมมุติฐาน
- ได้คะแนนตั้งต้นไว้เทียบรอบหลัง ๆ (ยังไม่ทำอะไรกับข้อมูล)

## ผล
| fold | train AUC | valid AUC |
|---|---|---|
| 1 | ~0.699 | 0.6915 |
| 2 | ~0.699 | 0.7029 |
| 3 | ~0.699 | 0.6971 |
| 4 | ~0.699 | 0.6964 |
| 5 | ~0.699 | 0.7047 |
| **เฉลี่ย** | | **0.6985** (std 0.0053) |

| เกณฑ์ | TN | FP | FN | TP | recall | precision |
|---|---|---|---|---|---|---|
| 0.5 | 139,652 | 322 | 9,605 | 421 | 4.2% | 56.7% |
| 0.07 | 97,702 | 42,272 | 3,943 | 6,083 | 60.7% | 12.6% |

Coefficient (เรียงตามขนาด): 60-89 วัน −3.87, 30-59 วัน +2.10, 90 วัน +1.93, MonthlyIncome −0.46, age −0.42, Dependents +0.11, RealEstate +0.08, DebtRatio −0.06, OpenCredit −0.04, Revolving −0.01

## ข้อสรุป
- AUC ต่ำ (0.70) เพราะข้อมูลสกปรก: รหัส 96/98, ค่าสุดโต่ง, DebtRatio เพี้ยน
- coefficient 60-89 วัน ติดลบ (−3.87) แปลก — น่าจะเพราะรหัส 96/98 ซ้ำกันใน 3 คอลัมน์ (ยังไม่ทดสอบ)
- Revolving ได้ค่าเกือบ 0 — น่าจะเพราะ StandardScaler ถูกค่าสุดโต่ง (max 50,708) บีบ (ภายหลัง XGBoost ให้ Revolving สำคัญอันดับ 4 → สนับสนุน)
- train ≈ valid → ไม่ overfit แต่โมเดลง่ายเกินไป
