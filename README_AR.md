# Hussein Study Camp — نسخة جاهزة للبناء

هذا المجلد يحتوي على جميع التعديلات والإصلاحات جاهزة بالكامل:
- إضافة **الوضع الليلي (Dark Mode)** في الشريط العلوي مع حفظ الاختيار تلقائياً.
- إصلاح ملف البناء `app/build.gradle` لتجنب تعارض مكتبات Kotlin.
- إصلاح مسار GitHub Actions `.github/workflows/build-apk.yml`.
- تحسين `MainActivity.java` وحفظ النسخ الاحتياطية مباشرة في مجلد Downloads على الهاتف.

## خطوات الرفع على GitHub واستخراج الـ APK
1. فك الضغط عن الملف المضغوط.
2. أنشئ مستودعاً جديداً على GitHub (أو افتح مستودعاً فارغاً) واضغط **uploading an existing file**.
3. افتح مجلد `HusseinStudyCampAndroid` وحدد جميع الملفات والمجلدات بداخله (`Ctrl + A`) واسحبها إلى المتصفح، ثم اضغط **Commit changes**.
4. افتح تبويب **Actions** وانتظر اكتمال البناء وظهور علامة الصح الخضراء، ثم حمّل **Hussein-Study-Camp-APK** من قسم **Artifacts** في الأسفل.
