# روال جریان کار R&D الکترونیک

روال می‌گوید کارها به چه ترتیبی، با چه ورودی و خروجی، و با چه شرط عبوری انجام می‌شوند.

در روال این چیزها نیست:
زمان‌بندی، طول مرحله، تعداد اسپرینت، تعداد نفر، بودجه، و سطح تأیید سازمانی. این‌ها ساختار مدیریتی‌اند و روی روال سوار می‌شوند، نه داخلش.

چرا این تفکیک مهم است: اگر زمان داخل روال بیاید، روال با هر تغییر برنامه دست‌خورده به‌نظر می‌رسد و کسی جرئت نمی‌کند اصلاحش کند. روال باید پایدار بماند؛ برنامه است که عوض می‌شود.
## 1. اقدام شروع جریان کار تحقیق و توسعه بر اساس MAHD

### جدول روال کاری
| #   | گام                         | اصطلاح                | ورودی                   | خروجی                           | شرط عبور                               | بازگشت      |
| --- | --------------------------- | --------------------- | ----------------------- | ------------------------------- | -------------------------------------- | ----------- |
| G1  | صورت مسئله                  | Problem Statement     | نیاز یا شکایت موجود     | تعریف مسئله بدون راه‌حل         | مسئله بدون ذکر قطعه و فناوری نوشته شده | —           |
| G2  | الزامات و محدودیت‌های مشتری | Customer Outcomes     | صورت مسئله              | FR، NFR، محدودیت سخت، تعاملات   | هر الزام عدد و روش اندازه‌گیری دارد    | ← G1        |
| G3  | چشم‌انداز محصول             | Vision Brief          | الزامات                 | چشمانداز، اهداف، خارج از دامنه  | مدیر محصول دامنه را تأیید کرده         | ← G2        |
| G4  | آغاز رسمی و شناسه‌گذاری     | Project Initiation    | Vision Brief            | شناسهٔ یکتا، مالک، تاریخ مبنا   | شناسه تکراری نیست و ثبت شده            | ← G3        |
| G5  | عناصر راه‌حل و معماری       | Solution Elements     | الزامات + محدودیت‌ها    | بلوک‌دیاگرام، گزینه‌ها، ریسک    | هر الزام به بلوک نسبت داده شده         | ← G2        |
| G6  | ماتریس بلوک‌ها              | Pieces/Blocks Matrix  | بلوک‌دیاگرام            | نگاشت الزام × بلوک              | هیچ الزام بی‌بلوک نمانده               | ← G5        |
| G7  | برنامهٔ کار                 | Task Backlog          | ماتریس + ریسک           | Epic، Issue، DoR، DoD           | هر Issue شرط شروع و پایان دارد         | ← G6        |
| G8  | تأمین پیشرو                 | Long-lead Procurement | فهرست قطعات بحرانی      | سفارش ثبت‌شده یا جایگزین        | هیچ قطعهٔ بلندمدت بدون تصمیم نمانده    | ← G5        |
| G9  | طراحی مدار                  | Schematic Design      | بلوک‌دیاگرام + الزامات  | شماتیک، محاسبات، انتخاب قطعه    | هر بلوک محاسبهٔ مکتوب دارد             | ← G5        |
| G10 | بازبینی طراحی مدار          | Design Review         | شماتیک + محاسبات        | فهرست ایراد و تصمیم             | ایرادهای بحرانی بسته شده               | ← G9        |
| G11 | تثبیت فهرست مواد            | BOM Freeze            | شماتیک تأییدشده         | BOM نسخه‌دار با جایگزین         | تطابق یک‌به‌یک BOM و شماتیک            | ← G10       |
| G12 | طراحی فیزیکی برد            | PCB Layout            | BOM + الزام مکانیکی     | PCB، استک‌آپ، نقشهٔ حرارتی      | قواعد DFM/DFT رعایت شده                | ← G10       |
| G13 | بازبینی فیزیکی              | Layout Review         | فایل PCB                | چک‌لیست DFM/DFT + نقاط تست      | حداقل فاصله‌ها و نقاط تست تأیید شده    | ← G12       |
| G14 | ساخت نمونه                  | Prototype Build       | Gerber + BOM            | نمونهٔ مونتاژشده                | پیوستگی حیاتی سالم، تغییر دستی ثبت‌شده | ← G13       |
| G15 | راه‌اندازی و بازبینی صحت    | Verification          | نمونه + FR/NFR          | جدول تطابق الزام با اندازه‌گیری | هر الزام یک ردیف با عدد و روش دارد     | ← G9 یا G12 |
| G16 | اعتبارسنجی کاربرد           | Validation            | نتایج G15 + شرایط واقعی | گزارش اعتبارسنجی                | کاربرد در شرایط واقعی تأیید شده        | ← G15       |
| G17 | تحویل و بستن                | Release & Closure     | تصمیم پذیرش             | بستهٔ انتشار کامل               | هر فایل با نسخه در جای درست            | ← G16       |
| G18 | ثبت دانش                    | Knowledge Capture     | درس‌آموخته با اقدام     | هر درس یک اقدام                 | مشخص دارد                              | کل مسیر     |
### فلوچارت کاری
```mermaid
flowchart TD
    G1["G1 · صورت مسئله<br/><small>Problem Statement</small><br/><b>مدیر پروژه</b>"]
    G2["G2 · چشم‌انداز محصول<br/><small>Vision Brief</small><br/><b>مدیر پروژه</b>"]
    G3["G3 · داستان کاربری<br/><small>User Stories</small><br/><b>مدیر پروژه</b>"]
    G4["G4 ·  شناسه‌گذاری پروژه<br/><small>Project Initiation</small>"]
    G5["G5 · شناسایی ویژگی ها و ارائه راه حل اولیه<br/><small>Product Attributes</small><br/><b>مدیر تحقیق و توسعه</b>"]
    G6["G6 · ماتریس تصمیم گیری<br/><small>Focus Matrix</small><br/><b>مدیر الکترونیک</b>"]
    G7["G7 · برنامه ریزی تکرار<br/><small>Iteration Planing</small><br/><b>مدیر الکترونیک</b>"]
    G8["G8 · تأمین پیشرو<br/><small>Long-lead Procurement</small><br/><b>مدیر کنترل پروژه</b>"]
    G9["G9 · اقدام طراحی مدار<br/><small>Schematic Design</small><br/><b>تیم توسعه</b>"]
    G13["G13 . اقدام تست<br/><b>تیم توسعه</b>"]
    G14["G14 · صحت سنجی عملکرد<br/><small>Verification</small><br/><b>مدیر الکترونیک</b>"]
    G10["G10 · اعتبارسنجی کاربرد<br/><small>Validation</small><br/><b>مدیر پروژه</b>"]
    G11["G11 · تحویل و انتشار<br/><small>Release & Closure</small><br/><b>تیم توسعه</b>"]
    G12["G12 · ثبت دانش<br/><small>Knowledge Capture</small><br/><b>تیم توسعه</b>"]
    G15["G15 · اقدام تحقیقات و جمع آوری اطلاعات <br/><small>Exploration</small><br/><b>تیم توسعه</b>"]

    G1 --> G2 --> G3 --> G4 --> G5 --> G6 --> G7
    G7 --> G8
    G7 --> G9
    G7 --> G13
    G7 --> G15
    G13 --> G14
    G15 --> G14
    G9 --> G14 --> G12 --> G10 --> G11
    G10 --> G7

    G14 -.->|اعتبارسنجی نامعتبر| G7
    %%G10 -.->|ایراد راه حل| G5%%
    %%G15 -.->|نقص اجرا| G9 %%
    %%G15 -.->|نقص معماری| G5 %%
    %%G16 -.->|کاربرد رد شد| G9 %%
    %% G5 -.->|مغایرت نیازمندی| G3 %%
	%% G3 -.-> |الزام ناقص| G1 %%
```

