# البنية التقنية والمعمارية — متجر كنوز الوادي (Technical Architecture)

يوفر هذا المستند نظرة تقنية تفصيلية على معمارية متجر **كنوز الوادي للتمور الفاخرة (`konoozalwadi.store`)**، دون تضمين أي مفاتيح سرية أو بيانات عملاء أو كود مصدري خاص.

---

## 1. النظرة المعمارية (System Architecture)

```mermaid
flowchart TB
    subgraph Client["واجهة العميل (Storefront PWA)"]
        UI["index.html + css/style.css"]
        App["js/app.js"]
        SW["sw.js + manifest.json"]
    end

    subgraph Admin["لوحة الإدارة (Admin Dashboard)"]
        AUI["admin.html + css/admin.css"]
        AJS["js/admin.js"]
        XLSX["SheetJS (تصدير Excel XLSX)"]
    end

    subgraph DataLayer["طبقة البيانات (Data Abstraction Layer)"]
        DB["js/db.js (Live Firebase / LocalStorage Demo)"]
    end

    subgraph Cloud["الخدمات السحابية (Firebase & Netlify)"]
        Auth["Firebase Authentication (Email/Password)"]
        FS["Cloud Firestore (Real-time DB)"]
        Host["Netlify Hosting + Security Headers"]
    end

    UI --> App
    App --> DB
    AUI --> AJS
    AJS --> DB
    AJS --> XLSX
    DB --> Auth
    DB --> FS
    Host --> UI
    Host --> AUI
    UI -.-> SW
```

---

## 2. هيكل المشروع (Project Layout)

| المسار | الوصف |
| --- | --- |
| `index.html` | واجهة المتجر الرئيسية متوافقة مع SEO و Open Graph و JSON-LD و PWA |
| `admin.html` | لوحة التحكم الإدارية (مع وسم `noindex, nofollow, noarchive` لمنع الأرشفة) |
| `css/style.css` | تنسيقات المتجر مع شريط المنتجات المتحرك وشبكة عمودين للهاتف |
| `css/admin.css` | تنسيقات لوحة التحكم متجاوبة مع الهواتف والأجهزة اللوحية |
| `js/app.js` | منطق عرض المنتجات، الشريط المتحرك، السلة، قيود الشحن، وحارس الجملة |
| `js/admin.js` | منطق الإدارة، التصفية، الإجراءات الجماعية، التصدير إلى Excel، والحماية |
| `js/db.js` | طبقة تجريد للبيانات تدعم العمل بـ Firebase أو وضع التجربة LocalStorage |
| `js/config.js` | تهيئة الاتصال السحابي وتبديل وضع التشغيل تلقائياً |
| `manifest.json` / `sw.js` | دعم التثبيت كتطبيق ويب تقدمي (PWA) |
| `netlify.toml` | إعدادات النشر، ترويسات الأمان HTTP Headers، وسياسات الكاش |
| `robots.txt` / `sitemap.xml` | تهيئة محركات البحث وحجب مسارات الإدارة |

---

## 3. نموذج البيانات (Firestore Collections Schema)

| المجموعة (`Collection`) | الغرض | الصلاحيات |
| --- | --- | --- |
| `products` | بيانات المنتجات (الاسم، السعر، الوصف، الصورة، الشارة، المحافظات المسموحة، الحد الأقصى للطلب `maxLimit`) | قراءة للجميع، تعديل للمدراء فقط |
| `shipping_rates` | أسعار الشحن لكل محافظة من المحافظات الـ 27 | قراءة للجميع، تعديل للمدراء فقط |
| `orders` | طلبات العملاء (بيانات المستلم، العنوان، المنتجات، الشحن، الإجمالي، الحالة، التاريخ) | إنشاء للجميع، قراءة/تعديل/حذف للمدراء فقط |
| `inquiries` | رسائل واستفسارات نموذج التواصل | إنشاء للجميع، قراءة/تعديل للمدراء فقط |
| `settings` | إعدادات المتجر الديناميكية (`phone`, `phoneDisplay`, `facebook`) | قراءة للجميع، تعديل للمدراء فقط |
| `admins` | حسابات المدراء وأدوارهم (`super_admin` / `admin`) | قراءة للمسجلين، إدارة للـ Super Admin فقط |

