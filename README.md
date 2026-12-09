# MedStock

مشروع MedStock مبني باستخدام Capacitor 7. يتضمن مسح باركود أصلياً على Android عبر Google ML Kit، مع الإبقاء على مسح المتصفح في نسخة الويب.

## بناء APK عبر GitHub Actions
1. ارفع محتويات هذا المجلد إلى مستودع GitHub في الفرع `main`.
2. افتح تبويب Actions واختر **Build MedStock APK** ثم **Run workflow**.
3. بعد نجاح البناء، افتح نتيجة التشغيل ونزّل Artifact باسم `MedStock-APK`.

يتطلب أول استخدام للماسح اتصال إنترنت لتنزيل وحدة Google Barcode Scanner عند عدم توفرها على الجهاز.
