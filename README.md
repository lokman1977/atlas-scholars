# أطلس العلماء الوسطيين (Atlas of Moderate Scholars)

منصة مرجعية وسطية موثّقة لاكتشاف العلماء والمذاهب الأربعة (الحنفي، المالكي، الشافعي، الحنبلي) والمجامع الفقهية حسب نوع الفتوى والاحتياج.

## محتويات الحزمة الجاهزة للنشر (GitHub Pages + PWA)

- `index.html` — الموقع التفاعلي الكامل (دليل البحث، الأطلس 20 عالماً، الخريطة الزمنية، المجامع، الميثاق وجدول التحكيم).
- `manifest.json` — ملف تعريف تطبيق الهاتف (PWA).
- `sw.js` — ملف Service Worker للعمل دون إنترنت.
- `atlas_icon.svg` — أيقونة التطبيق.
- `atlas_schema_v1.json` — هيكلة قاعدة البيانات.
- `COMMITTEE_HANDBOOK.md` — دليل اللجنة العلمية وجدول المراجعة الثلاثية.
- `.nojekyll` — لتجاوز معالجة Jekyll على GitHub Pages.

## خطوات التفعيل على GitHub Pages

1. أنشئ مستودعاً عاماً (`Public`) على GitHub، مثلاً `atlas-scholars`.
2. ارفع الملفات الموجودة داخل هذه الحزمة مباشرةً إلى جذر المستودع (`Add file` → `Upload files` → `Commit changes`).
3. ادخل إلى `Settings` → `Pages`.
4. تحت `Build and deployment` اختر `Deploy from a branch` ثم `main` و`/ (root)` واضغط `Save`.
5. بعد دقيقة تقريباً سيعمل الموقع عبر `https://<username>.github.io/atlas-scholars/` مع دعم التثبيت كتطبيق هاتف (PWA).

> **تنبيه عند التحديث لاحقاً:** عند رفع تعديلات جديدة، عدّل `CACHE_NAME` في السطر الأول من `sw.js` (مثلاً إلى `atlas-scholars-v1.1`) لتحديث التطبيق على هواتف المستخدمين.
