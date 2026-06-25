# دليل مسارات برمجة واجهة التطبيقات (API Endpoints) لمشروع مزادي

هذا الملف يحتوي على جميع الـ Endpoints (المسارات) الخاصة بالخلفية (Backend) مقسمة بناءً على الأنظمة الفرعية للمشروع:

## 1. نظام الإدارة (Admin System)
يحتوي على المسارات الخاصة بلوحة تحكم الإدارة وصلاحيات المشرفين.

### لوحة التحكم والمشرفين (`/admin`)
- **POST** `/admin/login` : تسجيل دخول المشرف
- **GET** `/admin/users` : عرض جميع المستخدمين
- **GET** `/admin/users/stats` : إحصائيات المستخدمين للمشرف
- **DELETE** `/admin/users/:id` : حذف مستخدم
- **GET** `/admin/dashboard/stats` : إحصائيات لوحة التحكم
- **GET** `/admin/public-stats` : الإحصائيات العامة

### رسائل الإدارة (`/admin-messages`)
- **POST** `/admin-messages` : إرسال رسالة جديدة
- **GET** `/admin-messages` : عرض كل الرسائل
- **GET** `/admin-messages/user/:userId` : عرض رسائل مستخدم معين
- **PUT** `/admin-messages/:id/read` : تحديد الرسالة كمقروءة
- **DELETE** `/admin-messages/user/:userId/:id` : حذف رسالة معينة لمستخدم

---

## 2. نظام المستخدمين والمصادقة (User & Auth System)
يحتوي على تسجيل الدخول، إنشاء الحساب، الملف الشخصي والتحقق من الهوية.

### المصادقة والحسابات (`/auth`)
- **POST** `/auth/register` : إنشاء حساب جديد
- **POST** `/auth/login` : تسجيل الدخول
- **POST** `/auth/refresh-token` : تحديث الـ Token
- **POST** `/auth/logout` : تسجيل الخروج
- **GET** `/auth/check-user` : التحقق من حالة المستخدم
- **GET** `/auth/check-nickname` : التحقق من توفر اسم المستخدم (Nickname)
- **GET** `/auth/check-phone` : التحقق من توفر رقم الهاتف
- **GET** `/auth/check-national-id` : التحقق من توفر الرقم القومي
- **GET** `/auth/wallet-balance/:userId` : عرض رصيد المحفظة
- **GET** `/auth/profile/:userId` : عرض الملف الشخصي
- **PUT** `/auth/profile/:userId` : تحديث الملف الشخصي
- **POST** `/auth/profile/:userId/national-id` : إضافة الرقم القومي
- **POST** `/auth/profile/:userId/verify-email` : طلب تفعيل البريد الإلكتروني
- **POST** `/auth/profile/:userId/confirm-email` : تأكيد البريد الإلكتروني
- **POST** `/auth/profile/:userId/avatar` : رفع صورة الملف الشخصي
- **POST** `/auth/send-verification-code` : إرسال كود التحقق
- **POST** `/auth/verify-email-code` : التحقق من كود البريد الإلكتروني
- **POST** `/auth/verify-oauth-code` : التحقق من كود OAuth
- **POST** `/auth/google-signin` : تسجيل الدخول عبر Google
- **POST** `/auth/google-code-signin` : تسجيل الدخول بكود Google
- **POST** `/auth/facebook-signin` : تسجيل الدخول عبر Facebook
- **GET** `/auth/google` : التوجيه لـ Google
- **GET** `/auth/google/callback` : مسار العودة لـ Google
- **GET** `/auth/facebook` : التوجيه لـ Facebook
- **GET** `/auth/facebook/callback` : مسار العودة لـ Facebook
- **GET** `/auth/twitter` : التوجيه لـ Twitter
- **GET** `/auth/twitter/callback` : مسار العودة لـ Twitter

### التحقق من الهوية (`/identity-verification`)
- **POST** `/identity-verification` : تقديم طلب تحقق جديد
- **GET** `/identity-verification/user/:userId` : عرض طلبات التحقق للمستخدم
- **GET** `/identity-verification/user/:userId/is-verified` : التحقق مما إذا كان المستخدم موثقاً
- **PUT** `/identity-verification/:id/verify` : توثيق هوية المستخدم (بواسطة الإدارة)

