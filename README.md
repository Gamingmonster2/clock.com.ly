# clock.com.ly

الموقع الرسمي لتطبيق **ساعة ذكية (Smart Clock)** — `ly.com.clock` — ومستقبلاً لتطبيقات الساعة المرتبطة به.

## الملفات

| الملف | الغرض |
|---|---|
| `index.html` | الساعة الأصلية كاملة (4 تصاميم، ساعة توقيت، مؤقت، 12/24H، وضع السينما، إبقاء الشاشة، PWA) بالعربية والإنجليزية |
| `privacy.html` | **سياسة خصوصية تطبيق أندرويد** (مطلوبة في Google Play Console) — عربي + إنجليزي، بلا أي تتبّع |
| `site-privacy.html` | سياسة خصوصية الموقع (تحليلات الويب) — منفصلة عن سياسة التطبيق |
| `terms.html` | شروط الاستخدام — عربي + إنجليزي |
| `contact.html` | بريد الدعم والتواصل |
| `about.html` | **صفحة تطبيق أندرويد «ساعة ذكية»** (عربي/إنجليزي): المميزات، الأيقونة، صور التطبيق، رابط Google Play (عنصر نائب يُستبدل بعد النشر)، الخصوصية والدعم |
| `_redirects` | روابط نظيفة: `/privacy` ← `/privacy.html` إلخ، و `/ar` ← `/?lang=ar` |
| `assets/icon.png` | أيقونة الموقع 512×512 (مستخرجة من الكود الأصلي) |
| `assets/app/` | أيقونة تطبيق أندرويد + صورة العرض + ٥ لقطات شاشة (منسوخة من `SmartClock\store\graphics\`) |
| `assets/manifest.webmanifest` | PWA manifest |
| `sw.js` | Service Worker للعمل دون اتصال |

## الروابط المطلوبة في Google Play Console

- **الموقع الإلكتروني:** `https://www.clock.com.ly/`
- **سياسة الخصوصية:** `https://www.clock.com.ly/privacy`
- **بريد المطوّر الأساسي:** `safealigoog@gmail.com`
- **بريد الدعم:** `bindoo434@gmail.com`
- **تيليجرام:** يُضاف لاحقاً عند الحاجة (غير مطلوب لجوجل بلاي)

## الثنائية اللغوية (عربي / إنجليزي)

- **الصفحة الرئيسية (`/`):** زر `عربي / English` في الأعلى يبدّل كل النصوص واتجاه الصفحة (`rtl/ltr`) والتاريخ، ويحفظ الاختيار في `localStorage` (`clock_lang`). يمكن أيضاً فتح `?lang=ar` أو `?lang=en` أو `/ar`.
- **كل الصفحات الفرعية:** نصّان كاملان عربي وإنجليزي داخل نفس الصفحة مع زر تبديل، ويحفظان نفس التفضيل.
- اللغة الافتراضية للصفحة الرئيسية `en` كما في الأصل، وتُحفظ لغة المستخدم بعد أول اختيار.

## النشر على Cloudflare Pages

رابط المعاينة التجريبي المباشر: **https://clock-com-ly.safealigoog.workers.dev**  
(أُطلق عبر أحدث إصدار من Cloudflare Pages المدمج في Workers، موقع ثابت بلا build؛ التحديث لاحقاً بـ `npx wrangler deploy`).

الصفحات الجاهزة على المعاينة: `/`، `/privacy`، `/site-privacy`، `/terms`، `/contact`، `/about`، `/ar`، `/sw.js`، `/assets/manifest.webmanifest`، `/assets/icon.png`.

**عند الموافقة على الربط بالنطاق الأصلي:**
1. في لوحة Cloudflare ← المشروع `clock-com-ly` ← **Custom domains** ← أضف `clock.com.ly` و `www.clock.com.ly` (أو `npx wrangler domains add clock.com.ly www.clock.com.ly`).
2. احذف ربط Blogger / سجلات DNS القديمة لـ `clock.com.ly` و `www.clock.com.ly` حتى لا يتعارض التوجيه.
3. تأكد أن `https://www.clock.com.ly/privacy` و`https://www.clock.com.ly/` يفتحان قبل إكمال إعداد التطبيق في Play Console.

> ملاحظة: لا يُنصح بتغيير رابط سياسة الخصوصية في Play Console أثناء مراجعة جوجل.

## تحديث رابط Google Play بعد النشر
في `about.html` ابحث عن التعليق `بعد نشر التطبيق رسمياً` واستبدل صندوق «Google Play — قريباً» برابط:
`https://play.google.com/store/apps/details?id=ly.com.clock`
ثم نفّذ `npx wrangler deploy`. لا حاجة لإعادة بناء الصفحة.

## الإصلاحات على الكود الأصلي
- إعادة توليد الملف بترميز UTF-8 صحيح، وإصلاح القاموس العربي المزدوج الترميز (mojibake) داخل JavaScript ورمز `©`.
- إزالة كود Blogger للـ PWA وملفات تعريف الارتباط و AdSense، واستبدالها بملفات حقيقية (`assets/manifest.webmanifest`, `sw.js`, إشعار ملفات تعريف ارتباط مستقل).
- إصلاح حرف غير صالح كان يكسر JavaScript في `toggleWakeLock()`.
- تفعيل تسجيل Service Worker الفعلي للعمل دون اتصال.
- تحويل روابط الفوتر من `#` إلى صفحات حقيقية (`/privacy`, `/terms`, `/contact`, `/site-privacy`).
- إنشاء صفحات متجر Google Play المطلوبة مع نسخ عربية وإنجليزية كاملة، وروابط نظيفة عبر `_redirects`.
