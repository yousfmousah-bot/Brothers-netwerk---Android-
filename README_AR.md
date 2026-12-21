# Brothers Network – تطبيق Android

هذا مشروع Android Studio يفتح موقع Brothers Network الحالي داخل تطبيق Android:

- الموقع: https://brothers-network.vercel.app/
- اسم التطبيق: Brothers Network
- معرّف الحزمة: `com.htmlapp.brothersnetwerk.r9sm`
- الإصدار: 1.0.1 (versionCode 4)
- أقل إصدار Android: Android 7.0 (API 24)
- target SDK: 36

## ما الذي يفعله التطبيق؟

- يعرض الموقع الحالي داخل التطبيق مع دعم JavaScript وDOM Storage.
- يبقي التنقل داخل نطاق الموقع في التطبيق.
- يفتح روابط واتساب والهاتف والبريد والروابط الخارجية في التطبيقات المناسبة على الجهاز.
- يدعم زر الرجوع للتنقل داخل صفحات الموقع.
- يعرض شاشة إعادة المحاولة عند تعذر تحميل الموقع.
- يستخدم أيقونة Brothers Network المرفقة.

## فتح المشروع في Android Studio

1. فك ضغط الملف بالكامل.
2. افتح Android Studio.
3. اختر **Open** ثم اختر مجلد `BrothersNetwork_Android` الذي يحتوي على `settings.gradle`.
4. وافق على تثبيت Android SDK Platform 36 وGradle Plugin إذا طلب البرنامج ذلك.
5. انتظر انتهاء **Gradle Sync**.
6. لتجربة التطبيق على هاتف موصول USB اختر **Run**.

## إنشاء ملف AAB موقّع للنشر على Google Play

1. من Android Studio اختر **Build**.
2. اختر **Generate Signed Bundle / APK**.
3. اختر **Android App Bundle** ثم **Next**.
4. اختر **Create new** لإنشاء ملف Keystore جديد، أو استخدم Keystore تملكه بالفعل.
5. احفظ ملف Keystore وكلمات مروره في مكان آمن جداً ولا ترسلها لأي شخص.
6. اختر نوع البناء **release** ثم أكمل الخطوات.
7. سيظهر ملف AAB داخل `app/build/outputs/bundle/release/`.

> تنبيه: لا ترفع ملف AAB غير موقّع إلى Google Play Console. ملف AAB الذي ينتجه مسار GitHub Actions المرفق غير موقّع؛ استخدم Android Studio لإنتاج نسخة موقّعة قبل النشر.

## البناء عبر GitHub Actions

يوجد Workflow باسم **Build Android App Bundle**. بعد رفع المشروع إلى مستودع GitHub، افتح تبويب **Actions** وشغّل الـ workflow. سينتج ملف AAB غير موقّع كـ Artifact للاختبار فقط؛ يجب توقيعه قبل النشر.

## ملاحظات مهمة

- هذا التطبيق عبارة عن WebView wrapper للموقع المنشور، وليس إعادة كتابة كاملة لخدمات الموقع كتطبيق Native.
- أي تحديث تنشره على الموقع سيظهر داخل التطبيق عند فتحه، ما دام عنوان الموقع نفسه.
- لم يتم تغيير الموقع أو إعدادات Vercel أو GitHub من خلال هذا المشروع.
- لم يتم إنشاء مفتاح توقيع نيابةً عنك؛ يجب إنشاء Keystore خاص بك والمحافظة على نسخة احتياطية منه.
