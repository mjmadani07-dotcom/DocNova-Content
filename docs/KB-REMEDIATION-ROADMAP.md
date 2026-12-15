# DocNova — Knowledge Base Remediation Roadmap
تاریخ: 2026-12-15 | وضعیت: برنامه پیشنهادی و ارزیابی مقدماتی؛ هیچ گیت یا اصلاح Word در این مرحله اجرا نشده است.

## هدف و دامنه
ممیزی و اصلاح آخرین ۱۱ کتابچه موجود، نه بازتولید از صفر. استفاده واقعی از بستر صنعتی ایران در متن آموزشی؛ استانداردهای CS/AS دامنه، منابع مستقل علم، منابع رسمی ایران الزام قانونی، KB زمینه عملیاتی. مرجع الزام‌آور: [KB gate](https://github.com/mjmadani07-dotcom/DocNova/blob/main/docs/KNOWLEDGE-BASE-GATE.md) و AGENTS.md؛ Master Template v1.0.1 و native Harness 2.3 نیز برای بازنگری لازم‌اند.

## خط مبنا و اولویت
| کد | فایل مبنا | شواهد مقدماتی KB | اقدام | نسخه پیشنهادی فقط در صورت تغییر |
|---|---|---|---|---|
| D1T1 | D1T1-v4.docx | کاربرد احراز نشده؛ planning/RESEARCH-SOURCE-LEADS.md منابع عمومی | ممیزی و اصلاح | V5 |
| D1T2 | D1T2-Booklet-Review-v3.docx | research/KB-SCREENING-01.json: 17 استخراج موفق، 1 ناموفق، 92 آزمون‌نشده؛ KB-DISPOSITION پیشنهادی، بدون شاهد کاربرد در متن | ممیزی و اصلاح شکاف | V4 |
| D1T3 | D1T3-Review.docx | research/KB-DISPOSITION.proposed.json: 110 رکورد metadata-only، 0 منتخب | ممیزی و اصلاح | V2 |
| D1T4 | D1T4-Review.docx | شاهد کاربرد کافی یافت نشد | ممیزی و اصلاح | V2 |
| D1T5 | D1T5-V1.docx | research/SOURCE-LEADS.md و qa/DELIVERY-RECEIPT-V1.md: KB مجاز و مستند هنوز لازم | ممیزی و اصلاح | V2 |
| D2T1 | D2T1-Booklet-Review-v1.docx | research/KB-GENERALIZED-USE.json: 6 غربال، 4 منتخب، 104 ناخوانده؛ تطبیق واحدی لازم؛ نام فایل V1 ولی نسخه درون سند قبلاً V2 گزارش شده | ممیزی واحدی؛ اصلاح فقط شکاف | V3 پس از احراز شماره |
| D2T2 | D2T2-v4.docx | quality/KB-CONTEXT-REVIEW-v4.json: 4 سند، 14/14 واحد؛ 106 رکورد تعیین تکلیف کامل نشده | تکمیل KB0 و تأیید متن KB1؛ اصلاح فقط در صورت شکاف | V5 در صورت تغییر |
| D2T3 | D2T3-V2.2.docx | رسید V2 در مخزن؛ فایل V2.2 در Library؛ کاربرد KB احراز نشده | ممیزی و اصلاح | V3 |
| D2T4 | D2T4-Booklet-Review-v2.docx | quality/REVIEW-DOCX-RECEIPT-v2.json: metadata-only، بدون انتخاب | ممیزی و اصلاح | V3 |
| D3T1 | D3T1-v3.docx | quality/KB-CONTEXT-REVIEW-v3.json: 5 سند، 11/11 واحد؛ 105 رکورد تعیین تکلیف کامل نشده | تکمیل KB0 و تأیید متن KB1؛ اصلاح فقط شکاف | V4 در صورت تغییر |
| D3T3 | D3T3-v2.docx | research/KB-GENERALIZED-USE.json: 6 غربال، 3 منتخب، 104 ناخوانده؛ تطبیق واحدی لازم | ممیزی واحدی؛ اصلاح فقط شکاف | V3 در صورت تغییر |

وضعیت: 7 فاقد شواهد کافی کاربرد، 2 کاربرد محدود مستند، 2 کاربرد واحدی مستند ولی گیت ناقص. عدم یافتن شاهد برابر با اثبات عدم استفاده نیست. نسخه‌های مبنا مطابق آخرین بسته تحویلی؛ قبل از تغییر هش واقعی، نسخه داخلی و تطبیق با رسیدها بررسی شود. هیچ نسخه نهایی رسمی فرض نشود.

## مراحل و گیت‌ها
0. Freeze: نسخه و SHA256 واقعی هر DOCX و CS/AS و commit/blob کاتالوگ و inbox را ثبت؛ فایل‌های قبلی و ورودی‌ها حفظ شوند. پرونده مشترک source inventory و evidence index ایجاد شود. فهرست 110 رکورد مبنای فعلی است، شمارش مجدد لازم.
1. Shared KB inventory: تطبیق کامل catalog/inbox؛ عنوان/دامنه/ویرایش/مالک/مجوز/قابلیت استخراج، شناسه ثابت؛ مطالعه مجاز عنوان/چکیده/فهرست مطالب/جستجوی محتوایی برای غربال. اسناد بالقوه مرتبط واقعاً مطالعه شوند؛ محل دقیق و یافته تعمیم‌یافته ثبت؛ ناخوانا/محدود/نامعلوم مهم BLOCKED. یک بار استخراج معتبر و استفاده مجدد با provenance، نه خواندن صوری همه فایل‌ها برای هر کتابچه.
2. Audit: از CS/AS فهرست Knowledge IDs و پرسش‌های مستقل استخراج؛ برای هر واحد، ماتریس source ID → locator → finding → محل واقعی در Word → اثر آموزشی → gap/decision؛ هر واحد بررسی شود؛ عدم نیاز با دلیل. هیچ سهمیه مصنوعی تعداد منابع یا واژه‌ها. تعیین تکلیف هر رکورد کاتالوگ برای هر کتابچه با دلیل. ادعای موجود را با متن و اصل سند مقابله؛ اول ممیزی همه 11 کتابچه، سپس اصلاح.
3. KB0/PD0: پرونده KB0-CONTEXT.json، INDUSTRIAL-CONTEXT.md و پژوهش مستقل عمومی برای همه واحدها طبق قرارداد؛ افشای مواجهه پیشین با پیش‌نویس؛ عدم ادعای قبولی تاریخی. مباحث حقوقی با منبع رسمی، شواهد مستقل علمی؛ عدم ارسال شناسه یا متن محرمانه به وب. موارد نیازمند دسترسی/مجوز حل یا توقف/استثنای صریح مالک.
4. Remediate: فقط شکاف‌های تأییدشده در بدنه واحدهای دانشی، مثال، سناریو، تمرین و فرم آموزشی؛ بدون انباشت پیوست، حذف محتوای مفید یا افزودن تکرار. نام سایت، کد فرم، حد/تناوب و داده داخلی تعمیم داده نشود. حفظ استاندارد، ساختار و طرح مشترک؛ تغییر نسخه فقط برای تغییر واقعی.
5. KB1 & QA: بررسی تمام واحدها با شاهد واقعی Word و hash؛ کنترل علمی، محرمانگی، تعمیم، منبع، تکرار؛ اجرای validator مستقل KB0/KB1 و کنترل انسانی شواهد (PASS_EVIDENCE_STRUCTURE_ONLY کافی نیست). پیوند به native SOURCE-DISPOSITION و RESEARCH-PLAN، بازبینی واحدهای تغییر یافته، گیت‌های Harness و Master Template MT0–MT3، رندر با فونت هدف و اصلاح فهرست و شماره صفحات. پیش‌نمایش را با release یکی ندان.
6. Delivery: نسخه Word و گزارش تغییرات و رسید کنترل کیفیت؛ انتقال خصوصی binary به booklets/<CODE>/output/، readback SHA256 و commit؛ اگر مسیر مجاز ممکن نیست PENDING و تحویل موقت chat؛ بدون ادعای تکمیل. عدم تغییر نسخه‌های قبلی.

## ترتیب اجرای پیشنهادی پس از ممیزی مشترک
- موج 1: D1T3، D1T5، D2T4 (شکاف صریح) سپس D1T1، D1T2، D1T4، D2T3.
- موج 2: D2T1، D3T3 (استفاده محدود؛ تأیید متن و اصلاح شکاف).
- موج 3: D2T2، D3T1 (استفاده واحدی مستند؛ تکمیل پوشش و اعتبارسنجی، بدون بازنویسی بی‌دلیل).
- Wave exit: گزارش ممیزی و تصمیم اصلاح/عدم نیاز/مسدود برای هر کتابچه. انتقال به موج بعد مشروط به ثبت شواهد، نه تأیید ساختگی.

## پرونده‌ها و Definition of Done
مشترک: KB-SOURCE-INVENTORY، KB-EVIDENCE-INDEX، COLLECTION-KB-AUDIT (شناسه منابع و وضعیت نسخه‌ها، بدون نقل متن محدود).
برای هر کتابچه: planning/KB0-CONTEXT.json، planning/INDUSTRIAL-CONTEXT.md، planning/PRE-DRAFT-RESEARCH.json، planning/INDEPENDENT-ANALYSIS.md، quality/KB1-CONTEXT-REVIEW.json، quality/KB-CHANGELOG.md، quality/MASTER-TEMPLATE-CONFORMANCE.json و delivery receipt، اتصال به فایل‌های native مطابق schema.
شاخص‌ها: 11/11 نسخه مبنا شناسایی و هش‌گذاری، 100% رکوردهای catalog تعیین تکلیف مستند برای هر کتابچه، 100% Knowledge IDs ممیزی‌شده، 100% شکاف‌های بااهمیت رفع یا صریحاً BLOCKED/EXCEPTION، حداقل یک کاربرد substantive مجاز برای هر کتابچه مطابق قرارداد، صفر تعمیم ناموجه/نقل غیرمجاز، KB0 و KB1 واقعی پذیرفته یا استثنا/توقف صریح. هدف نهایی 11/11 قبولی KB، مستقل از پذیرش علمی/انتشار. قبل از انتشار native QA و expert approval جداگانه لازم.


## 2026-12-15 — Shared KB recognition checkpoint
110/110 catalog identities matched; 110/110 main-story screening receipts and 110/110 targeted source descriptions, locators and generalized findings consolidated and read back in [KB-EVIDENCE-INDEX-v3.json](../knowledge-base/review/KB-EVIDENCE-INDEX-v3.json), blob 9ca6c4f635ddaa0a5003c1e838aa001aff1ca5e9. 8 targeted reviews from the preceding batch and 102 newly documented; not a complete page-by-page, table/figure, scientific/legal, edition or publication-permission review. [Shared industrial context and resume point](../knowledge-base/review/SHARED-INDUSTRIAL-CONTEXT-v1.md). 78 sources have waste as primary topic; insufficient direct water/effluent coverage remains a concern. Candidate booklet routes are title-based leads, not verified applicability. Next: recover and hash actual latest 11 DOCX outputs, validate CS/AS and knowledge IDs, compare actual manuscript text to relevant source findings and dispose all 110 records per booklet, then remediate only demonstrated gaps. No KB0/KB1 acceptance, new Word output, publication, or expert approval claimed. Learner-facing artifacts must contain no production history, internal gate/KB identifiers or draft author references outside contributor credit; retain legitimate references, unify appendix style. Preserve all prior inputs and outputs.
