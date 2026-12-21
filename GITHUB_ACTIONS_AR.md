# تجهيز بناء Brothers Network عبر GitHub Actions

## محتويات المشروع
هذا مجلد مشروع Android Studio، ويحتوي على Workflow للبناء السحابي بواسطة GitHub Actions.

## خطوات التشغيل
1. فك ضغط ملف ZIP على الكمبيوتر.
2. افتح https://github.com/new وأنشئ مستودعاً جديداً باسم `BrothersNetwork-Android`.
3. اجعل المستودع Private، ثم أنشئه.
4. من صفحة المستودع اختر Add file ثم Upload files.
5. افتح مجلد `BrothersNetwork_Android` على الكمبيوتر وحدد **كل ما بداخله** (بما في ذلك مجلد `.github`) واسحبه إلى صفحة GitHub.
6. اضغط Commit changes.
7. افتح تبويب Actions في المستودع. إذا طلب GitHub تفعيل Actions فوافق.
8. اختر Build Android App Bundle ثم Run workflow.
9. بعد انتهاء البناء بنجاح افتح نتيجة التشغيل ونزّل Artifact باسم `BrothersNetwork-release-AAB-unsigned`.

## تنبيه التوقيع
ملف AAB الناتج من هذا الـ Workflow غير موقّع، وهو للتأكد من نجاح البناء فقط. لا ترفعه إلى Google Play كإصدار نهائي. يلزم إنشاء مفتاح توقيع (keystore) خاص بك، وحفظه بأمان، ثم إضافة أسراره إلى GitHub Actions لإنتاج AAB موقّع. لا ترسل كلمة مرور المفتاح أو ملفه لأي شخص.
