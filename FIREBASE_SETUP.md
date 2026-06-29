# راه‌اندازی Firebase برای Mahdieh ✨️ Planner - نسخه ۲

این نسخه بدون Firebase هم کار می‌کند، اما برای **Sync بین موبایل و ویندوز** و **ذخیره ابری عکس‌ها** باید Firebase را وصل کنی.

## واقعاً رایگان است؟

- **Authentication با Email/Password** برای استفاده شخصی معمولاً بدون هزینه است.
- **Cloud Firestore** پلن رایگان دارد؛ برای استفاده شخصی پلنر معمولاً کافی است.
- **Firebase Cloud Messaging / FCM** خودش هزینه ندارد.
- **Cloud Storage برای عکس‌ها** از تغییرات جدید Firebase معمولاً نیاز دارد پروژه را روی **Blaze / Pay as you go** بگذاری؛ یعنی کارت بانکی/حساب billing اضافه می‌شود، اما تا وقتی داخل سهمیه رایگان بمانی هزینه‌ای نباید ایجاد شود. برای عکس‌های زیاد، حجم عکس‌ها مهم است. بهتر است عکس‌ها را خیلی سنگین آپلود نکنی.

اگر نمی‌خواهی Blaze فعال کنی، عکس‌ها داخل همان دستگاه ذخیره می‌شوند، ولی بین موبایل و ویندوز Sync کامل عکس‌ها انجام نمی‌شود.

---

## مرحله ۱: ساخت پروژه Firebase

1. برو به Firebase Console.
2. روی **Add project** بزن.
3. اسم پروژه را مثلاً بگذار: `mahdieh-planner`.
4. Google Analytics اجباری نیست؛ می‌توانی خاموشش کنی.
5. پروژه را بساز.

---

## مرحله ۲: ساخت Web App

1. داخل پروژه، روی آیکون **Web** بزن: `</>`
2. App nickname را بگذار: `Mahdieh Planner`
3. گزینه Hosting لازم نیست؛ چون اپ روی GitHub Pages است.
4. Firebase یک تکه کد config می‌دهد شبیه این:

```js
const firebaseConfig = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "..."
};
```

این مقدارها را کپی کن.

---

## مرحله ۳: پر کردن فایل config در اپ

در فایل زیر:

`js/firebase-config.js`

مقدارها را جایگزین کن و `enabled` را `true` کن:

```js
window.MAHDIEH_FIREBASE_CONFIG = {
  enabled: true,
  apiKey: "PASTE_HERE",
  authDomain: "PASTE_HERE",
  projectId: "PASTE_HERE",
  storageBucket: "PASTE_HERE",
  messagingSenderId: "PASTE_HERE",
  appId: "PASTE_HERE",
  vapidKey: "PASTE_WEB_PUSH_CERTIFICATE_KEY_HERE"
};
```

فعلاً اگر Web Push نمی‌خواهی، می‌توانی `vapidKey` را خالی بگذاری. Sync اطلاعات با Email/Password و Firestore باز هم کار می‌کند.

---

## مرحله ۴: فعال کردن Authentication

1. از منوی Firebase برو به **Authentication**.
2. روی **Get started** بزن.
3. در تب **Sign-in method**، گزینه **Email/Password** را فعال کن.
4. Save کن.

بعد از آپلود اپ، داخل خود اپ برو به:

`تنظیمات > Sync با Firebase`

ایمیل و پسورد بزن و روی **ساخت حساب** یا **ورود و Sync** بزن.

از این به بعد اگر با همان ایمیل در موبایل و ویندوز وارد شوی، اطلاعات Sync می‌شود.

---

## مرحله ۵: فعال کردن Firestore

1. برو به **Firestore Database**.
2. روی **Create database** بزن.
3. حالت شروع را برای راحتی می‌توانی **Production mode** بگذاری.
4. Region را انتخاب کن.
5. بعد از ساخت، به تب **Rules** برو و این Rules را بگذار:

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

این یعنی هر کاربر فقط اطلاعات خودش را می‌بیند.

---

## مرحله ۶: فعال کردن Storage برای عکس‌ها

برای Sync عکس‌ها بین موبایل و ویندوز باید Storage فعال شود.

1. برو به **Storage**.
2. اگر Firebase گفت باید Blaze را فعال کنی، یعنی برای Storage لازم است Billing را وصل کنی.
3. Bucket را بساز.
4. Rules را این بگذار:

```js
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /users/{userId}/{allPaths=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

حالا عکس‌ها برای همان حساب کاربری ذخیره می‌شود.

---

## مرحله ۷: Web Push / FCM Token

برای گرفتن Token:

1. در Firebase برو به **Project settings**.
2. تب **Cloud Messaging**.
3. در بخش **Web Push certificates** روی **Generate key pair** بزن.
4. مقدار Key را کپی کن و داخل `vapidKey` در `js/firebase-config.js` بگذار.
5. اپ را دوباره روی GitHub آپلود کن.
6. در اپ برو به **تنظیمات > Sync با Firebase**.
7. وارد حساب شو.
8. روی **گرفتن Token نوتیفیکیشن** بزن.

Token داخل Firestore ذخیره می‌شود.

نکته خیلی مهم: گرفتن Token یعنی دستگاه آماده دریافت Push است. اما برای اینکه وقتی اپ کاملاً بسته است، اذان دقیقاً در زمان خودش ارسال شود، باید یک ارسال‌کننده Push وجود داشته باشد؛ مثلاً Firebase Cloud Functions یا یک سرور کوچک. خود GitHub Pages به‌تنهایی نمی‌تواند در زمان اذان پیام Push بفرستد.

---

## نوتیفیکیشن اذان وقتی اپ باز است

برای حالت باز بودن اپ:

1. اپ را باز کن.
2. روی دکمه **فعال‌سازی نوتیفیکیشن** بزن.
3. مرورگر می‌پرسد اجازه می‌دهی؟ بزن **Allow**.
4. از آن به بعد وقتی اپ باز باشد یا تب آن در پس‌زمینه باشد، برای اذان صبح، ظهر و شب تهران نوتیفیکیشن می‌دهد.

اگر اپ را کامل ببندی، برای نوتیفیکیشن اذان باید مرحله FCM + ارسال‌کننده Push انجام شود.
