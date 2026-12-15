# Black Diamond: نظام بطاقة الولاء (المرحلة 1)

## الملفات
- `index.html`: صفحة تسجيل العميل (اربط فيها كود QR اللي على الكاونتر)
- `card.html`: بطاقة العميل، فيها الأختام وكود QR
- `staff.html`: صفحة الموظفين (مسح البطاقة، إضافة غسلة، تسليم الغسلة المجانية)
- التصميم والشعار مدمجين داخل كل صفحة، فكل ملف يشتغل لحاله

## الرفع
ارفع كل الملفات على الدومين (لازم HTTPS عشان الكاميرا تشتغل في صفحة الموظفين).

## السيرفر
مشروع Supabase اسمه "Black Diamond Loyalty". المكافأة: 5 غسلات، والسادسة مجاناً.
تغيير العدد: `update settings set stamps_required = 5;`

## المرحلة 2
بطاقة Apple Wallet و Google Wallet. تحتاج:
- شهادة Pass Type ID من حساب Apple Developer
- حساب Issuer في Google Pay & Wallet Console