---

## 3. نظام المزادات (Auctions System)
يحتوي على كافة أنواع المزادات وإدارتها.

### المزادات العادية (`/auctions`)
- **POST** `/auctions` : إنشاء مزاد جديد
- **GET** `/auctions` : عرض كافة المزادات
- **GET** `/auctions/active` : عرض المزادات النشطة
- **GET** `/auctions/featured` : عرض المزادات المميزة
- **GET** `/auctions/:id` : تفاصيل المزاد
- **PUT** `/auctions/:id/settings` : تعديل إعدادات المزاد
- **PUT** `/auctions/:id/activate` : تفعيل المزاد
- **DELETE** `/auctions/:id` : حذف المزاد

### المزادات الخاصة (`/private-auctions`)
- **POST** `/private-auctions` : إنشاء مزاد خاص
- **GET** `/private-auctions/check/:auctionId/:userId` : التحقق من صلاحية وصول مستخدم لمزاد خاص

### المزادات الجماعية (`/group-auctions`)
- **POST** `/group-auctions` : إنشاء مزاد جماعي
- **POST** `/group-auctions/:id/join` : الانضمام لمزاد جماعي

### المزادات العكسية (`/reverse-auctions`)
- **POST** `/reverse-auctions` : إنشاء مزاد عكسي
- **POST** `/reverse-auctions/:id/bid` : إضافة عرض (Bid) في مزاد عكسي

### مزادات الفلاش (السريعة) (`/flash-auctions`)
- **POST** `/flash-auctions` : إنشاء مزاد فلاش

### المزادات المروجة (`/promoted-auctions`)
- **POST** `/promoted-auctions/:id/promote` : ترويج المزاد
- **GET** `/promoted-auctions` : عرض المزادات المروجة
- **DELETE** `/promoted-auctions/:id/promote` : إزالة الترويج عن المزاد

---

## 4. نظام المنتجات (Products System)
يغطي المنتجات المضافة والمنتجات الخاصة بالمزادات.

### المنتجات (`/products`)
- **POST** `/products` : إضافة منتج
- **GET** `/products` : عرض المنتجات
- **GET** `/products/:id` : عرض تفاصيل المنتج
- **PUT** `/products/:id/status` : تحديث حالة المنتج
- **PUT** `/products/:id/approve` : الموافقة على المنتج (للإدارة)
- **DELETE** `/products/:id` : حذف المنتج
- **GET** `/products/:id/payment-info` : معلومات الدفع للمنتج

### منتجات المزاد (`/auction-products`)
- **POST** `/auction-products` : إضافة منتج لمزاد
- **GET** `/auction-products` : عرض كافة منتجات المزادات
- **GET** `/auction-products/user/:userId` : عرض منتجات مزادات مستخدم
- **GET** `/auction-products/:id` : تفاصيل منتج مزاد
- **PUT** `/auction-products/:id/approve` : الموافقة على المنتج
- **PUT** `/auction-products/:id/reject` : رفض المنتج
- **DELETE** `/auction-products/:id` : حذف منتج مزاد
- **DELETE** `/auction-products/user/:userId/:id` : حذف المنتج الخاص بمستخدم معين

---

## 5. نظام المزايدات (Bidding System)
إدارة المزايدات والمزايدة الآلية.

### المزايدات (`/bids`)
- **POST** `/bids` : تقديم مزايدة جديدة
- **GET** `/bids/auction/:auctionId` : عرض مزايدات مزاد معين
- **GET** `/bids/user/:userId` : عرض مزايدات مستخدم معين

### المزايدة الآلية (`/auto-bid`)
- **POST** `/auto-bid` : تفعيل المزايدة الآلية
- **GET** `/auto-bid/user/:userId` : عرض المزايدات الآلية لمستخدم
- **PUT** `/auto-bid/cancel/:userId/:auctionId` : إلغاء المزايدة الآلية

