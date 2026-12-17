```markdown
# Google-Maps-Scrapper

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.8%20%7C%203.9-blue.svg)](https://www.python.org/)
[![Playwright](https://img.shields.io/badge/Powered%20by-Playwright-2EAD33.svg)](https://playwright.dev/)

سكربت بايثون يعتمد على مكتبة **Playwright** لاستخراج البيانات (**Web Scraping**) من خرائط جوجل (**Google Maps**)، وصُمّم لجمع معلومات الأنشطة التجارية مثل الاسم، العنوان، الموقع الإلكتروني، رقم الهاتف، التقييمات والمراجعات، وغيرها.

> **تنبيه المتطلبات الأساسية:** لم يُختبر السكربت مع أحدث إصدارات بايثون ولا يُنصح باستخدامها معه.

---

## التواصل والمشاريع المخصصة

للمشاريع المخصصة في استخراج البيانات، يمكنك التواصل عبر **Upwork** أو **LinkedIn**:

<a href="https://www.upwork.com/freelancers/~01dbb4d47d167c2d43" target="_blank">
  <img src="https://img.shields.io/badge/Upwork-6FDA44?style=for-the-badge&logo=upwork&logoColor=white" alt="Upwork" />
</a>
<a href="https://www.linkedin.com/in/zohaibbashir" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>

---

## جدول المحتويات

- [المتطلبات الأساسية](#المتطلبات-الأساسية)
- [الفروع المتعددة](#الفروع-المتعددة)
- [الميزات الرئيسية](#الميزات-الرئيسية)
- [التثبيت](#التثبيت)
- [الاستخدام](#الاستخدام)
- [مثال](#مثال)
- [ملاحظات](#ملاحظات)
- [مثال مرئي (فيديو)](#مثال-مرئي-فيديو)
- [الرخصة](#الرخصة)

---

## المتطلبات الأساسية

- **Python 3.8 أو 3.9** *(قد لا تتوافق الإصدارات Python 3.10+ مع بعض التبعيات المحددة في المستودع)*.
- تثبيت متصفح **Google Chrome** أو **Chromium** لاستخدامه مع **Playwright**.

---

## الفروع المتعددة

يحتوي المستودع حالياً على 3 فروع (**Branches**):

- **`main`**: الفرع الرئيسي الموصى به.
- **`Latest Libraries`** *(أو الفرع المقابل له)*: مخصص للتوافق مع أحدث المكتبات، ولكنه قد يسبب بعض المشكلات (يُفضّل استخدام فرع `main`).
- **`Linux`**: دعم خاص بنظام **Linux** في حال عدم عمل فرع `main` بالشكل المطلوب.

---

## الميزات الرئيسية

- **استخراج البيانات:** جمع بيانات الأنشطة التجارية من نتائج خرائط جوجل مثل الاسم، العنوان، الموقع الإلكتروني، وبيانات التواصل.
- **تحليل المراجعات:** استخراج عدد المراجعات ومتوسط التقييمات لتقييم سمعة النشاط التجاري عبر الإنترنت.
- **تحديد أنواع الخدمات:** الكشف عما إذا كان النشاط يوفر التسوق داخل المتجر، أو الاستلام من المتجر، أو التوصيل.
- **ساعات العمل:** استخراج مواعيد وأوقات تشغيل النشاط التجاري.
- **استخراج النبذة التعريفية:** جلب الوصف أو المعلومات التمهيدية عن النشاط التجاري عند توفرها.
- **تنظيف البيانات:** تنقية البيانات وتنظيمها وإزالة الأعمدة الزائدة أو غير الضرورية.
- **التصدير إلى CSV:** حفظ البيانات المنظفة في ملف `CSV` لتسهيل تحليلها أو ربطها بأدوات أخرى.

---

## التثبيت

1. استنساخ المستودع والانتقال إلى مجلد المشروع:

   ```bash
   git clone [https://github.com/zohaibbashir/Google-Maps-Scrapper.git](https://github.com/zohaibbashir/Google-Maps-Scrapper.git)
   cd google-maps-scraper

```

2. تثبيت تبعيات بايثون:
```bash
pip install -r requirements.txt

```


3. تثبيت متصفحات Playwright:
```bash
playwright install

```



---

## الاستخدام

شغّل السكربت مع تحديد عبارة البحث وعدد النتائج المطلوبة:

```bash
python main.py -s "Turkish Restaurants in Toronto Canada" -t 20

```

### الخيارات المتاحة

| الخيار | الوصف | القيمة الافتراضية |
| --- | --- | --- |
| `-s`, `--search` | عبارة البحث في خرائط جوجل | `"turkish stores in toronto Canada"` |
| `-t`, `--total` | عدد النتائج المطلوب استخراجها | `1` |
| `-o`, `--output` | مسار ملف `CSV` الناتج | `result.csv` |
| `--append` | إلحاق النتائج الجديدة بملف الإخراج الحالي بدلاً من الكتابة فوقه | معطّل |

---

## مثال

إلحاق نتائج جديدة بملف `CSV` موجود مسبقاً:

```bash
python main.py -s "Turkish Restaurants in Toronto Canada" -t 20 -o toronto_turkish_restaurants.csv --append

```

سيقوم السكربت بتشغيل نافذة المتصفح، وإجراء البحث، والبدء في استخراج البيانات. ستظهر مراحل التقدم في الطرفية (**Terminal**)، وسيتم حفظ النتائج في ملف `CSV` المحدد. عند استخدام الخيار `--append`، تُضاف السجلات الجديدة إلى نهاية الملف دون حذف البيانات السابقة.

---

## ملاحظات

* يفتح السكربت نافذة متصفح مرئية (غير مخفية / `headless=False`) أثناء عملية الاستخراج.
* قد تتغير بنية **DOM** في خرائط جوجل من وقت لآخر مما قد يؤثر على عمل السكربت؛ في حال حدوث ذلك، يُنصح بتحديث محددات **XPath** داخل ملف `main.py`.
* تجنّب تشغيل عدد كبير من عمليات الاستخراج خلال فترة قصيرة لتقليل احتمالية الحظر من قِبل جوجل.

---

## مثال مرئي (فيديو)

[مشاهدة العرض المرئي على LinkedIn](https://www.linkedin.com/posts/zohaibbashir_python-data-webscraping-activity-7093920891411062784-flEQ)

---

## الرخصة

هذا المشروع مرخّص بموجب رخصة [MIT](https://www.google.com/search?q=LICENSE).

```

<ElicitationsGroup message="يمكنك تطوير ملف README.md أكثر ليتناسب مع مستودعك عبر:">
  <Elicitation label="إضافة قسم لملفات المشروع وهيكلها" query="أضف قسماً إلى ملف README.md يشرح هيكل ملفات المشروع وكيفية المساهمة (Contributing)."/>
  <Elicitation label="توحيد اتجاه النص العربي والإنجليزي لـ GitHub" query="أضف توجيهات HTML المناسبة لملف README.md على GitHub حتى يظهر النص العربي والروابط والأكواد بأفضل شكل ممكن."/>
</ElicitationsGroup>

```