## اقدام طراحی پیشرو
```mermaid
flowchart TD
    G1["G1 · صورت مسئله<br/><small>Problem Statement</small><br/><b>مدیر پروژه</b>"]
    G2["G2 ·  شناسه‌گذاری پروژه<br/><small>Project Initiation</small>"]
    G3["G3 · شناسایی ویژگی ها و ارائه راه حل اولیه<br/><small>Product Attributes</small><br/><b>تیم تحقیق و توسعه</b>"]
    G4["G4 · تأمین پیشرو<br/><small>Long-lead Procurement</small><br/><b>مدیر کنترل پروژه</b>"]
    G5["G5 · طراحی مدار<br/><small>Schematic Design</small><br/><b>چند بخشی</b>"]
    G6["G6 · بازبینی طراحی مدار<br/><small>Design Review</small>"]
    G7["G7 · انتشار فهرست مواد اولیه<br/><small>BOM Freeze</small>"]
    G8["G8 · طراحی برد<br/><small>PCB Layout</small>"]
    G9["G9 · بازبینی طراحی برد<br/><small>DFM / DFT</small>"]
    G10["G10 · ساخت نمونه<br/><small>Prototype Build</small><br/><b>مدیر کنترل پروژه</b>"]
    G11["G11 · راه‌اندازی و صحت سنجی عملکرد<br/><small>Verification</small>"]
    G12["G12 · ثبت دانش<br/><small>Knowledge Capture</small><br/><b>مدیر پروژه</b>"]

    G1 --> G2 --> G3 --> G5 --> G6 --> G7 --> G8 --> G9 --> G10 --> G11 --> G12
    G5 --> G4
    G7 --> G4

    G6 -.->|ایراد طراحی| G5
    G9 -.->|ایراد چیدمان| G8
```

## اقدام تحقیقات پیشرو

```mermaid
flowchart TD
    G1["G1 · صورت مسئله<br/><small>Problem Statement</small><br/><b>مدیر پروژه</b>"]
    G2["G2 · شناسایی ویژگی ها و ارائه راه حل اولیه<br/><small>Product Attributes</small>"]
    G3["G3 · جمع آوری و تحلیل اطلاعات<br/><small>Research</small>"]
    G4["G4 · ارجاع به گروه مرجع<br/><small>Survey</small>"]
    G5["G5 ·  صحت سنجی اطلاعات<br/><small>Verification</small>"]
    G6["G6 · ثبت دانش<br/><small>Knowledge Capture</small><br/><b>مدیر پروژه</b>"]

    G1 --> G2 --> G3 --> G5 --> G6
    G3 .-> G4 

```


## نکات مهم
“If we could nail down the requirements before development starts, we would eliminate a great deal of waste.” The instinct is understandable, but it can intensify the problem.
Customers do not typically have “requirements.” They have problems, desired outcomes, and needs. Products decisions involve attributes, constraints, and tradeoffs. Markets evolve as well. Requirements are an organization’s current translation of what it believes the product must do.

![[Pasted image 20261125122020.png]]They were changing how they thought about product development. They aligned around outcomes before locking in solutions, attacked the largest unknowns early, involved the right people in consequential decisions, and evolved the product, plan, evidence, and business case together.

But MAHD is not only about speed. A framework is a tool, and its value depends on the outcome the organization needs.
