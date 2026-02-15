# 🏪 نظام إدارة المحل - Store Management System

نظام متكامل لإدارة المحلات التجارية الصغيرة مع دعم كامل للغة العربية.

## 🎉 الإصدار 2.0 - تحديثات جديدة!

### ✨ الميزات الجديدة (يناير 2026):

- 💰 **تتبع أسعار الشراء**: عرض السعر السابق والحالي مع مؤشرات بصرية
- 🔄 **تحديث تلقائي**: تعديل اسم المنتج يحدث تلقائياً في جميع الفواتير
- 📦 **إدارة مخزون ذكية**: خيار إضافة أو استبدال الكمية في فواتير الشراء
- ⚡ **أداء محسّن**: نظام كاش ذكي لتحميل أسرع بنسبة 70-90%
- 💾 **حفظ الحالة**: الحفاظ على البيانات عند التنقل بين الصفحات

📖 **للتفاصيل الكاملة**: راجع [QUICK_START.md](QUICK_START.md) و [USER_GUIDE.md](USER_GUIDE.md)

---

## ✨ المميزات الرئيسية

### 📋 إدارة الفواتير

- إنشاء فواتير مبيعات (نقد/آجل)
- تعديل الفواتير النشطة
- طباعة الفواتير بتصميم احترافي
- إلغاء الفواتير مع إرجاع المخزون

### 👥 إدارة الزبائن

- إضافة وتعديل بيانات الزبائن
- تتبع حسابات الزبائن والديون
- سجل المدفوعات والتسديدات

### 📦 إدارة المخزون المتقدمة (جديد!)

- إدارة المنتجات (إضافة، تعديل، حذف)
- **تتبع أسعار الشراء السابقة والحالية** 💰
- **مؤشرات بصرية لتغيرات الأسعار** (▲ ▼)
- **تحديث تلقائي للأسماء في الفواتير** 🔄
- دعم الباركود
- تنبيهات المخزون المنخفض

### 📥 نظام التوريدات المتقدم

- إدارة الموردين
- فواتير شراء متعددة البنود
- **خيار إضافة أو استبدال المخزون** 📦
- **عرض المخزون الحالي والجديد**
- تسديدات الموردين
- إضافة منتجات جديدة مباشرة من فاتورة الشراء

### 🔐 نظام الصلاحيات

- Admin رئيسي لإدارة النظام
- تخصيص الصفحات المتاحة لكل مستخدم
- إدارة المستخدمين

### 📊 الإحصائيات

- تقارير المبيعات اليومية
- أفضل المنتجات مبيعاً
- تحليل الأرباح

### ⚡ الأداء والتجربة (جديد!)

- **نظام كاش ذكي** لتحميل فوري
- **حفظ حالة البحث** عند التنقل
- **استجابة سريعة** وتوفير البيانات

## 🚀 التثبيت والإعداد

### 1. المتطلبات

