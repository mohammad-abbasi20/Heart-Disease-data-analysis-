# 🫀 Basic Machine Learning Classification: Heart Disease Prediction

مشروع عملي (PBL) لتطبيق خطوات تعلّم الآلة الأساسية (Machine Learning Pipeline) لتصنيف أمراض القلب باستخدام مجموعة بيانات طبية حقيقية (`heart.csv`). تم إنجاز هذا المشروع كجزء من متطلبات مساق **برمجة علم البيانات والذكاء الاصطناعي (508360)** في **جامعة جدارا** – كلية تكنولوجيا المعلومات (قسم الروبوتات والذكاء الاصطناعي)[cite: 1].

---

## 📋 معلومات المشروع (Course Information)

* **المساق:** Data Science and Artificial Intelligence Programming[cite: 1]
* **رمز المساق:** `508360`[cite: 1]
* **الفصل الدراسي:** الأول – 2026/2027[cite: 1]
* **إشراف:** Ms. Nada Aljarrah[cite: 1]
* **المطور:** محمد العباسي[cite: 1] – [GitHub](https://github.com/mohammad-abbasi20)

---

## 🎯 أهداف المشروع (Objectives)

* فهم وتطبيق الخطوات الأساسية لبناء نموذج تعلّم آلة (ML Pipeline)[cite: 1].
* تحميل واستكشاف مجموعة بيانات حقيقية وتنظيفها من القيم المفقودة والتكرارات[cite: 1].
* فصل الخصائص (Features) والمتغير المستهدف (Target) وتطبيق الترميز (Encoding)[cite: 1].
* بناء وتقييم نموذجي تصنيف: **K-Nearest Neighbors (KNN)** و **Logistic Regression**[cite: 1].
* مقارنة أداء النموذجين باستخدام مقاييس التقييم والرسوم البيانية المختلفة[cite: 1].

---

## 📊 مجموعة البيانات (Dataset)

يعتمد المشروع على ملف `heart.csv` الذي يحتوي على قياسات سريرية للمرضى[cite: 1]:

| المتغير (Feature) | الوصف |
| :--- | :--- |
| `age` / `sex` | العمر والجنس |
| `cp` | نوع ألم الصدر (Chest Pain Type) |
| `trestbps` / `chol` | ضغط الدم أثناء الراحة ومستوى الكوليسترول |
| `fbs` / `restecg` | سكر الدم الصائم ونتائج تخطيط القلب أثناء الراحة |
| `thalach` / `exang` | أقصى معدل ضربات قلب والذبحة الصدرية الناتجة عن التمرين |
| `oldpeak` / `slope` | انخفاض مقطع ST وميله |
| `ca` / `thal` | عدد الأوعية الدموية الرئيسية وحالة الثلاسيميا |
| **`target`** | **المتغير المستهدف:** `0` = لا يوجد مرض، `1` = مصاب بالمرض |[cite: 1]

---

## 🛠️ المهام المنفذة (Project Pipeline)

1. **تحميل البيانات (Load the Dataset):** قراءة البيانات باستخدام `pandas` وعرض الأبعاد (`shape`)، أول 5 صفوف (`head()`)، ومعلومات الأعمدة (`info()`)[cite: 1].
2. **استكشاف البيانات وتنظيفها (Data Exploration & Cleaning):** فحص القيم المفقودة (Missing Values) وحذف الصفوف المكررة لضمان جودة ودقة تدريب النماذج[cite: 1].
3. **تصور البيانات (Data Visualization):** رسم توزيع حالات الإصابة بمرض القلب (مصاب / غير مصاب) باستخدام مخطط مناسب[cite: 1].
4. **استخراج الخصائص والترميز (Feature Extraction):** فصل المدخلات `X` عن الهدف `y` وتحويل التسميات إلى قيم رقمية (Encoding) لأن خوارزميات تعلّم الآلة تتعامل مع الأرقام فقط[cite: 1].
5. **تقسيم البيانات (Train-Test Split):** تقسيم البيانات إلى **80%** للتدريب و **20%** للاختبار مع تثبيت `random_state` لضمان إمكانية إعادة الإنتاج (Reproducibility)[cite: 1].
6. **بناء نماذج التصنيف (Classification Models):** تدريب واختبار نموذجي **KNN** و **Logistic Regression** وحساب دقة كل منهما[cite: 1].
7. **مقارنة الأداء والتصور البياني (Model Comparison):**
   * جدول مقارنة يشمل `Accuracy` و `Precision` و `Recall` و `F1-Score`[cite: 1].
   * مخطط أعمدة (Bar Chart) لمقارنة الدقة ومخطط أعمدة مجمّع (Grouped Bar Chart) للمقاييس الأربعة[cite: 1].
   * مصفوفات الارتباك (Confusion Matrices) جنباً إلى جنب لتحديد النموذج الأقل في الأخطاء السلبية الكاذبة (False Negatives)[cite: 1].
   * مقارنة دقة التدريب مقابل دقة الاختبار (Training vs. Test Accuracy)[cite: 1].
   * مخطط خطي لدقة نموذج KNN لقيم `k` من `1` إلى `20` مع تحديد أفضل قيمة لـ `k`[cite: 1].

---

## 📈 ملخص النتائج (Results Summary)

| النموذج (Model) | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Logistic Regression** | `[أدخل القيمة]` | `[أدخل القيمة]` | `[أدخل القيمة]` | `[أدخل القيمة]` |
| **KNN (Best k = [القيمة])** | `[أدخل القيمة]` | `[أدخل القيمة]` | `[أدخل القيمة]` | `[أدخل القيمة]` |

> **الاستنتاج:** [اكتب هنا سطرين يوضحان أي نموذج أعطى أداءً أفضل ولماذا، بناءً على الدقة وعدد الحالات السلبية الكاذبة False Negatives][cite: 1].

---

## 💻 المكتبات المستخدمة وخطوات التشغيل (How to Run)

### المتطلبات:
* Python 3.x
* `pandas`
* `numpy`
* `matplotlib` / `seaborn`
* `scikit-learn`

### التشغيل:
```bash
# 1. تثبيت المكتبات
pip install pandas numpy matplotlib seaborn scikit-learn

# 2. تشغيل الـ Notebook أو ملف البايثون
jupyter notebook heart_disease_classification.ipynb
