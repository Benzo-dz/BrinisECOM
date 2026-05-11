# 🛒 Brins ECOM v2.0 — نظام إدارة المتجر الإلكتروني الجزائري

> نظام ERP كامل لإدارة متجرك الإلكتروني — مبني بـ React + Zustand مع تخزين تلقائي محلي

![Brins ECOM](https://img.shields.io/badge/version-2.0.0-red) ![React](https://img.shields.io/badge/React-18-blue) ![Zustand](https://img.shields.io/badge/Zustand-4-orange) ![Tailwind](https://img.shields.io/badge/Tailwind-3-teal)

---

## ✨ المميزات الرئيسية

| الصفحة | الوصف |
|--------|-------|
| 📊 Dashboard | لوحة تحكم ذكية بـ KPIs ورسوم بيانية حية |
| 📋 المبيعات | إدارة الطلبات مع تغيير الحالة المباشر |
| 📦 المنتجات | كتالوج المنتجات مع هامش الربح التلقائي |
| 🏭 المخزون | تتبع المخزون وتنبيهات النفاد |
| 👥 العملاء | قاعدة بيانات العملاء مع تصنيف VIP/مشبوه |
| 💸 المصاريف | تتبع المصاريف مع رسم بياني دائري |
| 🚚 الشحن | تتبع الشحنات وأداء شركات الشحن الجزائرية |
| 📈 التحليلات | تحليلات متقدمة بـ 30 يوم و6 أشهر |
| 👤 الموظفين | إدارة الفريق والرواتب |
| 📣 التسويق | إدارة الحملات الإعلانية مع ROI |
| 📊 التقارير | تقارير قابلة للطباعة والتصدير CSV |
| ⚙️ الإعدادات | تخصيص النظام + نسخ احتياطي |

---

## 🚀 تشغيل المشروع محلياً

```bash
# 1. استنساخ المشروع
git clone https://github.com/YOUR_USERNAME/brins-ecom.git
cd brins-ecom

# 2. تثبيت التبعيات
npm install

# 3. تشغيل خادم التطوير
npm run dev

# 4. افتح المتصفح على
http://localhost:3000
```

---

## 📦 بناء للإنتاج

```bash
npm run build
npm run preview
```

---

## 🌐 النشر على GitHub Pages

```bash
# أضف هذا لـ vite.config.js
# base: '/brins-ecom/',

npm run build
# ارفع مجلد dist/ على GitHub Pages
```

## 🌐 النشر على Vercel / Netlify

```bash
# Vercel
npm i -g vercel
vercel

# Netlify: اسحب مجلد dist/ مباشرة
```

---

## 💾 نظام التخزين التلقائي

البيانات تُحفظ **تلقائياً** في `localStorage` المتصفح:
- ✅ كل تغيير يُحفظ فوراً
- ✅ البيانات تبقى بعد إغلاق المتصفح
- ✅ تعمل بدون إنترنت (Offline)
- ✅ تصدير/استيراد من صفحة الإعدادات

---

## 🏗️ هيكل المشروع

```
src/
├── components/
│   ├── Layout.jsx      # Sidebar + Header
│   └── ui.jsx          # مكونات مشتركة
├── pages/
│   ├── Dashboard.jsx
│   ├── Sales.jsx
│   ├── Products.jsx
│   ├── Inventory.jsx
│   ├── Customers.jsx
│   ├── Expenses.jsx
│   ├── Shipping.jsx
│   ├── Analytics.jsx
│   ├── Employees.jsx
│   ├── Marketing.jsx
│   ├── Reports.jsx
│   └── Settings.jsx
├── store/
│   └── index.js        # Zustand store + persistence
├── App.jsx
├── main.jsx
└── index.css
```

---

## 🚛 شركات الشحن الجزائرية المدعومة

- Yalidine
- ZR Express
- Noest
- Ecolog
- Guepex
- Express Mail

---

## 📱 متوافق مع

- ✅ الهواتف الذكية (Mobile)
- ✅ الأجهزة اللوحية (Tablet)
- ✅ أجهزة الكمبيوتر (Desktop)
- ✅ الوضع الداكن / الفاتح
- ✅ RTL (عربي)

---

## 🔧 التقنيات المستخدمة

- **React 18** — واجهة المستخدم
- **Zustand** — إدارة الحالة مع persistence
- **Tailwind CSS** — التصميم
- **Recharts** — الرسوم البيانية
- **React Router v6** — التنقل
- **Framer Motion** — الحركات
- **Lucide React** — الأيقونات
- **Vite** — بيئة التطوير

---

## 📄 الترخيص

MIT License — استخدم حر للمشاريع التجارية والشخصية

---

<div align="center">
  <strong>صُنع بـ ❤️ للتجارة الإلكترونية الجزائرية</strong><br>
  <em>Made for Algerian E-Commerce</em>
</div>