---

## 6. نظام المشتريات والسلة والشحن (Purchasing, Cart & Shipping)
التحكم في سلة المشتريات، الدفع والتتبع.

### سلة المشتريات (`/cart`)
- **GET** `/cart/user/:userId` : عرض السلة الخاصة بالمستخدم
- **POST** `/cart/add` : إضافة عنصر للسلة
- **PUT** `/cart/:id` : تحديث عنصر في السلة
- **POST** `/cart/remove/:id` : إزالة عنصر من السلة
- **GET** `/cart/total/:userId` : إجمالي قيمة السلة
- **POST** `/cart/purchase` : إتمام الشراء
- **GET** `/cart/invoice/:invoiceId/user/:userId` : عرض الفاتورة

### تتبع الشحن (`/shipping-tracking`)
- **GET** `/shipping-tracking/invoice/:invoiceId` : تفاصيل تتبع الفاتورة
- **GET** `/shipping-tracking/user/:userId` : تتبع شحنات المستخدم
- **PUT** `/shipping-tracking/invoice/:invoiceId/status` : تحديث حالة الشحن

---

## 7. نظام التواصل والدعم الفني (Communication & Support)
المحادثات المباشرة، التنبيهات وتذاكر الدعم.

### المحادثات (`/chat`)
- **POST** `/chat/send` : إرسال رسالة
- **GET** `/chat/conversation/:userId1/:userId2` : عرض محادثة بين مستخدمين
- **GET** `/chat/user/:userId/conversations` : عرض محادثات المستخدم
- **PUT** `/chat/read/:senderId/:receiverId` : تحديد المحادثة كمقروءة

### الدعم الفني (`/customer-support`)
- **POST** `/customer-support` : إنشاء تذكرة دعم جديدة
- **GET** `/customer-support/user/:userId` : تذاكر مستخدم معين
- **GET** `/customer-support` : كافة تذاكر الدعم (للإدارة)
- **GET** `/customer-support/:id` : تفاصيل تذكرة
- **PUT** `/customer-support/:id/respond` : الرد على تذكرة
- **PUT** `/customer-support/:id/status` : تغيير حالة التذكرة
- **DELETE** `/customer-support/:id` : حذف تذكرة
- **DELETE** `/customer-support/user/:userId/:id` : حذف تذكرة لمستخدم

### الإشعارات (`/notifications`)
- **GET** `/notifications/user/:userId` : عرض الإشعارات
- **GET** `/notifications/user/:userId/unread` : الإشعارات غير المقروءة
- **GET** `/notifications/user/:userId/unread-count` : عدد الإشعارات غير المقروءة
- **PUT** `/notifications/:id/read` : تحديد الإشعار كمقروء
- **PUT** `/notifications/user/:userId/read-all` : تحديد جميع الإشعارات كمقروءة
- **DELETE** `/notifications/:id` : حذف إشعار
- **DELETE** `/notifications/user/:userId/read` : حذف الإشعارات المقروءة

---

## 8. نظام التقييمات والإعجابات (Ratings & Likes)
تقييم البائعين والتفاعل معهم.

### التقييمات (`/ratings`)
- **POST** `/ratings` : إضافة تقييم جديد
- **GET** `/ratings/seller/:sellerId` : عرض تقييمات بائع معين
- **GET** `/ratings/seller/:sellerId/average` : متوسط تقييم البائع
- **GET** `/ratings/:id` : عرض تفاصيل التقييم
- **PUT** `/ratings/:id` : تعديل التقييم
- **DELETE** `/ratings/:id` : حذف التقييم
- **GET** `/ratings/user/:userId` : التقييمات المقدمة من مستخدم

### الإعجابات بالبائعين (`/seller-likes`)
- **POST** `/seller-likes` : إضافة إعجاب
- **DELETE** `/seller-likes/:sellerId/user/:userId` : إزالة الإعجاب
- **GET** `/seller-likes/:sellerId/user/:userId` : التحقق من وجود إعجاب
- **GET** `/seller-likes/:sellerId/count` : عدد إعجابات البائع
- **GET** `/seller-likes/sellers/stats` : إحصائيات الإعجابات للبائعين

