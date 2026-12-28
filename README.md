# 🚌 AMMAN BRT RUNNER — Android (GitHub Actions Ready)

مشروع أندرويد متكامل وجاهز للبناء التلقائي عبر **GitHub Actions** لإنتاج ملف التثبيت المباشر (**APK**) وحزمة **Google Play (AAB)** للعبة **عدّاء باص عمّان السريع (AMMAN BRT RUNNER)**.

## المواصفات التقنية
- **Application ID**: `com.ammanbrt.runner`
- **SDK**: `compileSdk = 36`, `targetSdk = 36`, `minSdk = 24`
- **Build Stack**: AGP `8.7.3` • Gradle `8.9` • Kotlin `2.0.21` • JDK `17`
- **وضع التشغيل**: ملء الشاشة (Edge-to-Edge Immersive) + تسريع عتادي كامل للـ WebGL (`LAYER_TYPE_HARDWARE`) + `WebViewAssetLoader` محلي بدون أي مشاكل CORS.
- **عمل بدون إنترنت 100%**: يقوم مسار GitHub Actions تلقائيًا بتحميل `three.min.js` (r128) ودمجه داخل `app/src/main/assets/www/` قبل بناء الـ APK و الـ AAB.
- **النشر التلقائي عبر GitHub Releases**: يرفع ملفات `.apk` و `.aab` الموقّعة مباشرةً إلى قسم **Releases** (`softprops/action-gh-release@v2`) لتجاوز حد تخزين Artifacts الشهري (`0.5 GB`).

## خطوات البناء على GitHub (خلال دقيقتين)
1. فك ضغط الملف `AmmanBRTRunner-Android-GitHub.zip` على جهازك.
2. أنشئ مستودعًا جديدًا على GitHub (مثلاً `AmmanBRTRunner`) وادفع جميع الملفات إليه عبر **GitHub Desktop** (تأكد من وجود مجلد `.github/workflows/android-build.yml`).
3. فور الدفع إلى فرع `main`، سيبدأ **GitHub Actions** البناء تلقائيًا.
4. بعد انتهاء البناء (حوالي 2–3 دقائق)، افتح تبويب **Releases** في المستودع وحمّل:
   - `AmmanBRTRunner-v1.0.0-build-X.apk` للتثبيت المباشر على هاتفك.
   - `AmmanBRTRunner-v1.0.0-build-X.aab` للرفع إلى Google Play Console.

## (اختياري) استخدام مفتاح توقيع دائم لـ Google Play
لإصدار التحديثات المستقبلية بنفس التوقيع على Google Play، أضف هذه الأسرار في **Settings -> Secrets and variables -> Actions**:
- `KEYSTORE_BASE64`
- `KEYSTORE_PASSWORD`
- `KEY_ALIAS`
- `KEY_PASSWORD`
