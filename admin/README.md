# AlReem Admin

لوحة ويب مستقلة لإدارة اشتراكات مشروع Firebase الحالي `alreem-carpentry-sync`.

## النشر
توضع الصفحة في `admin/index.html` داخل مستودع `mohammadymakhlouf-dev/alreem-carpentry`، وتُفتح بعد تفعيل GitHub Pages على:
`https://mohammadymakhlouf-dev.github.io/alreem-carpentry/admin/`

## قبل الاستخدام
1. في Firebase Authentication > Settings > Authorized domains أضف `mohammadymakhlouf-dev.github.io`.
2. أضف قواعد Firestore الموضحة أدناه مع الإبقاء على قواعد السجلات الحالية كما هي.
3. سجّل الدخول بحساب المدير ذي UID المعرّف داخل الصفحة.
4. أدخل UID العميل يدوياً؛ لا يمكن للواجهة الثابتة تعداد مستخدمي Firebase Authentication من دون خادم إداري.

## إضافة صلاحيات المدير إلى القواعد الحالية
أضف الدالة التالية داخل service block:
```javascript
function isAdmin() {
  return request.auth != null
    && request.auth.uid == 'DPiMPnUqoieZNBi3ef4OWc6pxlv2';
}
```

واستبدل فقط match الخاص بـ androidSubscriptions بالمقطع التالي:
```javascript
match /androidSubscriptions/{uid} {
  allow get: if isOwner(uid) || isAdmin();
  allow list: if isAdmin();
  allow create, update: if isAdmin()
    && request.resource.data.enabled is bool
    && request.resource.data.expiresAt is timestamp
    && request.resource.data.keys().hasAll(['enabled', 'expiresAt']);
}
```
لا تغيّر قواعد `androidSubscriptionLedgers` أو `androidTrials` أو `testLedgers`. لا تفتح القراءة أو الكتابة للجميع.

## تنبيه أمني
Firebase Web API key الظاهر في إعدادات الويب هو معرّف مشروع عام وليس مفتاح Service Account. لا تضع كلمات مرور أو مفاتيح Service Account أو مفاتيح خاصة في هذا المستودع. صلاحيات المدير الحقيقية تُفرض بقواعد Firestore باستخدام UID ثابت، وليس بفحص الواجهة وحده.
