# Taha Client — Forge 1.18.2

پروژه‌ی اولیه‌ی کلاینت Taha Client برای Minecraft Java 1.18.2 و Forge 40.2.0.

## پیش‌نیازها
- Java JDK 17
- اینترنت برای دریافت وابستگی‌های Gradle و Forge
- Gradle (یا ساخت wrapper با دستور `gradle wrapper`)

## ساخت در ویندوز
1. JDK 17 را نصب کن و مطمئن شو `java -version` نسخه 17 را نشان می‌دهد.
2. این پوشه را استخراج کن.
3. در CMD داخل پوشه پروژه اجرا کن:
   `gradle wrapper`
4. سپس اجرا کن:
   `gradlew.bat build`
5. فایل خروجی در `build\libs\TahaClient-1.0.0.jar` ساخته می‌شود.
6. فایل JAR را در پوشه `mods` نصب Forge 1.18.2 قرار بده.

## کلیدها
- Right Shift: باز کردن منوی Taha Client
- N: روشن/خاموش کردن Night Vision
- نگه داشتن C: Zoom

## امکانات فعلی
- منوی Click GUI اولیه
- Night Vision
- Toggle Sprint
- HUD با FPS و مختصات
- نمایش WASD
- Zoom با FOV پایین‌تر

## نکته
این نسخه‌ی پایه است و هنوز Motion Blur، ذخیره تنظیمات، شمارنده دقیق CPS در HUD و طراحی گرافیکی پیشرفته‌تر در برنامه توسعه بعدی قرار دارند.
