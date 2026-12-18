# 🛢️⚙️ KSA Oil & Gas Supply Chain Analytics | Excel Operations Tracker (2026)

![Excel](https://img.shields.io/badge/Microsoft%20Excel-365%20%7C%20Advanced-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Functions](https://img.shields.io/badge/Lookup%20Engine-VLOOKUP%20%7C%20XLOOKUP%20%7C%20HLOOKUP-0F2C59?style=for-the-badge)
![Logic](https://img.shields.io/badge/Decision%20Engine-Nested%20IF%20%7C%20AND%20%7C%20OR-4A148C?style=for-the-badge)
![Market](https://img.shields.io/badge/Market-Saudi%20Arabia%20(SAR)-006C35?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Production%20Ready-success?style=for-the-badge)

---

## 1. 📌 الملخص التنفيذي (Executive Summary)

نظام تحليلي متكامل لإدارة **سلاسل الإمداد والمشتريات (Supply Chain & Procurement Tracker)** محاكٍ لبيئة قطاع **النفط والغاز والبتروكيماويات في المملكة العربية السعودية** (بما يتوافق مع معايير شركات كبرى مثل أرامكو وسابك في الجبيل، ينبع، الدمام، الخبر، رأس تنورة، الخفجي، أبقيق، الرياض، وجدة).

يربط المشروع بين **4 جداول مترابطة ديناميكياً** لإدارة **20 شحنة صناعية** عبر **10 موردين استراتيجيين** و**12 معدة صناعية** بإجمالي تكلفة تشغيلية محققة **2,777,130 ريال سعودي (SAR)**، مع محرك آلي لاحتساب غرامات الجودة ورسوم التفتيش، وتصنيف أولوية الشحنات، ومعالجة أخطاء الأكواد غير المسجلة (`EQ-999`) دون أي تعطل في الحسابات.

---

## 2. 🏗️ معمارية البيانات (Data Architecture & Workbook Structure)

تم تصميم الملف وفق مبدأ **فصل البيانات المرجعية عن جدول العمليات** (Relational Lookup Design) لتقليل الأخطاء اليدوية وتسهيل التوسع المستقبلي:

| اسم الشيت | الوظيفة الرئيسية | النطاق | أداة الربط |
| :--- | :--- | :---: | :---: |
| **`Suppliers`** | سجل الموردين المعتمدين والمدن وتقييم الأداء ونوع العقد | `A3:F13` | `VLOOKUP` |
| **`Equipment`** | دليل المعدات الصناعية وأسعار الوحدات (SAR) ومدة التوريد (`EQ-ID` في العمود الأوسط) | `A3:F15` | `XLOOKUP` |
| **`Shipping_Matrix`** | مصفوفة أفقية تحدد نسب الغرامة، نوع التخزين، ورسوم التفتيش حسب الجودة (`A–D`) | `A3:F7` | `HLOOKUP` |
| **`Shipment`** | لوحة العمليات الرئيسية لربط البيانات، التسعير النهائي، وتحديد الأولوية | `A3:Q23` | `Nested IF / AND / OR` |

---

## 3. 🖼️ معاينة الشيتات (Dashboard & Sheets Preview)

### أ) سجل الموردين الاستراتيجيين (`Suppliers Directory`)
![KSA Strategic Suppliers Directory](https://github.com/ar8ms1156-sys/Data-Analysis-and-AI-85Days/blob/main/Month-2/Day-23/Pictures/Screenshot%202026-12-18%20173752.png)

### ب) دليل المعدات الصناعية والتسعير (`Equipment Catalog`)
![Industrial Equipment & Asset Catalog](https://github.com/ar8ms1156-sys/Data-Analysis-and-AI-85Days/blob/main/Month-2/Day-23/Pictures/Screenshot%202026-12-18%20173811.png)

### ج) مصفوفة الجودة ورسوم الشحن والتخزين (`Shipping Matrix`)
![Freight, Quality & Storage Matrix](https://github.com/ar8ms1156-sys/Data-Analysis-and-AI-85Days/blob/main/Month-2/Day-23/Pictures/Screenshot%202026-12-18%20173826.png)

### د) لوحة تتبع الشحنات والعمليات الرئيسية (`Shipment Operations Tracker`)
> 💡 *استبدل اسم الصورة أدناه باسم لقطة شاشة شيت `Shipment` بعد رفعها داخل مجلد `Pictures`.*
![Supply Chain & Procurement Operations Tracker](Pictures/Shipment_Tracker.png)

---

## 4. 📊 ملخص مؤشرات الأداء الرئيسية (KPIs Summary)

| مؤشر الأداء (KPI) | القيمة المحققة | الدلالة التشغيلية والمالية |
| :--- | :---: | :--- |
| **إجمالي التكلفة النهائية (`Total Final Cost`)** | **2,777,130 SAR** | إجمالي قيمة الشحنات شاملة الغرامات ورسوم التفتيش بعد عزل الكود الخاطئ (`EQ-999`). |
| **إجمالي رسوم التفتيش (`Inspection Fees`)** | **20,500 SAR** | موزعة على شحنات الفئات `B` (2,500 ريال)، `C` (6,000 ريال)، و`D` (12,000 ريال). |
| **الشحنات الحرجة (`Critical - Escalate`)** | **3 شحنات (15%)** | جودة `D` أو تأخير ≥ 7 أيام — تتطلب عزلاً (`Quarantine`) وتصعيداً فورياً للإدارة. |
| **الشحنات العاجلة مع فحص (`High - Urgent Inspection`)** | **2 شحنة (10%)** | شحنات عاجلة بتقييم جودة `C` — تخضع لإجراءات `Inspected`. |
| **الشحنات العاجلة (`High - Urgent`)** | **7 شحنات (35%)** | شحنات مطلوبة بشكل عاجل بتقييم جودة `A` أو `B`. |
| **الشحنات الطبيعية (`Normal`)** | **7 شحنات (35%)** | عمليات توريد مستقرة ضمن المعايير القياسية (`Standard`). |
| **شحنات موقوفة (`Hold - Invalid ID`)** | **1 شحنة (5%)** | الشحنة `SH-2020` (`EQ-999`) تم إيقافها وتصفير تكلفتها آلياً لحين مراجعة الكود. |

---

## 5. 💡 أبرز الرؤى التشغيلية (Key Supply Chain Insights)

* **تركّز المخاطر في فئة الجودة (`D`):** تسببت **3 شحنات فقط** (`SH-2004`, `SH-2014`, `SH-2017`) في **12,000 SAR** من إجمالي رسوم التفتيش (**58.5%** من إجمالي الرسوم)، ووصل التأخير فيها بين **8 إلى 10 أيام** مع غرامة **15%** لكل شحنة.
* **أداء الموردين:** تركزت الشحنات الحرجة لدى موردين بعينهم (`Gulf Flow Systems` و`Al-Khafji Drilling Parts`) بعقود `Per-Order` و`Spot`، في حين أظهرت العقود السنوية (`Annual`) في الجبيل ورأس تنورة التزاماً كاملاً بتقييم `A` وتأخير **0 يوم**.
* **حماية جودة البيانات (`Exception Handling`):** أثبتت حالة `SH-2020` (`EQ-999`) فعالية التصميم في منع أخطاء `#N/A` و`#VALUE!` عبر إرجاع قيمة رقمية `0` بدلاً من النصوص داخل معادلة التسعير، وتفعيل حالة الإيقاف الآلي **`Hold - Invalid ID`**.

---

## 6. 🛠️ المعادلات والمنطق البرمجي المستخدم (Excel Formulas)

```excel
// 1. VLOOKUP — سحب اسم المورد (2) والمدينة (3) من شيت Suppliers
=VLOOKUP(B2, Suppliers!$A$2:$E$11, 2, FALSE)
=VLOOKUP(B2, Suppliers!$A$2:$E$11, 3, FALSE)

// 2. XLOOKUP — بحث عكسي (من اليمين لليسار) لجلب اسم المعدة وسعر الوحدة مع معالجة الخطأ
=XLOOKUP(C2, Equipment!$C$2:$C$13, Equipment!$A$2:$A$13, "Not Found")
=XLOOKUP(C2, Equipment!$C$2:$C$13, Equipment!$D$2:$D$13, 0)

// 3. HLOOKUP — سحب نسبة الغرامة، نوع التخزين، ورسوم التفتيش من المصفوفة الأفقية
=HLOOKUP(E2, Shipping_Matrix!$B$1:$E$5, 2, FALSE)
=HLOOKUP(E2, Shipping_Matrix!$B$1:$E$5, 3, FALSE)
=HLOOKUP(E2, Shipping_Matrix!$B$1:$E$5, 4, FALSE)

// 4. IF — احتساب التكلفة النهائية للشحنة (SAR) مع حماية الكود الخاطئ
=IF(K2=0, 0, (D2*K2)*(1+L2)+N2)

// 5. Nested IF + AND/OR — محرك تصنيف أولوية الشحنات آلياً
=IF(K2=0, "Hold - Invalid ID", IF(OR(E2="D", G2>=7), "Critical - Escalate", IF(AND(F2="Yes", E2="C"), "High - Urgent Inspection", IF(F2="Yes", "High - Urgent", "Normal"))))
```

*(ملاحظة: أرقام الصفوف في المثال أعلاه تمثل الترتيب المنطقي الأولي قبل إضافة صفوف العنوان في أعلى كل شيت، ويقوم Excel بتحديثها تلقائياً عند إدراج الصفوف).*

---

## 7. 🎯 التوصيات الاستراتيجية (Strategic Recommendations)

1. **إعادة التفاوض أو التقييد على موردَي الفئة `D`:** مراجعة عقود `Gulf Flow Systems` و`Al-Khafji Drilling Parts` وربط استمرار التوريد بتحقيق حد أدنى للجودة `B` لخفض رسوم التفتيش والعزل بنسبة تتجاوز **50%**.
2. **التحول نحو العقود السنوية (`Annual Contracts`):** تعميم نموذج التوريد المعمول به مع موردِي الجبيل ورأس تنورة (`Al-Jubail Industrial Supply`، `Ras Tanura Marine & Rig`، `National Steel & Alloys`) لضمان الالتزام الزمني وخفض تكاليف التأخير.
3. **تطبيق `Data Validation` على عمود `Equipment_ID`:** تفعيل قائمة منسدلة مرتبطة بشيت `Equipment` لمنع إدخال أكواد غير معرفة مثل `EQ-999` مستقبلاً.

---

## 8. 🧰 الأدوات المستخدمة (Tech Stack)

* **Microsoft Excel:** الربط المتعدد للجداول (`VLOOKUP`, `XLOOKUP`, `HLOOKUP`)، الدوال المنطقية والشرطية المركبة (`IF`, `AND`, `OR`)، وتنسيق العملة السعودية (`﷼ / SAR`) والنسب المئوية.
* **Data Quality & Controls:** معالجة القيم المفقودة والأخطاء (`if_not_found`) وفصل الأنواع الرقمية عن النصية لضمان دقة العمليات الحسابية.

---

## 9. 🚀 طريقة التشغيل (How to Run)

1. استنساخ المستودع:
```bash
git clone [https://github.com/ar8ms1156-sys/Data-Analysis-and-AI-85Days.git](https://github.com/ar8ms1156-sys/Data-Analysis-and-AI-85Days.git)
```
2. افتح المسار `Month-2/Day-23/` وشغّل ملف الإكسيل الخاص بالمشروع (**`Aramco_SABIC_SupplyChain.xlsx`**) عبر **Microsoft Excel 365** (ضروري لدعم دالة `XLOOKUP`).
٣.
