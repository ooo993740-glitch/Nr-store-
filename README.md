# NR Store — Luxury Fashion Algeria

متجر أزياء فاخر مبني بـ React + TypeScript + Firebase + Three.js

---

## 🗂 هيكل المشروع

```
nr-store/
├── src/
│   ├── components/
│   │   ├── 3d/          # HeroScene (Three.js + R3F)
│   │   ├── admin/       # مكونات لوحة التحكم
│   │   ├── layout/      # Navbar, Footer
│   │   └── store/       # ProductCard, OrderModal, HeroSection
│   ├── data/
│   │   └── wilayas.ts   # 58 ولاية + بلدياتها + أسعار التوصيل
│   ├── lib/
│   │   ├── firebase.ts  # Firebase init
│   │   ├── firestore.ts # CRUD operations
│   │   ├── AuthContext  # Admin auth
│   │   └── store.ts     # Zustand cart state
│   ├── pages/
│   │   ├── store/       # StorePage
│   │   └── admin/       # AdminPage + AdminLogin
│   └── App.tsx          # Routing (/ vs /admin)
├── vercel.json          # SPA rewrites
└── firestore.rules      # Security rules
```

---

## 🔗 الـ Routing — الفصل الكامل

| URL | الواجهة | Bundle |
|-----|---------|--------|
| `/` | واجهة المتجر | chunk منفصل |
| `/admin` | لوحة التحكم | chunk منفصل |

كلا الواجهتين **lazy-loaded** — لا يتم تحميل كود الأدمن إطلاقاً عند زيارة المتجر، والعكس صحيح.

---

## ⚡ التثبيت والتشغيل

```bash
# 1. تثبيت المكتبات
npm install

# 2. إنشاء ملف البيئة
cp .env.example .env.local
# ثم عدّل القيم بإعدادات Firebase الخاصة بك

# 3. تشغيل محلياً
npm run dev

# المتجر:      http://localhost:5173/
# لوحة التحكم: http://localhost:5173/admin
```

---

## 🔥 إعداد Firebase

### 1. إنشاء مشروع Firebase
1. اذهب إلى [console.firebase.google.com](https://console.firebase.google.com)
2. أنشئ مشروعاً جديداً
3. فعّل: **Authentication** (Email/Password) + **Firestore** + **Storage**

### 2. إنشاء حساب الأدمن
```
Authentication → Add User:
Email:    ooo993740@gmail.com
Password: 009988
```

### 3. رفع قواعد Firestore
```bash
# ثبّت Firebase CLI
npm install -g firebase-tools

# سجّل دخول
firebase login

# ربط المشروع
firebase use YOUR_PROJECT_ID

# رفع القواعد
firebase deploy --only firestore:rules
```

### 4. متغيرات البيئة (.env.local)
```env
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
```

---

## 🚀 النشر على Vercel

```bash
# بناء المشروع
npm run build

# أو ارفع مباشرة عبر Vercel CLI
npx vercel --prod
```

**ملاحظة:** `vercel.json` موجود ويعيد توجيه كل الروابط لـ `index.html` لدعم SPA routing.

---

## 🎨 نظام الألوان

| الاسم | القيمة | الاستخدام |
|-------|--------|-----------|
| Obsidian | `#0A0A0A` | خلفية رئيسية |
| Charcoal | `#1A1A1A` | البطاقات والـ sidebars |
| Gold | `#C9A96E` | اللون المميز |
| Ivory | `#F5F0E8` | النصوص الرئيسية |
| Smoke | `#6B6B6B` | النصوص الثانوية |

---

## 📦 Firestore Collections

```
products/         ← المنتجات
orders/           ← الطلبات
config/
  settings        ← إعدادات المتجر
  deliveryPrices  ← أسعار التوصيل المخصصة
```

---

## 🔐 الأمان

- **Firestore Rules**: المنتجات قراءة عامة، الكتابة للأدمن فقط
- **Orders**: أي شخص يمكنه إنشاء طلب، الأدمن فقط يقرأ ويعدّل
- **Config**: قراءة عامة (لأسعار التوصيل)، كتابة للأدمن فقط
- **Admin Route**: محمي بـ Firebase Auth — يعيد للـ login إن لم يكن مسجلاً

---

## 🏗 مكتبات مستخدمة

| المكتبة | الغرض |
|---------|-------|
| `@react-three/fiber` | Three.js في React |
| `@react-three/drei` | مساعدات R3F (Float, MeshTransmission...) |
| `framer-motion` | انتقالات وتأثيرات حركية |
| `firebase` | Auth + Firestore + Storage |
| `react-router-dom` | Routing |
| `zustand` | إدارة الـ state (cart) |
| `react-hot-toast` | إشعارات |
| `lucide-react` | أيقونات |
