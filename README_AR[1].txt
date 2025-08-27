ملف مدمج: deepseek_with_firebase.html

ما فعلته:
- أضفت شيفرة Firebase (SDK + دوال مساعدة) داخل الملف الأصلي الذي أرسلته.
- يحتوي على دوال جاهزة: signUpWithEmail, signInWithEmail, signOutUser, saveProfileData, publishJob.
- قمت بمحاولة ربط أزرار/حقول تلقائيًا إذا كانت تستخدم معرفات (IDs) شائعة مثل:
  - su_email, su_pass, su_btn  (للتسجيل)
  - li_email, li_pass, li_btn  (لتسجيل الدخول)
  - pf_fullname, pf_title, pf_location, pf_phone, pf_bio, save_profile (لحفظ الملف الشخصي)
  - job_title, job_type, job_location, job_salary, job_description, publish_job (لنشر وظيفة)
- إذا لم تكن عناصر الصفحة تحمل هذه المعرفات، يمكنك إما تعديلها بإضافة المعرفات أعلاه أو وضع صفات data-fb="..." المذكورة في الشيفرة.

خطوات تشغيل سريعة:
1) افتح الملف وحدّث كتلة firebaseConfig بالقيم من Firebase Console.
2) فعّل Authentication > Email/Password. وأنشئ Firestore.
3) افتح الملف في المتصفح أو ارفعه إلى استضافة ثابتة.
4) جرّب التسجيل، حفظ الملف، ونشر وظيفة.

ملاحظات:
- قم بمراجعة قواعد Firestore قبل نشر الإنتاجية.
- إذا تريد، أستطيع الآن: 1) تعديل عناصر HTML داخل الملف لأسميها بمعرفات التي يستخدمها التطبيق تلقائيًا، 2) أو تزويدي بنصوص الحقول التي تريد الاحتفاظ بها وسأجري التعديلات وأعيد إرسال الملف مضغوطًا.
