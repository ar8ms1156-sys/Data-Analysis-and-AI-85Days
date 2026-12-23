<div align="center">

# 🏙️ Riyadh Rentals Probability Analytics
### منصة تحليلات احتمالات سوق الإيجارات السكنية في مدينة الرياض (`n = 250`)

![Status](https://img.shields.io/badge/Status-Completed-00D4FF?style=for-the-badge)
![Excel](https://img.shields.io/badge/Excel-Pivot_Tables_%26_Dynamic_UI-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Stats](https://img.shields.io/badge/Applied_Stats-Probability_%26_Distributions-FF9E2C?style=for-the-badge)
![Market](https://img.shields.io/badge/Market-Riyadh_%7C_KSA-006C35?style=for-the-badge)
![Vision 2030](https://img.shields.io/badge/KSA-Vision_2030-D4AF37?style=for-the-badge)

</div>

---

## 📌 1. الملخص التنفيذي (Executive Summary)
تحويل بيانات إعلانات إيجارات الشقق السنوية بالرياض (`Bayut` — عينة عشوائية محايدة `n = 250` بالريال السعودي `SAR`) إلى **لوحة تحكم تفاعلية (Excel Dark Mode Dashboard)** تقيس عدم اليقين في السعر وحالة التأثيث والتوزيع الجغرافي باستخدام الاحتمالات الشرطية والتوزيعات الإحصائية، دعماً لقرارات المستأجرين والمستثمرين العقاريين في إطار **رؤية السعودية 2030**.

---

## 🖥️ 2. معاينة اللوحة التفاعلية (Dashboard Preview)
<div align="center">
  <img src="[https://github.com/ar8ms1156-sys/Data-Analysis-and-AI-85Days/blob/main/Month-2/Day-25/Screenshot%202026-12-21%20190217.png?raw=true](https://github.com/ar8ms1156-sys/Data-Analysis-and-AI-85Days/blob/main/Month-2/Day-25/Screenshot%202026-12-21%20190217.png?raw=true)" alt="Riyadh Rentals Probability Analytics Dashboard" width="100%"/>
  <br/>
  <sub>تصفية تفاعلية لحظية عبر <b>Select Zone</b> و<b>Furnishing Status</b> مربوطة بجميع الجداول المحورية عبر <b>Report Connections</b>.</sub>
</div>

---

## 📊 3. مؤشرات الأداء الرئيسية (KPIs — n = 250)

| المؤشر (KPI) | القيمة | القراءة السوقية |
| :--- | :---: | :--- |
| **حجم العينة (`Selected Sample`)** | **`250`** | عينة عشوائية بـ `Rand_k` من الشقق السنوية بالريال. |
| **نسبة المفروش (`P(Furnished)`)** | **`16.00%`** | `40` مفروش مقابل `210` غير مفروش (`84.00%`). |
| **اقتصادي (`P(Price < 50K)`)** | **`22.80%`** | أقل من `50,000` ريال سنوياً. |
| **متوسط (`P(50K–100K)`)** | **`58.00%`** | الشريحة الأكبر والأكثر طلباً في الرياض. |
| **مرتفع (`P(> 100K)`)** | **`19.20%`** | شقق فاخرة ومفروشة تتركز غالباً بالشمال. |

---

## 🌍 4. الاحتمال الشرطي والاستقلالية (`North` vs `Furnished`)

| المنطقة (`Zone`) | الحصة `P(Zone)` | `P(Furnished \| Zone)` | `P(Unfurnished \| Zone)` |
| :--- | :---: | :---: | :---: |
| **North** | `72.00%` (`180`) | **`18.89%`** (`34`) | `81.11%` |
| **East** | `23.60%` (`59`) | **`1.69%`** | `98.31%` |
| **West** | `2.40%` (`6`) | **`66.67%`** | `33.33%` |
| **Central** | `2.00%` (`5`) | **`20.00%`** | `80.00%` |

* **الاستقلالية:** غير مستقلين — `P(A ∩ B) = 0.136` ≠ `P(A) × P(B) = 0.1152`، وكذلك `P(North | Furnished) = 0.850` ≠ `0.720`.
* **اختبار الفلتر (`North` + `Furnished`):** `n = 34` | `P(Furnished) = 100%` | `<50K = 5.88%` | `50K–100K = 23.53%` | **`>100K = 70.59%`**.

---

## 🔬 5. أهم النتائج الإحصائية
* **الوصف (`Part 1`):** السعر `Mean = 77,499` | `Median = 72,500` | `SD = 42,639` | `Skewness = +3.043` (التواء يمين قوي) | المدى: `19,200–420,000` ريال.
* **المتقطعة (`Part 3` — `Binomial` vs `Hypergeometric`, `n=10, N=250, K=40`):** `E(X) = 1.6` لكليهما | `Var = 1.344` مقابل `1.295` | `P(X ≥ 2) = 0.492` مقابل `0.495` (متقاربان لأن `n/N = 4% < 10%`).
* **المستمرة (`Part 4` — `Normal` vs `Exponential`):** لا يمثّل أي منهما السعر بدقة؛ `Normal` توقّع `44.2%` لشريحة `50K–100K` مقابل `51.2%` فعلياً، و`Exponential` بالغ تحت `50K` (`47.5%` مقابل `22.8%`).
* **الارتباط (`Part 5`):** `r = -0.159` (`Cov = -592,617`) — علاقة خطية سالبة ضعيفة؛ والمساحة وحدها لا تحدد الإيجار. والتركيبة الخطية `W = Price + 2×Size` تطابقت نظرياً وفعلياً (`E[W] = 77,811`، `Var(W) = 1,815,752,021`).

---

## ⚙️ 6. المعادلات الديناميكية (Anti-Break KPIs)
```excel
// P(Furnished)
=IFERROR(INDEX(G:G, MATCH("Grand Total", F:F, 0)), 0)

// P(Price < 50K)
=IFERROR(INDEX(M:M, MATCH("0-49999", L:L, 0)), 0)

// P(50K–100K)
=IFERROR(INDEX(M:M, MATCH("50000-100000", L:L, 0)), 0)
```

---

## 🎯 7. التوصيات والمحدودية
1. **فرصة التأثيث:** مع وجود `84%` غير مفروش وتركز المفروش بالشمال فوق `100K` (`70.59%`)، تأثيث الشقق المتوسطة في الشمال والشرق يرفع العائد الإيجاري.
2. **التركيز على الشريحة الوسطى (`50K–100K`):** تمثل `58%` من السوق وهي الأسرع تأجيراً.
3. **الشفافية (Limitations):** عينتا `West` (`6`) و`Central` (`5`) صغيرتان للتعميم؛ والبيانات أسعار إعلانات وليست عقوداً فعلية؛ وفرق `51.2%` مقابل `58.00%` يرجع لحدود الشريحة (`<` مقابل `<=`).

---

## 🚀 8. التشغيل والأدوات
* **الأدوات:** `Microsoft Excel` • `Pivot Tables & Charts` • `INDEX/MATCH + IFERROR` • `GitHub`
* **المسار:** `Month-2/Day-25/BS214_Riyadh_Rentals.xlsx`

```bash
git clone https://github.com/ar8ms1156-sys/Data-Analysis-and-AI-85Days.git
```

<div align="center">
  <b>Ahmed Mohammed (مودي)</b> | Data Analyst & BI Specialist
  <br/>
  <sub>BS214 Probability & Statistics • Innovation University</sub>
</div>