---

## 9. نظام المحفظة والمالية (Wallet & Finance)
طلبات سحب وشحن الرصيد.

### طلبات الأموال (`/money-requests`)
- **POST** `/money-requests` : تقديم طلب سحب أو شحن رصيد
- **GET** `/money-requests` : عرض كافة الطلبات (للإدارة)
- **GET** `/money-requests/user/:userId` : طلبات مستخدم معين
- **DELETE** `/money-requests/user/:userId/:id` : حذف طلب
- **GET** `/money-requests/:id` : تفاصيل الطلب
- **PUT** `/money-requests/:id/approve` : الموافقة على الطلب
- **PUT** `/money-requests/:id/reject` : رفض الطلب
- **DELETE** `/money-requests/:id` : حذف الطلب بشكل نهائي

---

## 10. نظام التفضيلات والمقارنات (Watchlist & Comparisons)
متابعة المزادات ومقارنتها.

### قائمة المراقبة (`/watchlist`)
- **POST** `/watchlist` : إضافة للمفضلة/المراقبة
- **DELETE** `/watchlist/:userId/:auctionId` : إزالة من المراقبة
- **GET** `/watchlist/user/:userId` : عرض قائمة مراقبة المستخدم
- **GET** `/watchlist/user/:userId/auction/:auctionId` : التحقق من وجود مزاد في القائمة

### المقارنات (`/comparisons`)
- **POST** `/comparisons` : إنشاء مقارنة بين المزادات
- **GET** `/comparisons/user/:userId` : مقارنات المستخدم
- **DELETE** `/comparisons/:id/user/:userId` : حذف المقارنة

---

## 11. نظام التقارير والإحصائيات (Reports & Statistics)
تتبع السلوك والتبليغات والمخالفات.

### الإبلاغات (`/reports`)
- **POST** `/reports` : تقديم بلاغ
- **GET** `/reports` : عرض البلاغات (للإدارة)
- **PUT** `/reports/:id/review` : مراجعة البلاغ

### إحصائيات المستخدم (`/user-statistics`)
- **GET** `/user-statistics/user/:userId` : إحصائيات سلوك المستخدم
- **PUT** `/user-statistics/user/:userId/update` : تحديث الإحصائيات

### سجل النشاط (`/activity-history`)
- **GET** `/activity-history/user/:userId` : سجل نشاط مستخدم

---

## 12. أنظمة أخرى وإضافية (Other Systems)

### رفع الصور الرئيسية (`/home`)
- **POST** `/home/upload/:section` : رفع صورة لقسم (بانر/الخ)
- **GET** `/home/images` : جلب صور الصفحة الرئيسية
- **GET** `/home/images/:section` : جلب الصور لقسم معين
- **DELETE** `/home/images/:id` : حذف صورة

### الصور العامة (`/images`)
- **GET** `/images/:id` : جلب وتصيير الصورة

### التوظيف والتقديم على الوظائف (`/job-applications`)
- **POST** `/job-applications` : تقديم طلب وظيفة
- **GET** `/job-applications` : كافة الطلبات
- **GET** `/job-applications/:id` : تفاصيل طلب
- **PUT** `/job-applications/:id/status` : حالة الطلب
- **PUT** `/job-applications/:id/respond` : الرد على الطلب
- **GET** `/job-applications/user/:email` : بحث ببريد المتقدم
- **DELETE** `/job-applications/:id` : حذف الطلب

### نقاط الولاء (`/loyalty-points`)
- **POST** `/loyalty-points/add` : إضافة نقاط
- **POST** `/loyalty-points/redeem` : استبدال النقاط
- **GET** `/loyalty-points/user/:userId` : رصيد النقاط
- **GET** `/loyalty-points/user/:userId/history` : سجل النقاط

### التوصيات الذكية (`/recommendations`)
- **GET** `/recommendations/user/:userId` : التوصيات المخصصة للمستخدم
- **GET** `/recommendations/similar/:auctionId` : المنتجات أو المزادات المشابهة
