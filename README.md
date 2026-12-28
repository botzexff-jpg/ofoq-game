# أفق المدينة — نسخة أندرويد (Capacitor 8)

## المطلوب على الكمبيوتر
Node.js 22 أو أحدث، و Android Studio (آخر إصدار).

## قبل أي شيء
غيّر `appId` في `capacitor.config.json` إلى اسم خاص بك (مثل `com.yourname.ofoq`). لا يمكن تغييره بعد النشر.

## البناء
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android

## تثبيت الوضع الأفقي
في `android/app/src/main/AndroidManifest.xml` أضف داخل وسم `<activity>`:

    android:screenOrientation="sensorLandscape"

## الأيقونة
في Android Studio: زر يمين على `res` ثم New > Image Asset واختر `store/icon-512.png`.

## ملف النشر (AAB)
Build > Generate Signed App Bundle. **احتفظ بملف المفتاح وكلمة سره**، ستحتاجهما في كل تحديث.
تأكد أن `targetSdkVersion` هو 36 أو أحدث (في `android/variables.gradle`).

## في Google Play Console
- حساب مطوّر (رسوم 25$ مرة واحدة).
- الحساب الشخصي الجديد: اختبار مغلق مع 12 مختبِراً على الأقل لمدة 14 يوماً متواصلة قبل النشر العام.
- استبيان تصنيف المحتوى: أجب بصدق، اللعبة فيها سرقة سيارات وتهريب ورشوة ومطاردة شرطة.
- سياسة الخصوصية: عدّل `store/privacy.html` وارفعها على رابط عام.
- أيقونة 512×512، وصورة مميزة 1024×500، ولقطتا شاشة على الأقل.

## بعد أي تعديل على اللعبة
ضع الملف الجديد في `www/index.html` ثم `npx cap sync android`.
