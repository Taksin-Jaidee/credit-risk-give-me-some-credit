---
tags: [credit-risk, experiment, random-forest]
model: Random Forest
data: c0
features: f0
cv_auc: 0.8402
---

# Random Forest c0/f0 — Baseline

กลับไป [[00 ภาพรวมโปรเจค]] · เทียบกับ [[LightGBM c0f0]]

## ตั้งค่า
| หัวข้อ | ค่า |
|---|---|
| ไฟล์ | `notebooks/08_random_forest_c0f0.ipynb` |
| ข้อมูล / Feature | ต้นฉบับ (c0) / ไม่เพิ่ม (f0) |
| เติมค่าว่าง | **median** ใน pipeline (คิดจาก 4 ส่วนที่เทรน) |
| โมเดล | `RandomForestClassifier(random_state=42, n_jobs=-1)` ค่าตั้งต้น 100 ต้น ต้นไม้โตจนสุด |
| วัดผล | StratifiedKFold 5 fold, random_state=42 |
| เวลารัน | ~40 วินาที |

## หลักการ (ต่างจาก boosting)
- **Bagging**: ต้นไม้ 100 ต้นแต่ละต้นเห็นข้อมูลสุ่มต่างกัน แล้วโหวตกัน
- **Boosting** (XGB/LGBM/CatBoost/HistGB): ต้นไม้ต้นใหม่แก้ข้อผิดพลาดของต้นก่อน ๆ ทีละขั้น

## สมมุติฐาน
- ต่ำกว่า boosting (~0.84–0.85) แต่คนละแบบ ใช้ผสมได้

## ผล
| fold | train | valid |
|---|---|---|
| 1 | 1.0 | 0.8355 |
| 2 | 1.0 | 0.8393 |
| 3 | 1.0 | 0.8436 |
| 4 | 1.0 | 0.8365 |
| 5 | 1.0 | 0.8460 |
| **เฉลี่ย** | **1.0** | **0.8402** (std 0.0045) |

| เกณฑ์ | TN | FP | FN | TP | recall | precision |
|---|---|---|---|---|---|---|
| 0.5 | 138,255 | 1,719 | 8,031 | 1,995 | 19.9% | 53.7% |
| 0.07 | 107,839 | 32,135 | 2,343 | 7,683 | 76.6% | 19.3% |

Importance (Gini): Revolving 0.19, DebtRatio 0.18, MonthlyIncome 0.15, age 0.13, 90 วัน 0.09, OpenCredit 0.09, 30-59 วัน 0.05, 60-89 วัน 0.05, Dependents 0.04, RealEstate 0.03

## ข้อสรุป
- ✅ สมมุติฐานถูก: 0.8402 ต่ำสุดในกลุ่มต้นไม้ (แต่ยังดีกว่า Logistic มาก)
- ⚠️ train AUC = **1.0** = ต้นไม้จำข้อมูลเทรนได้หมดทุกคน (overfit gap 0.16) เพราะค่าตั้งต้นให้ต้นไม้โตจนสุด — ปกติของ RF แต่ควรจำกัด `max_depth` / `min_samples_leaf` ถ้าจะใช้จริง
- เกณฑ์ 0.07 เตือนผิดเยอะสุด (32,135 คน)
- ⚠️ Gini importance เอียงเข้าหาคอลัมน์ที่มีค่าหลากหลาย (DebtRatio, MonthlyIncome มีค่าไม่ซ้ำเยอะ) จึงขึ้นอันดับสูง ไม่ได้แปลว่าสำคัญจริง — เชื่อ permutation importance ของ [[HistGB c0f0]] มากกว่า
