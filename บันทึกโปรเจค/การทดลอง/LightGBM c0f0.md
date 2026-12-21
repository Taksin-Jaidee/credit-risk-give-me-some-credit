---
tags: [credit-risk, experiment, lightgbm]
model: LightGBM
data: c0
features: f0
cv_auc: 0.8648
---

# LightGBM c0/f0 — Baseline

กลับไป [[00 ภาพรวมโปรเจค]] · เทียบกับ [[XGBoost c0f0]] และ [[Logistic c0f0 (median)]]

## ตั้งค่า
| หัวข้อ | ค่า |
|---|---|
| ไฟล์ | `notebooks/05_lightgbm_c0f0.ipynb` |
| ข้อมูล | ต้นฉบับ ไม่ clean (c0) |
| Feature | ไม่เพิ่ม (f0) |
| เติมค่าว่าง | ไม่เติม (LightGBM จัดการเอง) |
| ปรับสเกล | ไม่ปรับ |
| โมเดล | `LGBMClassifier(random_state=42, verbose=-1)` ค่าตั้งต้น ยังไม่จูน |
| วัดผล | StratifiedKFold 5 fold, random_state=42 (แบ่งเหมือนทุกรอบ) |

## สมมุติฐาน
- AUC ใกล้ ๆ XGBoost (เป็นโมเดลต้นไม้เหมือนกัน) แต่รันเร็วกว่า

## ผล
| fold | train AUC | valid AUC | Logistic valid |
|---|---|---|---|
| 1 | 0.8949 | 0.8633 | 0.6915 |
| 2 | 0.8945 | 0.8641 | 0.7029 |
| 3 | 0.8938 | 0.8693 | 0.6971 |
| 4 | 0.8954 | 0.8586 | 0.6964 |
| 5 | 0.8929 | 0.8689 | 0.7047 |
| **เฉลี่ย** | **0.894** | **0.8648** (std 0.0044) | 0.6985 |

| เกณฑ์ | TN | FP | FN | TP | recall | precision |
|---|---|---|---|---|---|---|
| 0.5 | 138,652 | 1,322 | 8,107 | 1,919 | 19.1% | 59.2% |
| 0.07 | 113,378 | 26,596 | 2,371 | 7,655 | 76.4% | 22.3% |

Feature importance (**total gain** ปรับให้รวม = 1, เฉลี่ย 5 fold):

| อันดับ | คอลัมน์ | importance |
|---|---|---|
| 1 | RevolvingUtilization | 0.317 |
| 2 | NumberOfTimes90DaysLate | 0.313 |
| 3 | 30-59 วัน | 0.120 |
| 4 | 60-89 วัน | 0.064 |
| 5 | age | 0.045 |
| 6 | DebtRatio | 0.043 |
| 7 | MonthlyIncome | 0.041 |
| 8 | OpenCredit | 0.029 |
| 9 | RealEstate | 0.019 |
| 10 | Dependents | 0.008 |

## เทียบ 3 โมเดล
| | Logistic | XGBoost | **LightGBM** |
|---|---|---|---|
| Validation AUC | 0.6985 | 0.8559 | **0.8648** |
| train − valid (overfit) | ~0 | 0.06 | **0.03** |
| เกณฑ์ 0.07: TP | 6,083 | 7,450 | **7,655** |
| เกณฑ์ 0.07: FP | 42,272 | 26,250 | 26,596 |

## ข้อสรุป
- ✅ LightGBM ดีที่สุดตอนนี้: AUC **0.8648** (+0.009 จาก XGBoost)
- overfit น้อยกว่า XGBoost ครึ่งหนึ่ง (gap 0.03 vs 0.06) เพราะค่าตั้งต้นของ LightGBM "ระวังตัว" กว่า (learning_rate 0.1 vs 0.3 ของ XGBoost, และต้องมีอย่างน้อย 20 คนต่อใบ)
- ⚠️ importance ที่นี่เป็น **total gain** (gain รวมทุกครั้ง) ส่วนของ XGBoost เป็น **gain เฉลี่ยต่อครั้ง** → Revolving ซึ่งถูกใช้ถามบ่อยเลยขึ้นอันดับ 1 เทียบตัวเลขตรง ๆ กับ XGBoost ไม่ได้
- ทั้ง 2 แบบยืนยันว่า Revolving สำคัญมาก (Logistic ให้เกือบ 0 เพราะ StandardScaler บีบ)

## ทำต่อ
- [ ] f1: เพิ่ม feature จาก [[EDA สิ่งที่เจอ]] ลองกับ LightGBM (ตัวที่ดีที่สุดตอนนี้)
- [ ] จูน LightGBM
- [ ] SHAP
