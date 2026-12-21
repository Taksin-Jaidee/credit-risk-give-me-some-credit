---
tags: [credit-risk, experiment, logistic]
model: Logistic Regression
data: c0
features: f0
cv_auc: 0.6985
---

# Logistic c0/f0 (mean) — เติมค่าว่างด้วย mean

กลับไป [[00 ภาพรวมโปรเจค]] · เทียบกับ [[Logistic c0f0 (median)]]

## ตั้งค่า
เหมือน [[Logistic c0f0 (median)]] ทุกอย่าง ต่างแค่ `SimpleImputer(strategy="mean")`
ไฟล์: `notebooks/03_logistic_mean_c0f0.ipynb`

## สมมุติฐาน
- MonthlyIncome มีค่าสุดโต่ง mean จึงสูงกว่า median อาจทำให้ผลเปลี่ยน
- คาดว่าแทบไม่ต่าง เพราะช่องว่างทุกช่องถูกเติมด้วยเลขเดียวกันอยู่ดี

## ผล
| | median | mean |
|---|---|---|
| Validation AUC | 0.6985 | 0.6985 |
| เกณฑ์ 0.07: TP / FP | 6,083 / 42,272 | 6,092 / 42,243 |
| เกณฑ์ 0.5: TP | 421 | 416 |
| coef MonthlyIncome | −0.4625 | −0.4545 |

## ข้อสรุป
- ✅ สมมุติฐาน "แทบไม่ต่าง" ถูก
- เหมือนให้เด็กที่ไม่ส่งการบ้านได้คะแนนเท่ากันทุกคน จะให้ 5 หรือ 6 ก็เท่ากันอยู่ดี → โมเดลยังแยกกลุ่มที่ว่างไม่ได้
- ทางที่น่าจะช่วยกว่า: เพิ่ม **ธง income_missing** (ดู [[EDA สิ่งที่เจอ]])
