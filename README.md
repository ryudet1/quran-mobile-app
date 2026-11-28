# تطبيق القرآن الكريم (Android & iOS)

مشروع **Capacitor** أصلي مستقل بالكامل (بدون إعلانات وبدون شريط متصفح) يعرض تطبيق **القرآن الكريم بالرسم العثماني والتجويد** (`https://ryudet1.github.io/quran/`).

## المميزات المدمجة
- **تطبيق مستقل 100%:** يفتح داخل WebView أصلي بدون أي شريط متصفح وبدون أي إعلانات.
- **للأندرويد والآيفون:** مجلدا `android/` و `ios/` جاهزان مع الأيقونات وشاشة البداية وصفحة عدم الاتصال (`www/offline.html`).
- **بناء تلقائي مجاني عبر GitHub Actions:** عند رفع هذا المجلد إلى مستودع GitHub، يتم بناء:
  - ملف **`app-release.apk`** (للتحميل المباشر من موقعك)
  - ملف **`app-release.aab`** (للرفع على Google Play)
  - ملف **`QuranAlKareem-ios.ipa`** (للآيفون)

## طريقة استخراج ملفات الـ APK و AAB و IPA مجاناً
1. أنشئ مستودعاً جديداً على GitHub وارفع محتويات مجلد `quran-mobile-app` كاملة (بما فيها مجلد `.github/workflows/`).
2. افتح تبويب **Actions** في مستودعك على GitHub.
3. شغّل مسار العمل **Build Android & iOS Apps** (أو يعمل تلقائياً عند كل `push`).
4. بعد انتهاء البناء (حوالي 3–5 دقائق)، ستجد في أسفل صفحة التشغيل قسم **Artifacts**:
   - `quran-android-release` (يحتوي على `app-release.apk` و `app-release.aab`)
   - `quran-ios-ipa` (يحتوي على `QuranAlKareem-ios.ipa`)
5. انسخ `app-release.apk` إلى مجلد `quran-app-site/downloads/` ليعمل التحميل المباشر من موقعك فوراً.
