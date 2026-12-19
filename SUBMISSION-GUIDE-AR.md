# دليل تسليم المشروع

هذا الملف يحتوي على ملفات مشروع Course Notice Board، وملف صورة Docker بصيغة TAR، وملفات تشغيل قاعدة البيانات والنسخ الاحتياطي والاستعادة.

## تشغيل المشروع من ملف Docker الموجود داخل ZIP

1. فك ضغط الملف.
2. افتح CMD أو PowerShell داخل مجلد `task4_merged`.
3. تأكد أن Docker Desktop يعمل.
4. انسخ `.env.example` إلى `.env`، ثم غيّر قيمة `DB_PASSWORD` إلى كلمة مرور قوية.
5. نفّذ:

```bash
docker load -i retaj-course-notice-board-1.0.tar
docker compose up -d --no-build
```

6. افتح المتصفح على: http://localhost:3000
7. لفحص الحالة افتح:
   - http://localhost:3000/health
   - http://localhost:3000/ready

## روابط المشروع المنشورة

- GitHub Repository: https://github.com/retajjadell190-design/CET322-Task4-Notice-Board
- GitHub Container Registry Package: https://github.com/users/retajjadell190-design/packages/container/retaj-course-notice-board
- Docker image: `ghcr.io/retajjadell190-design/retaj-course-notice-board:1.0`

يمكن تنزيل الصورة من الإنترنت بالأمر:

```bash
docker pull ghcr.io/retajjadell190-design/retaj-course-notice-board:1.0
```

إذا تم تنزيل الصورة من GHCR بدل تحميل ملف TAR، نفّذ الأمر التالي لتسمية الصورة بالاسم الذي يستخدمه ملف Compose:

```bash
docker tag ghcr.io/retajjadell190-design/retaj-course-notice-board:1.0 retaj-course-notice-board:1.0
docker compose up -d --no-build
```

## ملاحظات

- لا ترفع ملف `.env` الذي يحتوي على كلمة مرور حقيقية إلى GitHub.
- ملف TAR مرفق داخل ZIP حتى يستطيع الدكتور تحميل الصورة محليًا دون رفعها إلى مستودع الأكواد.
- لإيقاف الخدمات مع الاحتفاظ ببيانات قاعدة البيانات استخدم `docker compose down` بدون `-v`.

ملاحظة: سكريبت الاستعادة يستبدل محتويات schema public الحالية بالنسخة الاحتياطية. خذ نسخة احتياطية أولًا إذا كنت تريد الاحتفاظ بالبيانات الحالية.