- حساب على [Supabase](https://supabase.com)
- متصفح ويب حديث
- خادم ويب محلي (مثل Live Server)

### 2. إعداد قاعدة البيانات

#### أ. إنشاء مشروع Supabase جديد

1. سجّل الدخول على Supabase
2. أنشئ مشروع جديد

#### ب. تنفيذ السكريبتات

نفّذ السكريبتات بالترتيب في SQL Editor:

```sql
-- 1. الجداول الأساسية (موجودة بالفعل عبر handle_new_user)

-- 2. نظام الآجل
\i sql/update-credit-system.sql

-- 3. نظام التوريدات
\i sql/update-supplies-system.sql

-- 4. نظام الصلاحيات
\i sql/add-permissions-system.sql

-- 5. نظام تتبع الأسعار (جديد!) 💰
\i sql/update-product-pricing-system.sql

-- 6. إصلاح التحذيرات الأمنية
\i sql/fix-search-path-warnings.sql
```

📖 **دليل التحديث المفصل**: راجع [DATABASE_UPDATE_GUIDE.md](DATABASE_UPDATE_GUIDE.md)

#### ج. تعطيل Email Confirmation

- اذهب إلى: `Authentication` → `Settings` → `Email`
- عطّل: `Enable email confirmations`

### 3. إعداد التطبيق

#### أ. نسخ المشروع

```bash
git clone https://github.com/mu-stf/administration.git
cd administration
```

#### ب. إنشاء ملف التكوين

أنشئ ملف `js/config.js`:

```javascript
const SUPABASE_CONFIG = {
  url: "YOUR_PROJECT_URL",
  anonKey: "YOUR_ANON_KEY",
};
```

احصل على `url` و `anonKey` من:
`Supabase Dashboard` → `Settings` → `API`

### 4. تشغيل التطبيق

```bash
# استخدم أي خادم ويب محلي
# مثال باستخدام Python
python -m http.server 8000

# أو باستخدام VS Code Live Server
# انقر بزر الماوس الأيمن على index.html → Open with Live Server
```

افتح المتصفح على: `http://localhost:8000`

## 📖 الاستخدام

### أول استخدام

1. **إنشاء حساب admin:**
   - نفّذ في Supabase SQL Editor:

   ```sql
   -- اجعل أول حساب admin
   UPDATE profiles
   SET role = 'admin',
       allowed_pages = '["dashboard","new-invoice","invoices","products","customers","customer-accounts","supplies","statistics","settings","manage-users"]'::jsonb
   WHERE id = (SELECT id FROM profiles ORDER BY created_at ASC LIMIT 1);
   ```

2. **تسجيل الدخول:**
   - افتح `index.html`
   - سجّل الدخول بحسابك

3. **إضافة بيانات أولية:**
   - أضف منتجات من صفحة "المنتجات"
   - أضف زبائن من صفحة "الزبائن"
   - أضف موردين من صفحة "فواتير الشراء"

### إضافة مستخدمين جدد

1. سجّل دخول كـ admin
2. اذهب إلى "المستخدمين"
3. اضغط "➕ إضافة مستخدم"
4. اضغط "⚙️ تخصيص" لتحديد الصفحات المسموحة

## 🛠️ البنية التقنية

### Frontend

- HTML5 / CSS3 / Vanilla JavaScript
- تصميم متجاوب (Mobile-first)
- دعم RTL كامل

### Backend

- Supabase (PostgreSQL)
- Row Level Security (RLS)
- Real-time subscriptions

### الأمان

- مصادقة آمنة عبر Supabase Auth
- RLS policies لحماية البيانات
- نظام صلاحيات متقدم
- حماية من SQL Injection

## 📁 هيكل المشروع

```
administration/
├── index.html              # صفحة تسجيل الدخول
├── dashboard.html          # لوحة التحكم
├── new-invoice.html        # فاتورة مبيعات جديدة
├── edit-invoice.html       # تعديل فاتورة
├── print-invoice.html      # طباعة فاتورة
├── invoices.html           # قائمة الفواتير
├── products.html           # إدارة المنتجات (محدّث!) ⭐
├── customers.html          # إدارة الزبائن
├── customer-accounts.html  # حسابات الزبائن
├── supplies.html           # فواتير الشراء والموردين
├── new-purchase-invoice.html # فاتورة شراء جديدة (محدّث!) ⭐
├── statistics.html         # الإحصائيات
├── settings.html           # الإعدادات
├── manage-users.html       # إدارة المستخدمين (admin فقط)
├── customize-user.html     # تخصيص صلاحيات مستخدم
├── css/
│   └── style.css          # ملف الأنماط الرئيسي
├── js/
│   ├── config.js          # التكوين (غير مرفوع على Git)
│   ├── cache-manager.js   # نظام الكاش الذكي (جديد!) ⭐
│   ├── supabase-client.js # دوال التعامل مع Supabase (محدّث!) ⭐
│   ├── page-protection.js # حماية الصفحات
│   ├── sidebar-manager.js # إدارة القوائم الجانبية
│   └── utils.js           # دوال مساعدة
├── sql/
│   ├── update-credit-system.sql       # نظام الآجل
│   ├── update-supplies-system.sql     # نظام التوريدات
│   ├── add-permissions-system.sql     # نظام الصلاحيات
│   ├── update-product-pricing-system.sql # نظام تتبع الأسعار (جديد!) ⭐
│   └── fix-search-path-warnings.sql   # إصلاحات أمنية
└── docs/ (جديد!) 📖
    ├── QUICK_START.md          # دليل البدء السريع
    ├── USER_GUIDE.md           # دليل المستخدم
    ├── UPDATES.md              # توثيق التحديثات التقنية
    ├── DATABASE_UPDATE_GUIDE.md # دليل تحديث قاعدة البيانات
    └── COMPLETION_SUMMARY.md   # ملخص الإنجاز
```

## 🔄 قاعدة البيانات

### الجداول الرئيسية

- `profiles` - بيانات المستخدمين
- `products` - المنتجات
- `customers` - الزبائن
- `invoices` - فواتير المبيعات
- `invoice_items` - بنود الفواتير
- `payments` - مدفوعات الزبائن
- `suppliers` - الموردين
- `supplies` - فواتير الشراء
- `supply_items` - بنود فواتير الشراء
- `supplier_payments` - مدفوعات الموردين

## 🤝 المساهمة

نرحب بالمساهمات! يرجى:

1. Fork المشروع
2. إنشاء branch للميزة (`git checkout -b feature/AmazingFeature`)
3. Commit التغييرات (`git commit -m 'Add some AmazingFeature'`)
4. Push إلى Branch (`git push origin feature/AmazingFeature`)
5. فتح Pull Request

## 📝 الترخيص

هذا المشروع متاح تحت رخصة MIT - انظر ملف LICENSE للتفاصيل.

## 👨‍💻 المطور

**Mustafa**

- GitHub: [@mu-stf](https://github.com/mu-stf)

## 🐛 الإبلاغ عن المشاكل

إذا وجدت أي مشكلة، يرجى فتح Issue على GitHub.

## 📞 الدعم

للحصول على الدعم:

- افتح Issue على GitHub
- راسل المطور

---

صُنع بـ ❤️ في العراق
#   a d m i n i s t r a t o r  
 