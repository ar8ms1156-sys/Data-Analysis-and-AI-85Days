# 📡 Saudi Telecom Subscriptions & Billing Analytics | STC & Mobily (Q4 2026)

![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Structured References](https://img.shields.io/badge/Structured_References-Dynamic_Tables-0F4C81?style=for-the-badge)
![Data Validation](https://img.shields.io/badge/Data_Validation-Quality_Control-2E7D32?style=for-the-badge)
![ZATCA VAT 15%](https://img.shields.io/badge/ZATCA_VAT-15%25_Compliant-006C35?style=for-the-badge)
![Region](https://img.shields.io/badge/Region-Saudi_Arabia-006C35?style=for-the-badge)

---

## 📌 1. الملخص التنفيذي (Executive Summary)

نظام ديناميكي في **Microsoft Excel** لإدارة وتحليل اشتراكات وفوترة باقات الاتصالات والألياف البصرية (**STC** و**موبايلي**) في المملكة العربية السعودية (**الرياض، جدة، الدمام، الخبر**) للربع الرابع 2026، متوافق مع لوائح **ضريبة القيمة المضافة السعودية (15% VAT)** ومزود بتقرير تنفيذي لحظي لمراقبة التدفقات النقدية وحالات التحصيل.

---

## 🖼️ 2. معاينة الجداول والتقارير (Sheets Preview)

### أولاً: سجل الاشتراكات والفوترة الديناميكي (`Subscriptions_Data`)
![Subscriptions Data Table](Pictures/Screenshot%202026-11-30%20182614.png)

### ثانياً: الملخص التنفيذي ومؤشرات الفوترة (`Executive_Summary`)
![Executive Summary Report](Pictures/Screenshot%202026-11-30%20182647.png)

---

## 📊 3. ملخص مؤشرات الأداء الرئيسية (KPIs Summary)

| مؤشر الأداء (KPI) | القيمة | الدلالة المالية والتشغيلية |
| :--- | :---: | :--- |
| **إجمالي المشتركين (Total Subscribers)** | **20 مشتركاً** | إجمالي الاشتراكات النشطة المسجلة في السجل للربع الرابع. |
| **الإيراد الأساسي قبل الضريبة (Base Revenue)** | **7,149.00 SAR** | صافي قيمة الباقات الشهرية قبل احتساب ضريبة القيمة المضافة. |
| **إجمالي ضريبة القيمة المضافة (VAT 15%)** | **1,072.35 SAR** | إجمالي الضريبة المستحقة وفق متطلبات هيئة الزكاة والضريبة والجمارك (ZATCA). |
| **إجمالي الإيرادات شامل الضريبة (Total Revenue)** | **8,221.35 SAR** | القيمة الإجمالية للفواتير المصدرة شاملة الضريبة. |
| **متوسط فاتورة المشترك (Average Bill per User)** | **411.07 SAR** | متوسط الإنفاق الشهري للعميل الواحد شامل الضريبة. |

---

## 💡 4. التحليلات العميقة ورؤى السوق (Market & Billing Insights)

### أولاً: حصة مزودي الخدمة (Provider Revenue Split)
* **شركة الاتصالات السعودية (STC):** تتصدر الإيرادات بقيمة **5,196.85 SAR** (**63.2%** من الإجمالي عبر **11 مشتركاً**)، مدعومة بباقات الألياف البصرية عالية القيمة (`فايبر 300` و`فايبر 500`) وباقات المفوتر (`مفوتر 4 بلس`).
* **شركة موبايلي (Mobily):** تحقق إيرادات بقيمة **3,024.50 SAR** (**36.8%** من الإجمالي عبر **9 مشتركين**)، مع تمركز قوي في باقات `مفوتر 300` و`مفوتر 400` وباقات الألياف البصرية.

### ثانياً: كفاءة التحصيل وحالات السداد (Collection Efficiency)
* **المبالغ المحصّلة (`مسدد`):** **6,720.60 SAR** (**81.7%** من الإيرادات عبر **15 مشتركاً**).
* **المستحقات المتأخرة (`متأخر`):** **1,201.75 SAR** (**14.6%** من الإيرادات لدى **3 مشتركين** فقط)، وتتركز في باقات الفايبر والمفوتر مرتفعة القيمة (`SUB-1003`، `SUB-1008`، `SUB-1012`).
* **فواتير تحت المعالجة (`قيد السداد`):** **299.00 SAR** (**3.6%** من الإيرادات لدى **مشتركين اثنين**).

---

## 🛠️ 5. هندسة البيانات والمعادلات (Data Architecture & Formulas)

1. **التنظيف وضبط الجودة (`Data Cleaning & Validation`):**
   * إزالة المسافات الزائدة (`TRIM`)، توحيد صيغة التواريخ (`yyyy/mm/dd`)، وحفظ صيغة الجوال السعودي (`05xxxxxxxx`).
   * تقييد عمود `Payment_Status` بقائمة منسدلة (`Data Validation`) تمنع الأخطاء الإملائية (`مسدد`، `متأخر`، `قيد السداد`).
2. **التسميات التلقائية ومعادلات التجميع (`Structured References`):**

```excel
// حساب ضريبة القيمة المضافة (15%) والإجمالي داخل الجدول الرسمي (Telecom_Subscriptions)
VAT_15_SAR         = [@[Monthly_Fee_SAR]] * 0.15
Total_With_VAT_SAR = [@[Monthly_Fee_SAR]] + [@[VAT_15_SAR]]

// معادلات التلخيص الديناميكي في شيت الملخص التنفيذي (Executive_Summary)
Total_Subscribers  = COUNTA(Telecom_Subscriptions[Sub_ID])
Paid_Amount        = SUMIF(Telecom_Subscriptions[Payment_Status], "مسدد", Telecom_Subscriptions[Total_With_VAT_SAR])
Overdue_Amount     = SUMIF(Telecom_Subscriptions[Payment_Status], "متأخر", Telecom_Subscriptions[Total_With_VAT_SAR])
STC_Revenue        = SUMIF(Telecom_Subscriptions[Provider], "STC", Telecom_Subscriptions[Total_With_VAT_SAR])
```

---

## 🎯 6. التوصيات الاستراتيجية لحل مشكلات التحصيل والنمو (Actionable Recommendations)

1. **معالجة تعثر باقات القيمة العالية (High-Ticket Overdue Recovery):**
   * **المشكلة:** **14.6% من إجمالي الإيرادات (1,201.75 SAR)** متأخرة لدى **3 عملاء فقط** في باقات الفايبر والمفوتر (`SUB-1003`، `SUB-1008`، `SUB-1012`).
   * **الحل:** ربط السداد بالخصم المباشر عبر بطاقات مدى أو تفعيل تنبيهات سداد آلية عبر **سداد (SADAD)** قبل موعد الاستحقاق بـ 3 أيام مع تعليق ترقية الباقة لحين تسوية المتأخرات.
2. **تحويل عملاء مسبق الدفع إلى باقات المفوتر والفايبر (Prepaid-to-Postpaid Migration):**
   * **المشكلة:** انخفاض متوسط العائد الشهري للباقات مسبقة الدفع (`سوا` ومسبق الدفع بقيمة **115–172.50 SAR** شاملة الضريبة) مقارنة بمتوسط الفاتورة العام (**411.07 SAR**).
   * **الحل:** تقديم عروض ترقية بخصم أول شهرين لعملاء مسبق الدفع الملتزمين بالسداد لنقلهم إلى باقات `مفوتر 300` أو `فايبر 200` لرفع الإيراد الشهري المتكرر (MRR).
3. **إغلاق فجوة الفواتير المعلقة (`قيد السداد`):**
   * **المشكلة:** وجود **299.00 SAR** معلقة لدى مشتركين دون حسم حالتها المالية.
   * **الحل:** تحديد سقف زمني أقصاه **48 ساعة** لحالة `قيد السداد` قبل تحويلها آلياً إلى `متأخر` لضمان دقة تقارير التدفق النقدي الأسبوعية.

---

## ⚙️ 7. التقنيات المستخدمة وطريقة التشغيل (Tech Stack & Run)

* **الأدوات:** `Microsoft Excel` (`Excel Tables`, `Structured References`, `Data Validation`, `SUBTOTAL`, `SUMIF`, `COUNTIF`).
* **التشغيل:** انسخ المستودع وافتح ملف **`Saudi_Telecom_Subscriptions_Log.xlsx`** داخل مسار `Month-2/Day-20`:

```bash
git clone https://github.com/ar8ms1156-sys/Data-Analysis-and-AI-85Days.git
```
