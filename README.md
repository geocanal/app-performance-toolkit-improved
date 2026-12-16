# App Performance Toolkit — Improved Edition

نسخة محسّنة من فكرة `Vidaaieg/app-performance-toolkit`، مكتوبة من الصفر
بأسلوب آمن للاستخدام على مشاريع حقيقية: فحص أولًا، موافقة برقم كل
Finding، إصلاح واحد في كل مرة، وقياس قبل وبعد. لا نسخ حرفي من الأصل؛
الأصل بلا ملف License، فاستخدم هذه النسخة كمرجعك الخاص.

## الاستخدام السريع (النهارده)

1. املأ `templates/PROJECT_PROFILE.md` مرة واحدة.
2. الصق `prompts/01_AUDIT_PASS1.md` في وكيل الكود داخل المشروع.
   دي مرحلة Read-Only: تقرير فقط، من غير أي تعديل.
3. راجع الـ Findings ووافق بالأرقام اللي عايزها بس.
4. الصق `prompts/02_FIX_PASS2.md` مع أرقام الموافقة.
5. سجّل القياسات في `templates/MEASUREMENT_LOG.md` قبل وبعد كل إصلاح.

## اختر البروفايل الصح

| البروفايل | الملف | امتى |
|---|---|---|
| داشبورد داخلي / تشغيلي | `profiles/INTERNAL_DASHBOARD.md` | أي أداة داخلية أو تشغيلية |
| تطبيق ويب عام | `profiles/PUBLIC_WEB_APP.md` | منتج للمستخدمين على الإنترنت |
| API / Backend | `profiles/API_BACKEND.md` | خدمة من غير واجهة |

كل بروفايل بيقول إيه من الـ 31 نقطة ينطبق، وإيه Not Relevant، وإيه
خطر لو اتعمل بعمياني.

## القواعد اللي اتصلحت عن الأصل

- كل Prompt فردي كان بيقول "صلّح" مباشرة. هنا مفيش إصلاح قبل Audit
  وموافقة برقم الـ Finding.
- القياس مش Lighthouse بس: زمن Endpoint، حجم Payload، عدد Queries،
  زمن Render، وp95 لو متاح.
- ممنوع Retry على عمليات غير Idempotent (إرسال إيميل/رسالة/دفع).
- ممنوع Cache من غير Invalidation واضح وتاريخ انتهاء؛ البيانات
  القديمة اللي تظهر كأنها حالية عيب Correctness.
- ممنوع Optimistic UI على أكشنات تشغيلية أو مالية أو لا يمكن التراجع
  عنها.
- Pagination لازم يحافظ على الـ Totals والفرز والتصدير.
- CDN وRedis وLoad Balancing وOpenTelemetry وRUM مش خطوات افتراضية؛
  محتاجة دليل حمل أو مشكلة مقاسة الأول.
- كل إصلاح: Commit لوحده، Diff واضح، Tests قبل وبعد، وRollback معروف.
- ممنوع لمس Production أو Deploy أو Migration من غير موافقة منفصلة.
- ممنوع طباعة قيم Secrets في أي تقرير؛ Redaction دايمًا.

## الملفات

- `prompts/01_AUDIT_PASS1.md` — برومبت الفحص الشامل (أمان + أداء + صحة)
- `prompts/02_FIX_PASS2.md` — برومبت الإصلاح بعد الموافقة
- `prompts/03_QUICK_WINS.md` — فحص سريع لأعلى 10 مكاسب محتملة
- `templates/PROJECT_PROFILE.md` — بيانات المشروع مرة واحدة
- `templates/MEASUREMENT_LOG.md` — سجل قياس قبل/بعد
- `templates/FINDING_TEMPLATE.md` — قالب كل Finding
- `profiles/` — بروفايلات التطبيق الثلاثة
- `CHECKLIST_31.md` — الـ 31 نقطة مع حكم الانطباق لكل بروفايل
