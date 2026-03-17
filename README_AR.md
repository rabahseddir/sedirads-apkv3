# مشروع تطبيق Sedir Ads - WebView

هذه نسخة Android WebView مبنية لتجربة الموقع داخل التطبيق نفسه بدل شكل المتصفح.

## الموجود الآن
- فتح `https://sedirads.com/` داخل التطبيق
- سحب للتحديث
- شريط تحميل أعلى الصفحة
- زر الرجوع داخل التطبيق
- رفع الملفات من حقول `<input type="file">`
- تنزيل الملفات عبر DownloadManager
- السماح بالكوكيز و third-party cookies لتحسين التوافق مع تسجيل الدخول
- طلب إذن الإشعارات على Android 13+
- أي رابط خارج `sedirads.com` يفتح خارج التطبيق
- تمت إضافة User-Agent suffix باسم `SediradsAndroidApp/1.0`

## ملاحظات مهمة عن إضافات Google الحالية في الموقع
- `google_login` التقليدية: هذه النسخة تحاول إبقاء تدفق Google داخل WebView لزيادة التوافق.
- `google_onetap_login`: قد لا تعمل بثبات داخل WebView حتى لو عملت في Chrome. لهذا السبب يفضل لاحقًا إخفاؤها داخل التطبيق أو استبدالها بتكامل Android أصلي.

## أفضل تحسين لاحق للموقع
يمكنك داخل موقعك فحص User-Agent، وإذا وجدت `SediradsAndroidApp/1.0`:
- تعطّل One Tap داخل التطبيق
- تبقي زر Google التقليدي فقط

## البناء عبر GitHub
1. فك ضغط المشروع.
2. ارفع كل الملفات إلى مستودع GitHub.
3. افتح تبويب Actions.
4. شغل `Build debug APK`.
5. بعد نجاح البناء نزّل artifact باسم `sedirads-webview-debug-apk`.

## ما لم يُنفذ بعد
- FCM للإشعارات الحقيقية من التطبيق
- Credential Manager / Google Sign-In الأصلي
- Splash screen مخصصة
- تخصيص أيقونة احترافية
