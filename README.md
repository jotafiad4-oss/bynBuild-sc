# كوردات السلم - تطبيق أندرويد

## طريقة بناء ملف APK
1. ثبّت Android Studio من developer.android.com.
2. افتح Android Studio ثم File > Open واختر مجلد ScaleChordsApp.
3. انتظر حتى ينتهي Gradle Sync (سينزّل الأدوات تلقائياً).
4. من القائمة: Build > Build Bundle(s) / APK(s) > Build APK(s).
5. ملف APK سيظهر في: app/build/outputs/apk/debug/app-debug.apk
6. انقل الملف إلى هاتفك وثبّته (فعّل "تثبيت من مصادر غير معروفة" إن طُلب).

## ملاحظات
- كل محتوى التطبيق في app/src/main/assets/index.html، وهو يعمل بدون إنترنت.
- لتحديث التطبيق، استبدل هذا الملف بنسخة جديدة من scale-chords.html وأعد البناء.
- لإصدار للنشر على Google Play، استخدم Build > Generate Signed Bundle.
