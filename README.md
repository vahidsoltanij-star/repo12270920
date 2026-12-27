# Shahrzad Test Harness

پروژه تست داخلی برای بررسی مسیر ورود (شماره موبایل + کد تأیید) و ارسال دستی
داده گام به سرور تستِ شهرزاد، بدون بازنویسی کل اپ اصلی.

## چیزی که این پروژه هست
- یک اپ اندرویدی مستقل و کوچک (Jetpack Compose) با سه صفحه: شماره موبایل، کد تأیید، تزریق گام دستی.
- آدرس‌ها و مسیرهای واقعی API که از فایل `Testapp.apk` (نسخه ۶.۳.۹) استخراج شد، در
  `app/src/main/java/com/example/shahrzadtestharness/network/Config.kt` قرار دارد:
  - `BASE_URL = https://api.shahrzadcity.ir/`
  - `user/api/v1/login-or-register`
  - `user/api/v1/verify-login-or-register`
  - `green-reward/api/client/v1/health/sync-requests/{tracking}/token`
  - `green-reward/api/client/v1/activities`

## به‌روزرسانی مهم: روش ورود واقعی پیچیده‌تر از حدس اول بود
بررسی یک فایل HAR واقعی نشان داد ورود این حساب از طریق **SSO شهرداری
تهران («myTehran»، روی `account165-apigateway.tehran.ir`)** انجام
می‌شود، نه یک POST ساده به `login-or-register`. بازسازی کامل آن جریان
SSO در این پروژه انجام نشده (و قصد ندارم آن را بسازم، چون یک سامانه
احراز هویت دولتی مستقل است).

**به‌جایش، از یک مسیر تأییدشده و ساده‌تر استفاده کنید:**
صفحه ورود حالا دو گزینه دارد:
- **«ورود با refreshToken» (پیشنهادی):** مقدار `refreshToken` را از یک
  نشست واقعی و معتبر خودتان (DevTools مرورگر ← Network ← درخواست
  `refresh-token` ← بدنه درخواست) کپی و اینجا paste کنید. این مسیر و
  شکل دقیق بدنه/پاسخش از روی ترافیک واقعی تأیید شده، پس دیگر نباید
  خطای ۴۰۰ بدهد.
- **«ورود با موبایل + کد» (قدیمی، حدسی):** همان مسیر قبلی، برای
  مرجع نگه داشته شده؛ همچنان ممکن است ۴۰۰ بدهد چون بدنه واقعی
  `login-or-register` هنوز در هیچ HAR واقعی دیده نشده.

بعد از ورود موفق (از هر دو مسیر)، یک صفحه «دیدن داده واقعی سرور» هم
اضافه شده که `participant`, `challenges`, `activities` واقعی را از
سرور می‌خواند و نشان می‌دهد — برای مقایسه مستقیم با نتیجه ارسال دستی
گام.

## چیزی که این پروژه نیست / کامل نیست
1. **بدنه دقیق JSON درخواست‌های حدسی (`login-or-register`,
   `verify-login-or-register`, ارسال POST به `activities`) هنوز تأیید
   نشده.** نام فیلدها را نتوانستم از باینری minify‌شده (R8) کامل
   استخراج کنم و در HAR موجود هم دیده نشدند. قبل از اتکا به این بخش‌ها،
   مدل‌های `network/ApiModels.kt` را با DTOهای واقعی پروژه اصلی خودتان
   تطبیق دهید یا یک HAR از لحظه ورود اولیه (نه refresh) بگیرید.
2. **امضای HMAC/integrity پیاده‌سازی نشده.** فایل
   `network/SigningInterceptor.kt` عمداً یک placeholder خالی است. کلید و
   الگوریتم واقعی داخل لایه بومی (native) اپ اصلی است و من آن را استخراج
   نکردم. بدون این بخش، سرور احتمالاً درخواست را با خطای اعتبارسنجی رد
   می‌کند. این بخش را خودِ تیم (با دسترسی مجاز به سورس اصلی) تکمیل کند.
3. **من این پروژه را در این محیط کامپایل نکردم.** محیط sandboxی که این
   فایل‌ها را نوشت به مخازن Maven گوگل/سنترال (`dl.google.com`,
   `repo.maven.apache.org`) دسترسی شبکه ندارد، پس نمی‌توانستم Gradle را
   اجرا و فایل نصبی (APK) واقعی بسازم. ساخت واقعی APK از طریق GitHub
   Actions انجام می‌شود (مراحل زیر)، یا به‌صورت محلی در Android Studio.
4. **نسخه Gradle پین‌شده: 8.7** (`gradle/wrapper/gradle-wrapper.properties`).
   فایل باینری `gradle-wrapper.jar` عمداً در این ریپو نیست (همان دلیل
   محدودیت شبکه بالا)؛ workflow گیت‌هاب آن را خودکار با
   `gradle wrapper --gradle-version 8.7` می‌سازد. اگر محلی و در Android
   Studio باز کنید، IDE خودش هنگام Sync این فایل را می‌سازد.

## ساخت APK از طریق GitHub Actions (روش پیشنهادی طبق درخواست شما)
1. محتوای این پوشه را در یک ریپوی گیت‌هاب (ترجیحاً خصوصی) push کنید؛
   فایل `.github/workflows/build.yml` از قبل آماده است و نیازی به تنظیم
   اضافه ندارد.
2. به تب **Actions** همان ریپو بروید؛ با هر push یا اجرای دستی
   (workflow_dispatch) ورک‌فلو «Build Debug APK» اجرا می‌شود.
3. Gradle 8.7 و JDK 17 به‌صورت خودکار نصب می‌شوند، `gradle-wrapper.jar`
   بازسازی می‌شود، و `./gradlew assembleDebug` اجرا می‌گردد.
4. بعد از پایان اجرا، از بخش **Artifacts** همان run، فایل
   `shahrzad-test-harness-debug` را دانلود کنید؛ داخلش `app-debug.apk` است.

## ساخت محلی (جایگزین)
1. پوشه `ShahrzadTestHarness` را در Android Studio (Giraffe یا جدیدتر) باز کنید؛
   Gradle Sync به‌طور خودکار وابستگی‌ها را از مخازن google()/mavenCentral می‌گیرد
   و `gradle-wrapper.jar` مطابق Gradle 8.7 ساخته می‌شود.
2. `network/ApiModels.kt` و `network/SigningInterceptor.kt` را طبق دو نکته بالا تکمیل کنید.
3. برای فایل نصبی دیباگ:
   ```
   ./gradlew assembleDebug
   ```
   خروجی در `app/build/outputs/apk/debug/app-debug.apk`.
4. برای نصب مستقیم روی گوشی/شبیه‌ساز متصل:
   ```
   ./gradlew installDebug
   ```

## یادآوری محدوده تست
این هارنس فقط برای ارسال داده آزمایشی به **سرور تست** طراحی شده، نه سرور
اصلی/تولید. قبل از اجرا با تیم بک‌اند هماهنگ کنید که `BASE_URL` واقعاً به
محیط تست اشاره دارد.
