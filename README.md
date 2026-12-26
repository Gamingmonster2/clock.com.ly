# clock.com.ly

الموقع الرسمي لتطبيق **ساعة ذكية (Smart Clock)** — `ly.com.clock` — ومستقبلاً لتطبيقات الساعة المرتبطة به.

## الملفات

| الملف | الغرض |
|---|---|
| `index.html` | الساعة/Manual PWA (عربي/إنجليزي) — مبني من كود Blogger الأصلي بعد إصلاح الأخطاء |
| `privacy.html` | **سياسة خصوصية تطبيق أندرويد** (مطلوبة في Google Play Console) — عربي + إنجليزي، بلا أي تتبّع |
| `site-privacy.html` | سياسة خصوصية الموقع (تحليلات الويب) — منفصلة عن سياسة التطبيق |
| `terms.html` | شروط الاستخدام — عربي + إنجليزي |
| `contact.html` | بريد الدعم والتواصل |
| `about.html` | تعريف بالتطبيق ومستقبل التطبيقات |
| `_redirects` | روابط نظيفة: `/privacy` ← `/privacy.html` إلخ، و `/ar` ← `/?lang=ar` |
| `assets/icon.png` | أيقونة الموقع 512×512 (مستخرجة من الكود الأصلي) |
| `assets/manifest.webmanifest` | PWA manifest |
| `sw.js` | Service Worker للعمل دون اتصال |

## الروابط المطلوبة في Google Play Console

- **الموقع الإلكتروني:** `https://www.clock.com.ly/`
- **سياسة الخصوصية:** `https://www.clock.com.ly/privacy`
- **بريد الدعم:** `bindoo434@gmail.com`

## النشر على Cloudflare Pages

1. اربط هذا المستودع بـ **Cloudflare Pages** ← **Create a project** ← **Connect to Git** ← اختر `Gamingmonster2/clock.com.ly`.
2. **Build command:** `(فارغ)` — الموقع ثابت (Static).
3. **Build output directory:** `/` (جذر المستودع).
4. انشر ← ستحصل على رابط معاينة `https://clock-com-ly.pages.dev` لاختبار كل الصفحات.
5. عندما تكون جاهزاً: **Custom domains** ← أضف `clock.com.ly` و `www.clock.com.ly` بعد إزالة ربط Blogger من إعدادات DNS في Cloudflare.
6. تأكد أن `https://www.clock.com.ly/privacy` يفتح قبل إكمال إعداد التطبيق في Play Console.

> ملاحظة: لا يُنصح بتغيير رابط سياسة الخصوصية في Play Console أثناء مراجعة جوجل.

## الإصلاحات على الكود الأصلي
- إزالة كود Blogger للـ PWA والـ cookie notice واستبداله بملفات حقيقية.
- إصلاح حرف غير صالح كان يكسر JavaScript في `toggleWakeLock()`.
- استبدال الـ manifest المضمّن غير الصالح بـ `/assets/manifest.webmanifest`.
- تحويل روابط الفوتر من `#` إلى صفحات حقيقية (`/privacy`, `/terms`, `/contact`, `/site-privacy`).
