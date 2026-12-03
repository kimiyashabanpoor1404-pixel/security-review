# Security Review

## ۱. سطح دسترسی‌ها

| نقش | دسترسی |
|---|---|
| Member | دیدن و ویرایش اطلاعات و داده‌های خودش |
| Manager | دیدن و مدیریت داده‌های تیم/بخش خودش، گزارش‌گیری |
| Admin | مدیریت کاربران و نقش‌ها، تنظیمات سیستم، دسترسی کامل |

## ۲. Endpointهای حساس

- `POST /auth/login` و `POST /auth/reset-password`
- `GET/PUT /users/{id}` (اطلاعات شخصی)
- `DELETE /users/{id}` و `PUT /users/{id}/role` (فقط Admin)
- `GET /reports` و `GET /orders` (داده‌های مالی/تجمیعی، Manager و بالاتر)
- `POST /payments`

## ۳. پنج Risk و راهکار

1. **دور زدن کنترل دسترسی (مثلاً Member با تغییر id داده‌ی دیگران را ببیند):** بررسی مالکیت و نقش در سمت سرور برای هر درخواست (RBAC).
2. **حمله‌ی Brute Force روی ورود:** محدودیت تعداد تلاش (Rate Limiting)، قفل موقت حساب و در صورت امکان MFA.
3. **SQL Injection:** استفاده از Prepared Statement یا ORM و اعتبارسنجی ورودی‌ها.
4. **لو رفتن اطلاعات حساس (رمز، توکن، کلید API در کد یا Git):** نگهداری در متغیر محیطی (`.env`)، هش کردن رمز با bcrypt و عدم commit کردن secretها.
5. **ارتباط ناامن یا توکن دزدیده‌شده:** اجباری کردن HTTPS، انقضای کوتاه JWT و Refresh Token امن.
