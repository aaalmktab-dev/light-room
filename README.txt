حزمة النشر الكاملة لتطبيق لايت روم (Lightroom)
=============================================

المحتويات:
- index.html        : التطبيق الرئيسي (100 فيديو برمجة موثق + لوحة الإدارة)
- manifest.json     : ملف تعريف تطبيق الويب التقدمي (PWA)
- service-worker.js : ملف التشغيل السريع والتخزين المؤقت
- privacy.html      : صفحة سياسة الخصوصية المطلوبة لمتجر Google Play
- icon-192.png      : أيقونة التطبيق (192x192)
- icon-512.png      : أيقونة التطبيق (512x512)

خطوات النشر السريعة:
1) للحصول على رابط عام مجاني (HTTPS):
   - ادخل على https://app.netlify.com/drop واسحب المجلد كاملًا بعد فك الضغط.
   - أو ارفع الملفات على مستودع GitHub وفعّل GitHub Pages.
   - ستحصل فورًا على رابط عام (مثل: https://your-site.netlify.app) يمكنك مشاركته مع الطلبة.

2) لتحويل الرابط إلى تطبيق أندرويد لمتجر Google Play:
   - ادخل على https://www.pwabuilder.com وضع رابط موقعك العام.
   - اختر Package for Stores -> Android لتنزيل ملف الحزمة (.aab).
   - ارفع ملف (.aab) على حسابك في Google Play Console وأدخل رابط سياسة الخصوصية:
     https://your-site.netlify.app/privacy.html
