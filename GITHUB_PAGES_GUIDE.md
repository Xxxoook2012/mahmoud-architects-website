# 🚀 دليل رفع الموقع على GitHub Pages

## 📋 المتطلبات الأساسية

- حساب GitHub
- Git مثبت على جهازك
- Node.js مثبت على جهازك

## 🔧 الخطوات التفصيلية

### 1. إنشاء مستودع GitHub

1. **اذهب إلى [github.com](https://github.com)**
2. **اضغط على زر "+" ثم "New repository"**
3. **أدخل اسم المستودع:** `mahmoud-architects-website`
4. **اختر "Public"** (مطلوب لـ GitHub Pages)
5. **اضغط "Create repository"**

### 2. رفع الكود إلى GitHub

افتح Terminal أو Command Prompt في مجلد المشروع واكتب:

```bash
# تهيئة Git
git init

# إضافة جميع الملفات
git add .

# عمل commit أول
git commit -m "Initial commit: موقع د/محمود محمود المعماري"

# إضافة المستودع البعيد
git remote add origin https://github.com/YOUR_USERNAME/mahmoud-architects-website.git

# رفع الكود
git branch -M main
git push -u origin main
```

**ملاحظة:** استبدل `YOUR_USERNAME` باسم المستخدم الخاص بك على GitHub.

### 3. إعداد GitHub Pages

1. **اذهب إلى المستودع الذي أنشأته**
2. **اضغط على "Settings"** (الإعدادات)
3. **اختر "Pages" من القائمة الجانبية**
4. **في "Source" اختر "GitHub Actions"**
5. **احفظ التغييرات**

### 4. تفعيل GitHub Actions

1. **اذهب إلى تبويب "Actions" في المستودع**
2. **ستجد workflow جاهز للتنفيذ**
3. **اضغط على "Run workflow"**
4. **اختر الفرع "main" واضغط "Run workflow"**

### 5. انتظار النشر

- سيتم بناء المشروع تلقائياً
- انتظر حتى تظهر علامة ✓ خضراء
- سيتم نشر الموقع تلقائياً

## 🌐 الوصول للموقع

بعد النشر الناجح:
- **الرابط:** `https://YOUR_USERNAME.github.io/mahmoud-architects-website`
- **مثال:** `https://ahmed.github.io/mahmoud-architects-website`

## 🔄 تحديث الموقع

للتحديث، اكتب في Terminal:

```bash
# إضافة التغييرات
git add .

# عمل commit
git commit -m "تحديث الموقع"

# رفع التحديثات
git push origin main
```

سيتم النشر تلقائياً بعد كل push!

## ⚠️ حل المشاكل الشائعة

### المشكلة: الموقع لا يظهر
**الحل:**
1. تأكد من أن المستودع public
2. انتظر 5-10 دقائق بعد النشر
3. افحص تبويب Actions للأخطاء

### المشكلة: الصور لا تظهر
**الحل:**
1. تأكد من أن جميع الصور موجودة في المشروع
2. استخدم مسارات نسبية للصور

### المشكلة: الروابط لا تعمل
**الحل:**
1. تأكد من وجود ملف `.github/workflows/deploy.yml`
2. افحص إعدادات GitHub Pages

## 📱 مميزات GitHub Pages

✅ **مجاني تماماً**
✅ **نشر تلقائي**
✅ **شهادة SSL مجانية**
✅ **CDN عالمي**
✅ **إحصائيات الزوار**
✅ **نسخ احتياطية تلقائية**

## 🎯 نصائح مهمة

1. **اسم المستودع مهم:** استخدم اسم واضح ومفهوم
2. **انتظر النشر:** قد يستغرق النشر الأول وقتاً أطول
3. **اختبر محلياً:** تأكد من عمل الموقع قبل الرفع
4. **استخدم HTTPS:** GitHub Pages يدعم HTTPS تلقائياً

## 📞 الدعم

إذا واجهت أي مشاكل:
- افحص تبويب Actions للأخطاء
- راجع إعدادات GitHub Pages
- تأكد من أن المستودع public
- انتظر وقتاً كافياً للنشر

---

**🎉 تهانينا! موقعك الآن متاح أونلاين على GitHub Pages!** 