---

## 4. الصلاحيات والأدوار (Role-Based Access Control)

| الصلاحية | `admin` (مدير مساعد) | `super_admin` (مدير عام) |
| --- | :---: | :---: |
| عرض الطلبات وتغيير حالتها وحذفها | ✅ | ✅ |
| التحديد والإجراءات الجماعية على الطلبات | ✅ | ✅ |
| تصدير الطلبات والاستفسارات إلى Excel (`.xlsx`) | ✅ | ✅ |
| إدارة المنتجات، الصور، القيود، وحدود الكمية | ✅ | ✅ |
| تعديل أسعار الشحن للمحافظات الـ 27 | ✅ | ✅ |
| تحديث إعدادات التواصل (الهاتف، واتساب، فيسبوك) | ✅ | ✅ |
| تغيير كلمة المرور الخاصة بحسابه (مع إعادة التحقق) | ✅ | ✅ |
| إنشاء وحذف حسابات المدراء الآخرين | ❌ | ✅ |

---

## 5. تدفقات العمل الرئيسية (Key Workflows)

### أ) التحقق من الشحن وحارس طلبات الجملة (Wholesale Guard)
```mermaid
flowchart TD
    A["العميل يضغط إضافة للسلة أو زيادة الكمية"] --> B{"هل للمنتج حد أقصى maxLimit > 0؟"}
    B -- "لا أو الكمية ضمن الحد" --> C["تحديث السلة وعرضها"]
    B -- "نعم والكمية تتجاوز الحد" --> D["إيقاف الزيادة + إظهار نافذة طلب الجملة"]
    D --> E["زر واتساب مباشر برسالة مجهزة باسم المنتج والكمية"]
    C --> F["العميل يفتح إتمام الطلب ويختار المحافظة"]
    F --> G{"هل المنتج متاح لهذه المحافظة؟"}
    G -- "نعم" --> H["حساب سعر الشحن + الإجمالي تلقائياً وحفظ الطلب"]
    G -- "لا" --> I["تنبيه واضح يمنع إتمام الطلب حتى تعديل السلة أو المحافظة"]
```

### ب) سياسة الكاش والتحديث الفوري (Cache Busting)
- **على مستوى الخادم (`netlify.toml`)**: ضبط `Cache-Control: public, max-age=0, must-revalidate` لصفحات HTML و `no-store, no-cache, must-revalidate` للوحة الإدارة.
- **على مستوى الملفات**: استخدام معاملات إصدار (`?v=1.2.0`) لملفات التنسيق والسكربتات لإجبار المتصفحات على جلب أحدث نسخة فوراً بعد كل نشر.

---

## 6. الأمان والحماية (Security Controls)

- **Firestore Security Rules** مبنية على دالتي `isAdmin()` و `isSuperAdmin()`.
- **HTTP Security Headers** عبر `netlify.toml`:
  - `X-Frame-Options: DENY`
  - `X-Content-Type-Options: nosniff`
  - `X-XSS-Protection: 1; mode=block`
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `Permissions-Policy: camera=(), microphone=(), geolocation=()`
  - `Content-Security-Policy: frame-ancestors 'none'`
- **منع الأرشفة** للوحة الإدارة عبر `X-Robots-Tag`, `meta robots`, و `robots.txt`.
- **تأمين تسجيل الدخول وتغيير كلمة المرور**: حماية ضد هجمات التخمين المتكرر، مهلة خمول للجلسة، وإعادة التحقق (`reauthenticateWithCredential`) قبل تحديث كلمة المرور.

---

## 7. ملاحظة الخصوصية

هذا المستودع العام مخصص **للتوثيق واستعراض المشروع فقط (Documentation & Showcase)**، ولا يحتوي على الكود المصدري أو مفاتيح الإعدادات أو أي بيانات حقيقية للعملاء.
