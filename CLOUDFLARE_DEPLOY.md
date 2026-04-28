# نشر مشروع نقطة بداية Astro على Cloudflare Pages

## الإعدادات

- Framework preset: Astro
- Build command: `npm run build`
- Build output directory: `dist`
- Root directory: `/`
- Node version: 22 أو أحدث

## خطوات سريعة

1. ارفع هذا المشروع إلى GitHub.
2. من Cloudflare Pages اختر Connect to Git.
3. اختر المستودع.
4. استخدم الإعدادات أعلاه.
5. بعد النشر، اربط الدومين من Custom domains.

## مهم بخصوص مساحة العميل

المجلد `/client-workspace/` يحتوي صفحات وملفات تسليم داخلية.
الملفات تتضمن `noindex` و `_headers` لمنع الفهرسة، لكن هذا ليس حماية حقيقية.
قبل مشاركة الرابط مع أي عميل، احمه عبر Cloudflare Access أو انقله إلى بوابة عضوية.

## اختبار محلي

```bash
npm install
npm run build
npm run preview
```
