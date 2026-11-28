# EL H KING GAMING — Admin

لوحة تحكم عربية لإضافة الفيديوهات وتعديلها وحذفها ونشرها على الموقع الرئيسي.

## الإعداد
1. أنشئ مشروع Supabase واحداً مشتركاً بين الموقع ولوحة الإدارة.
2. نفّذ `supabase/schema.sql` في SQL Editor.
3. ضع Project URL و anon public key في `config.js` داخل المستودعين.
4. أنشئ مستخدم مشرف من Authentication في Supabase.
5. انسخ UUID الخاص بالمستخدم ونفّذ: `insert into public.admin_users(user_id) values ('USER_UUID');`
6. انشر المستودعين كصفحتين ثابتتين.

## الصلاحيات
الموقع العام يقرأ الفيديوهات المنشورة فقط. الإضافة والتعديل والحذف تتطلب تسجيل دخول ومستخدم UUID مسجلاً في `admin_users` عبر RLS.
