MESBAH ASHRAF ACADEMY — Firebase starter
==========================================

هذه نسخة ربط أولي. لا تعمل الحسابات والمحتويات قبل إكمال الإعداد.

1. افتح https://console.firebase.google.com/ وأنشئ مشروعًا.
2. من Project settings > General أضف Web App وانسخ إعدادات Firebase.
3. فعّل Authentication > Sign-in method > Email/Password.
4. أنشئ Cloud Firestore database.
5. انسخ firestore.rules إلى Firestore > Rules، واستبدل PASTE_TEACHER_UID بـ UID الأستاذ.
6. ضع بيانات تطبيق Firebase في firebaseConfig داخل index.html.
7. أنشئ حساب الأستاذ مرة واحدة من إنشاء الحساب، ثم انسخ UID الخاص به من Authentication > Users.
8. ضع UID في ADMIN_UID داخل index.html وفي firestore.rules ثم انشر القواعد.
9. ارفع index.html على استضافة HTTPS.

تنبيهات:
- لا تضع service account key أو أي مفتاح خاص داخل HTML.
- حسابات الطلاب تستخدم Firebase Authentication وتُحفظ ملفاتهم في Firestore.
- لوحة الإدارة تتحقق من UID، وقواعد Firestore هي الحماية الفعلية للبيانات.
- الأستاذ يضيف روابط المحاضرات والمذكرات والامتحانات؛ رفع الملفات من الموقع نفسه يحتاج Firebase Storage لاحقًا.
- لا توجد مدفوعات أو اشتراكات مدفوعة في هذه النسخة.
- اختبر بحسابات تجريبية قبل مشاركة الموقع.
