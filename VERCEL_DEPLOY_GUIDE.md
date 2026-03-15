# 🚀 دليل النشر على Vercel

## الطريقة 1: النشر المباشر (الأسهل - بدون GitHub)

### الخطوات:

1. **اذهب إلى:** https://vercel.com/new
2. **اضغط على تبويب "Deploy"**
3. **اسحب وأفلت** مجلد المشروع كاملاً
4. **أو اضغط "Browse"** واختر المجلد

### إعدادات المشروع:
```
Project Name: nota-council
Framework Preset: Vite
Build Command: npm run build
Output Directory: dist
Install Command: npm install
```

### المتغيرات البيئية (Environment Variables):
أضف هذه المتغيرات:

```
VITE_SUPABASE_URL=https://uibprzvgsruoldkkhfky.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InVpYnByenZnc3J1b2xka2toZmt5Iiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzM1MTA1MDgsImV4cCI6MjA4OTA4NjUwOH0.HF-bgxbX6xkGpVXEDxwtU8S0FCD6Ksq3j83PwdmWV10
```

5. **اضغط "Deploy"**
6. **انتظر 2-3 دقائق** حتى يكتمل البناء

---

## الطريقة 2: عبر GitHub (موصى بها للتحديثات المستقبلية)

### الخطوات:

1. **أنشئ مستودع GitHub:**
   - اذهب إلى: https://github.com/new
   - اسم المستودع: `nota-council`
   - اجعله Public أو Private
   - اضغط "Create repository"

2. **ارفع الكود:**
   سأعطيك الأوامر أو يمكنك الرفع يدوياً

3. **في Vercel:**
   - اذهب إلى: https://vercel.com/new
   - اختر "Import Git Repository"
   - اختر مستودع `nota-council`
   - أضف المتغيرات البيئية (نفس الأعلى)
   - اضغط "Deploy"

---

## 📝 بعد النشر:

ستحصل على رابط مثل:
```
https://nota-council.vercel.app
```

اختبر الموقع أولاً قبل ربط الدومين!

