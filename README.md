# HRD-Math10-Arena | میدان ریاضی دهم

این پوشه نسخه‌ی آماده‌ی انتشار فایل‌های سایت است.

## انتشار فایل‌ها در GitHub
1. در مخزن `HRD-Math10-Arena` وارد بخش **Add file → Upload files** شوید.
2. محتویات همین پوشه را انتخاب و آپلود کنید؛ خود فایل ZIP را داخل مخزن نگذارید.
3. مطمئن شوید `index.html` در ریشه‌ی مخزن (کنار `app.js` و `config.js`) قرار گرفته است.
4. روی **Commit changes** بزنید.
5. برای انتشار: **Settings → Pages → Deploy from a branch → main → /(root) → Save**.

## فعال‌کردن ورود، مسابقه و رتبه‌بندی آنلاین
این بخش‌ها به Supabase نیاز دارند:
1. یک پروژه در Supabase بسازید.
2. فایل `supabase/schema.sql` را کامل در SQL Editor اجرا کنید.
3. در Authentication، ثبت‌نام را فعال و تأیید ایمیل را خاموش کنید؛ برنامه ایمیل واقعی از بازیکن نمی‌گیرد.
4. در بخش Project Settings → API، مقدار Project URL و کلید عمومی `anon` را بردارید.
5. آن دو مقدار را در `config.js` جایگزین `YOUR-PROJECT` و `YOUR_SUPABASE_ANON_KEY` کنید.
6. دوباره `config.js` را در GitHub آپلود و Commit کنید.

**هرگز کلید `service_role` را در فایل‌های سایت قرار ندهید.** فقط کلید عمومی `anon` مجاز است.

تا قبل از انجام تنظیمات Supabase، ظاهر سایت منتشر می‌شود اما ثبت‌نام، ورود، مسابقه و رتبه‌بندی کار نخواهند کرد.
