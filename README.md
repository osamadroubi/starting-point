# نقطة بداية — YOU

الإصدار: 2.5.0

موقع عربي يساعد الزائر على تحويل ما يعرفه إلى حل واضح يفهمه من يحتاجه ويعرف كيف يطلبه.

## أهم الصفحات

- `index.html` — الصفحة الرئيسية.
- `pages/free-guide.html` — ورقة نقطة البداية.
- `pages/point-start-path.html` — صفحة مسار نقطة بداية.
- `pages/check.html` — اختبار سريع.
- `pages/apply.html` — نموذج التقديم.
- `pages/resources.html` — الموارد.

## ملاحظات نشر

- حدّث `yourdomain.com` في الروابط وملفات `sitemap.xml` و `site-config.json` عند اختيار الدومين.
- صفحات العمل الخاصة الموجودة في `client-workspace/` غير مضافة إلى خريطة الموقع وممنوعة من الفهرسة، لكنها تحتاج حماية فعلية قبل النشر مثل كلمة مرور أو Cloudflare Access.
- لا تعتمد على إخفاء الرابط كحماية.

## اللغة المعتمدة

- استخدم: الشخص المناسب، من يحتاج ما تقدمه، حل واضح، خطوة تواصل.
- تجنّب في الصفحات العامة: مصطلحات تقنية أو داخلية لا يحتاجها الزائر.


## Astro build setup

This package is an Astro project. Use:

```bash
npm install
npm run dev
npm run build
```

Cloudflare Pages settings:

- Framework preset: Astro
- Build command: `npm run build`
- Build output directory: `dist`

The project uses `build.format = "file"` so existing links such as `/pages/free-guide.html` remain stable after build.

## WhatsApp Application Flow

The application form opens a prefilled WhatsApp message to `+963962090799`. The site prepares the message only; the visitor still needs to press Send inside WhatsApp.

Fallback QR link: https://wa.me/qr/7AEH26QDS3ZRK1

## Cloudflare deploy note

For Pages: build command `npm run build`, output directory `dist`.

For Workers-style deploys: `npm run deploy` is available and uses `wrangler.jsonc`.
