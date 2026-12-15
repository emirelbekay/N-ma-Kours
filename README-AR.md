# النعمة كورس – بناء التطبيقات تلقائياً (GitHub Actions)

## أسماء الحزم (يجب إدخالها كما هي في Firebase)
- الزبون: com.nemakours.nema_kours_customer
- الكابتن: com.nemakours.nema_kours_driver
- الإدارة: com.nemakours.nema_kours_admin

## بصمات مفتاح التوقيع (أضفها لكل تطبيق في Firebase)
	 SHA1: 28:77:50:C3:6D:BD:CD:30:35:F7:F9:18:14:4D:CB:E9:E2:FB:A6:09
	 SHA256: 51:1D:6D:8C:A7:FF:11:83:38:12:63:AB:9B:D1:0A:6D:A3:4D:97:EF:2B:78:04:47:5B:42:13:6C:8F:4F:0F:CE

## الخطوات
1. GitHub: أنشئ حساباً ثم مستودعاً **خاصاً (Private)** باسم nema-kours، وارفع إليه كل محتويات هذا المجلد، بما فيه المجلد المخفي .github (إن لم يُرفع، أنشئ الملف يدوياً: Add file ← Create new file ← اكتب المسار .github/workflows/build-apk.yml والصق محتواه).
2. Firebase: أنشئ مشروعاً، ثم Add app ← Android ثلاث مرات بأسماء الحزم أعلاه. في كل مرة أضف بصمتي SHA-1 وSHA-256، ونزّل ملف google-services.json.
3. ارفع كل google-services.json إلى مجلد تطبيقه في GitHub: customer/ و driver/ و admin/ (يبقى اسم الملف نفسه).
4. Firebase ← Authentication ← Sign-in method ← Phone ← Enable. (للتجربة بدون رسائل: أضف أرقاماً تجريبية في نفس الصفحة.)
5. Firebase ← Firestore Database ← Create database. ثم تبويب Rules: الصق محتوى firestore.rules واضغط Publish.
6. أول مدير: Firestore ← Start collection باسم admins ← Document ID = رقمك مع مفتاح الدولة بلا + (مثل 22212345678) ← أضف أي حقل (ok = true).
7. GitHub ← Actions ← Build APKs ← Run workflow. انتظر 15–25 دقيقة.
8. ادخل على التشغيل المكتمل ← Artifacts ← نزّل الملفات الثلاثة وفك ضغطها لتجد app-release.apk لكل تطبيق.
9. ثبّت الملف على هاتف أندرويد (اسمح بالتثبيت من مصادر غير معروفة).

## ملاحظات
- مفتاح التوقيع هنا للتجربة فقط (كلمته معروفة). للنشر على Google Play أنشئ مفتاحاً خاصاً وغيّر الإعدادات.
- بدّل مستودعك إلى Private حتى لا يراه أحد.
- إذا فشل البناء: افتح التشغيل الفاشل وانسخ سطر الخطأ الأحمر وأرسله إلي.
- الكود لم يُجرَّب على جهاز؛ قد تظهر أخطاء بسيطة في أول بناء.
