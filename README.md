# SketchPuls (عضوبگیر مود شده)

پروژه اندروید آماده برای آپلود در GitHub و ساخت خودکار APK.

## ساختار پروژه
- `app/src/main/java/com/malek/ir/` — کدهای جاوا (خروجی Sketchware)
- `app/src/main/res/` — لایوت‌ها، استرینگ‌ها، آیکون‌ها
- `.github/workflows/build-apk.yml` — اکشن ساخت خودکار APK

## نحوه ساخت APK با GitHub Actions (پیشنهادی)

1. یک ریپازیتوری جدید در GitHub بسازید (مثلاً `SketchPuls`).
2. محتویات این فولدر را آپلود کنید (یا `git push`).
3. به تب **Actions** بروید.
4. روی workflow **Build APK** کلیک کنید و **Run workflow** بزنید.
5. بعد از اتمام بیلد، در قسمت Artifacts فایل `app-debug.zip` را دانلود کنید.
6. داخل آن فایل `.apk` قرار دارد.

## ساخت محلی با Android Studio

1. پروژه را در Android Studio باز کنید (Open → فولدر ریشه پروژه).
2. صبر کنید تا Gradle Sync تمام شود.
3. از منوی **Build → Build Bundle(s) / APK(s) → Build APK(s)** استفاده کنید.
4. فایل APK در مسیر زیر ساخته می‌شود:
   `app/build/outputs/apk/debug/app-debug.apk`

## مشخصات
- Package: `com.malek.ir`
- Min SDK: 21
- Target SDK: 33
- Version: 7.7 (versionCode 7)

## نکات
- این پروژه از خروجی Sketchware ساخته شده و برای سازگاری با Gradle جدید کمی به‌روز شده است.
- اگر خطای بیلد دیدید، معمولاً با Sync مجدد یا Invalidate Caches حل می‌شود.
