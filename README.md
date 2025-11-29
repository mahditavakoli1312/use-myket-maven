# اضافه‌کردن مخزن Myket Maven به پروژه اندروید

برای اینکه بتونیم کتابخونه‌های منتشر شده روی Myket Maven رو استفاده کنیم، باید آدرس مخزن رو به بخش `repositories` پروژه اضافه کنیم.

---

## ۱. پروژه‌های جدید (Gradle Kotlin DSL)

اگر پروژهٔ شما از فایل‌های `settings.gradle.kts` و `build.gradle.kts` (پسوند `.kts`) استفاده می‌کند:

۱. فایل **`settings.gradle.kts`** را باز کنید.  
۲. بخش `dependencyResolutionManagement` را پیدا کنید.  
۳. داخل بلاک `repositories` کد زیر را قرار دهید (یا به آن اضافه کنید):

```kotlin
dependencyResolutionManagement {
    repositories {

        // مخزن Myket
        maven {
            url = uri("https://maven.myket.ir")
        }

        google()
        mavenCentral()

        // فقط اگر واقعاً نیاز داری:
        jcenter()
    }
}
```

بعد از ذخیره، در Android Studio روی **Sync Now** کلیک کنید.

---

## ۲. پروژه‌های قدیمی‌تر (Gradle Groovy)

اگر پروژهٔ شما هنوز از `build.gradle` معمولی (بدون `.kts`) استفاده می‌کند:

۱. فایل **`build.gradle`** سطح روت (Root) را باز کنید.  
۲. بلاک `allprojects { repositories { ... } }` یا `repositories { ... }` را پیدا کنید.  
۳. داخل بلاک `repositories` کد زیر را قرار دهید:

```groovy
allprojects {
    repositories {
        // مخزن Myket
        maven {
            url "https://maven.myket.ir"
        }

        google()
        mavenCentral()

        // فقط اگر لازم داری:
        jcenter()
    }
}
```

سپس پروژه را Sync کنید.

---

## نکات تکمیلی

- `jcenter()` دیپریکیت شده؛ فقط اگر یک لایبرری قدیمی به آن نیاز دارد، از آن استفاده کنید.  
- اگر چند مخزن دیگر (مثلاً `maven { url "https://jitpack.io" }`) دارید، کافی است بلاک Myket Maven را هم کنار بقیهٔ `maven`ها قرار دهید.
