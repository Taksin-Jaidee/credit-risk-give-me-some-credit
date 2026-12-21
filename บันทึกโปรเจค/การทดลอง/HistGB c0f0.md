---
tags: [credit-risk, experiment, histgb]
model: HistGradientBoosting
data: c0
features: f0
cv_auc: 0.8649
---

# HistGradientBoosting c0/f0 — Baseline

กลับไป [[00 ภาพรวมโปรเจค]] · เทียบกับ [[LightGBM c0f0]]

## ตั้งค่า
| หัวข้อ | ค่า |
|---|---|
| ไฟล์ | `notebooks/07_histgb_c0f0.ipynb` |
| ข้อมูล / Feature | ต้นฉบับ (c0) / ไม่เพิ่ม (f0) |
| เติมค่าว่าง / สเกล | ไม่เติม / ไม่ปรับ |
| โมเดล | `HistGradientBoostingClassifier(random_state=42)` (boosting ของ sklearn) ค่าตั้งต้นมี early stopping (กัน 10% ไว้เช็ค หยุดเองเมื่อไม่ดีขึ้น) |
| วัดผล | StratifiedKFold 5 fold, random_state=42 |
| เวลารัน | ~30 วินาที |

## สมมุติฐาน
- ใกล้ ๆ LightGBM (~0.86) เพราะใช้หลักการเดียวกัน (แบ่งค่าเป็นช่อง ๆ แบบ histogram)

## ผล
| fold | train | valid |
|---|---|---|
| 1 | 0.8898 | 0.8638 |
| 2 | 0.8804 | 0.8633 |
| 3 | 0.8904 | 0.8693 |
| 4 | 0.8851 | 0.8598 |
| 5 | 0.8896 | 0.8681 |
| **เฉลี่ย** | 0.887 | **0.8649** (std 0.0039) |

| เกณฑ์ | TN | FP | FN | TP | recall | precision |
|---|---|---|---|---|---|---|
| 0.5 | 138,717 | 1,257 | 8,152 | 1,874 | 18.7% | 59.9% |
| 0.07 | 112,983 | 26,991 | 2,359 | 7,667 | 76.5% | 22.1% |

Importance (**permutation**: สลับค่าคอลัมน์มั่ว ๆ แล้วดู AUC ตกเท่าไหร่): Revolving 0.38, 90 วัน 0.19, 30-59 วัน 0.17, 60-89 วัน 0.09, age 0.06, OpenCredit 0.03, DebtRatio 0.03, MonthlyIncome 0.02, RealEstate 0.02, Dependents 0.00

## ข้อสรุป
- ✅ สมมุติฐานถูก: **0.8649 สูงสุด** (เท่า LightGBM 0.8648 แทบเป๊ะ)
- overfit น้อยสุดในกลุ่ม boosting (gap 0.022) เพราะ early stopping หยุดก่อนจำข้อมูลเกิน
- เร็ว และไม่ต้องติดตั้งเพิ่ม (มากับ sklearn)
- permutation importance น่าเชื่อถือ (วัดจากผลกระทบต่อ AUC จริงบนชุด valid) — ยืนยัน Revolving + 3 คอลัมน์จ่ายช้า สำคัญสุด, Dependents แทบไม่ช่วย
