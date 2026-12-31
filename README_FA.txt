FOULAD AI - پروژه منبع

ساختار:
- android/: سورس اپ اندروید (Kotlin + Jetpack Compose)
- backend/server.py: سرور پایتون و API چت/تبلیغات

نکته مهم:
این بسته سورس پروژه است، نه فایل APK نصب‌شدنی. برای ساخت APK به Android SDK و ابزارهای Build سازگار نیاز است.

ساخت اپ:
پوشه android را در IDE اندروید باز کنید و task assembleDebug را اجرا کنید.

راه‌اندازی backend:
1) فایل backend/server.py را به پوشه backend در Termux منتقل کنید.
2) فایل .env را کنار server.py بسازید و این مقادیر را وارد کنید:
   AI_API_KEY=کلید_API_خودتان
   AI_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai
   AI_MODEL=gemini-3.5-flash-lite
   ADMIN_TOKEN=یک_رمز_قوی
   DB_PATH=foulad_ai.db
3) اجرا: python server.py

اپ به‌صورت پیش‌فرض به http://127.0.0.1:8000 وصل می‌شود؛ چون برای اتصال به backend روی همان گوشی تنظیم شده است.
کلید API را داخل اپ قرار ندهید.

قابلیت‌های فعلی: گفت‌وگوی متنی با backend و نگهداری تاریخچه در حافظه همان صفحه.
قابلیت‌هایی مانند مکالمه صوتی، تولید تصویر، تحلیل فایل، جست‌وجوی وب، حساب کاربری و پنل مدیریت داخل اپ هنوز پیاده‌سازی نشده‌اند.
