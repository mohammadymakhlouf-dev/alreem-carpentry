# AlReem Admin

لوحة ويب مستقلة لإدارة الاشتراكات لمشروع Firebase الحالي `alreem-carpentry-sync`.

## ملفات المشروع
- `admin/index.html`: واجهة إدارة الاشتراكات.
- `firestore.rules`: نسخة قواعد Firestore المعدلة مع صلاحيات المدير.

## نشر اللوحة
بعد تفعيل GitHub Pages من إعدادات المستودع، اختر الفرع `main` والمجلد `/(root)`.
الرابط:
`https://mohammadymakhlouf-dev.github.io/alreem-carpentry/admin/`

## إعداد Firebase المطلوب
1. Firebase Console > Authentication > Settings > Authorized domains: أضف `mohammadymakhlouf-dev.github.io`.
2. Firebase Console > Firestore Database > Rules: انسخ محتوى الملف `firestore.rules` بالكامل ثم اضغط Publish.
3. تأكد أن UID المدير في Authentication يطابق القيمة الموجودة في الدالة `isAdmin()` داخل القواعد والصفحة.
4. سجّل الدخول بحساب المدير، ثم أدخل UID العميل يدوياً.

## ما الذي تسمح به القواعد؟
- المستخدم يقرأ مستند اشتراكه هو فقط.
- المدير يقرأ مستند اشتراك أي UID ويُنشئه أو يعدّله.
- المدير لا يحصل على صلاحية قراءة أو تعديل دفاتر الحسابات.
- شروط `testLedgers` و`androidTrials` و`androidSubscriptionLedgers` محفوظة كما كانت في القواعد التي زوّد بها صاحب المشروع.

## ملاحظات مهمة
- إضافة الملفات إلى GitHub لا تنشر قواعد Firestore تلقائياً؛ يجب نشرها من Firebase Console أو عبر Firebase CLI.
- إضافة نطاق GitHub Pages إلى Authorized domains خطوة مستقلة.
- الصفحة الثابتة لا تستطيع تعداد مستخدمي Firebase Authentication دون خادم إداري؛ لذلك البحث يتم بواسطة UID.
- لا تضع كلمات مرور أو مفاتيح Service Account في المستودع.
- الملف الرئيسي `index.html` في جذر هذا المستودع حالياً نسخة تعتمد على `localStorage` ولا تتصل بـ Firebase. لا تعتبرها نسخة المزامنة بين الأجهزة.
