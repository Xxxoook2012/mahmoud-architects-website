# موقع د/محمود محمود - استشاري العمارة والتصميم

موقع احترافي مبني بـ React + TypeScript + Tailwind CSS يعرض خدمات شركة معمارية متخصصة.

## المميزات
- تصميم عصري وجذاب
- واجهة مستخدم سهلة الاستخدام
- متجاوب مع جميع الأجهزة
- نموذج اتصال تفاعلي
- عرض المشاريع والخدمات

## كيفية رفع الموقع أونلاين

### الخيار 1: Netlify (الأسهل والأسرع)

1. **بناء المشروع:**
   ```bash
   npm run build
   ```

2. **رفع الملفات:**
   - اذهب إلى [netlify.com](https://netlify.com)
   - سجل حساب جديد أو سجل دخول
   - اسحب مجلد `dist` (الذي تم إنشاؤه بعد البناء) إلى منطقة الرفع
   - أو استخدم زر "Deploy manually"

3. **إعدادات النطاق:**
   - سيتم إعطاؤك رابط مؤقت مثل: `https://random-name.netlify.app`
   - يمكنك تغيير الرابط في إعدادات الموقع

### الخيار 2: Vercel

1. **بناء المشروع:**
   ```bash
   npm run build
   ```

2. **رفع الملفات:**
   - اذهب إلى [vercel.com](https://vercel.com)
   - سجل حساب جديد أو سجل دخول
   - اربط حساب GitHub الخاص بك
   - اختر المشروع واتبع التعليمات

### الخيار 3: GitHub Pages

1. **إنشاء مستودع GitHub:**
   - اذهب إلى [github.com](https://github.com)
   - أنشئ مستودع جديد
   - ارفع الكود

2. **إعداد GitHub Pages:**
   - اذهب إلى إعدادات المستودع
   - اختر "Pages" من القائمة الجانبية
   - اختر الفرع `main` والمجلد `/docs` أو `/`

3. **بناء المشروع:**
   ```bash
   npm run build
   npm run deploy
   ```

### الخيار 4: Firebase Hosting

1. **تثبيت Firebase CLI:**
   ```bash
   npm install -g firebase-tools
   ```

2. **تسجيل الدخول:**
   ```bash
   firebase login
   ```

3. **تهيئة المشروع:**
   ```bash
   firebase init hosting
   ```

4. **بناء ورفع الموقع:**
   ```bash
   npm run build
   firebase deploy
   ```

## حل مشاكل PowerShell (Windows)

إذا واجهت مشكلة في تنفيذ الأوامر في PowerShell:

1. **افتح PowerShell كمسؤول:**
   - اضغط Win + X
   - اختر "Windows PowerShell (Admin)"

2. **غير سياسة التنفيذ:**
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```

3. **أو استخدم Command Prompt بدلاً من PowerShell**

## ملاحظات مهمة

- تأكد من أن جميع الصور والملفات موجودة
- اختبر الموقع محلياً قبل الرفع: `npm run dev`
- تأكد من أن النموذج يعمل بشكل صحيح
- اختبر الموقع على الأجهزة المحمولة

## الدعم

إذا واجهت أي مشاكل، يمكنك:
- مراجعة ملفات التكوين
- التأكد من تثبيت جميع التبعيات: `npm install`
- فحص وحدة التحكم في المتصفح للأخطاء

## روابط مفيدة

- [Netlify](https://netlify.com) - أسهل منصة استضافة
- [Vercel](https://vercel.com) - منصة استضافة سريعة
- [GitHub Pages](https://pages.github.com) - استضافة مجانية من GitHub
- [Firebase](https://firebase.google.com) - منصة Google للاستضافة
