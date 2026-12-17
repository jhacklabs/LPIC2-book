# کتاب فارسی LPIC-2

دوره‌ای کامل، عمیق و ساختاریافته به زبان فارسی برای آماده‌سازی گواهی‌نامه
**LPIC-2** (آزمون‌های `201-450` و `202-450`) — دنباله مستقیم
[کتاب فارسی LPIC-1](https://github.com/jhacklabs/LPIC1-book).

هدف فقط قبولی در آزمون نیست؛ فهم عمیق و کاربردی مدیریت پیشرفته لینوکس —
سرورها، شبکه، ذخیره‌سازی و امنیت — به‌عنوان پایه‌ای برای ورود جدی به حوزه
امنیت سایبری است.

## درباره کتاب

- **زبان:** فارسی
- **مبنای سرفصل:** LPIC-2 نسخه 4.5
- **سیستم‌عامل تمرین‌های عملی:** Arch Linux / Omarchy
- **منبع الهام اولیه:** دوره فارسی جادی (برای LPIC-1)، با عمق و جزئیات
  بیشتر
- هر درس یک فایل Markdown مستقل است و مستقیم در Obsidian قابل استفاده است.

## ساختار هر درس

هر فایل درس از این هشت بخش تشکیل شده است:

1. مفهوم کلی
2. چرا این مبحث مهم است؟
3. مثال‌های واقعی و مثال روی سیستم نویسنده
4. دستورات کامل با توضیح دقیق هر گزینه و فلگ
5. نکات مهم آزمون (Exam Tips)
6. تمرین عملی امن، بدون آسیب به سیستم
7. خلاصه مخصوص مرور سریع
8. مایندمپ متنی

پیش از هر دستور خطرناک (`dd`، `rm -rf`، تغییرات فایروال، عملیات روی
پارتیشن یا بوت) هشدار صریح در متن درس آمده است.

## فهرست دروس

### آزمون 201-450

| Topic | عنوان | فایل |
|---|---|---|
| 200 | Capacity Planning | [`200-Capacity-Planning.md`](./200-Capacity-Planning.md) |
| 201 | Linux Kernel | [`201-Linux-Kernel.md`](./201-Linux-Kernel.md) |
| 202 | System Startup | [`202-System-Startup.md`](./202-System-Startup.md) |
| 203 | Filesystem and Devices | [`203-Filesystem-and-Devices.md`](./203-Filesystem-and-Devices.md) |
| 204 | Advanced Storage Device Administration | [`204-Advanced-Storage.md`](./204-Advanced-Storage.md) |
| 205 | Networking Configuration | [`205-Networking-Configuration.md`](./205-Networking-Configuration.md) |
| 206 | System Maintenance | [`206-System-Maintenance.md`](./206-System-Maintenance.md) |

### آزمون 202-450

| Topic | عنوان | فایل |
|---|---|---|
| 207 | Domain Name Server | [`207-Domain-Name-Server.md`](./207-Domain-Name-Server.md) |
| 208 | HTTP Services | [`208-HTTP-Services.md`](./208-HTTP-Services.md) |
| 209 | File Sharing | [`209-File-Sharing.md`](./209-File-Sharing.md) |
| 210 | Network Client Management | [`210-Network-Client-Management.md`](./210-Network-Client-Management.md) |
| 211 | E-Mail Services | [`211-Email-Services.md`](./211-Email-Services.md) |
| 212 | System Security | [`212-System-Security.md`](./212-System-Security.md) |

هر ۱۳ Topic رسمی تکمیل شده است.

## نحوه استفاده

```bash
git clone https://github.com/jhacklabs/LPIC2-book.git
```

پوشه را در [Obsidian](https://obsidian.md) به‌عنوان Vault باز کنید
(**Open folder as vault**)، یا هر فایل درس را مستقیم در گیت‌هاب بخوانید.

## نکته درباره سیستم‌عامل تمرین

دستورات نصب بسته‌ها (`pacman -S ...`) و مسیر فایل‌های تنظیمات بر اساس
**Arch Linux / Omarchy** نوشته شده‌اند. اگر از توزیع دیگری استفاده می‌کنید،
معادل دستورات نصب (`apt`، `dnf`) و مسیرهای احتمالاً متفاوت را در نظر
بگیرید؛ مفاهیم و رفتار سرویس‌ها مستقل از توزیع یکسان است.

## ابزارهای پروژه

- **نوشتن و آرشیو:** Obsidian
- **نسخه‌بندی و پشتیبان:** Git و GitHub
- **خروجی نهایی (در برنامه):** ترکیب درس‌ها در یک EPUB/PDF واحد با pandoc و
  XeLaTeX (فونت فارسی Amiri، فونت کد FreeMono)

## وضعیت و گام‌های بعدی

- [x] هر ۱۳ Topic رسمی — تکمیل‌شده
- [ ] ساخت Roadmap برای پیگیری پیشرفت مطالعه
- [ ] ترکیب هر ۱۳ فایل در یک EPUB/PDF نهایی
- [ ] تمرین عملی امنیت روی TryHackMe، HackTheBox و OverTheWire Bandit

## مشارکت

اصلاح اشتباهات و مثال‌های بهتر از طریق
[Issues](https://github.com/jhacklabs/LPIC2-book/issues) و Pull Request
خوش‌آمد است.

## سلب مسئولیت

این مجموعه یک منبع مطالعاتی شخصی و غیررسمی است و جایگزین منابع رسمی LPI
نیست. پیش از اجرای دستورات حساس روی سیستم واقعی، از داده‌های خود پشتیبان
بگیرید.

## مجوز

فایل مجوز جداگانه‌ای در این مخزن وجود ندارد؛ محتوا برای استفاده شخصی و
آموزشی تهیه شده و در صورت استفاده یا بازنشر، ذکر منبع محترم شمرده می‌شود.
