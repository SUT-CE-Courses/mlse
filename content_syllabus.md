# مفاهیم پیشرفته مهندسی نرم افزار (مهندسی سیستم‌های یادگیری ماشین)

# Machine Learning Systems Engineering

| شماره درس: ۴۰۹۲۵ | تعداد واحد: ۳ |
| ----: | ----: |
| مقطع: **کارشناسی ارشد** | نوع درس: **نظری** |
| پیش‌نیاز:  | هم‌نیاز: **یادگیری ماشین** |

# اهداف درس

در سال‌های اخیر، موفقیت مدل‌های یادگیری ماشین دیگر تنها به طراحی الگوریتم‌ها و معماری شبکه‌های عصبی وابسته نیست، بلکه به توانایی طراحی، پیاده‌سازی، استقرار و نگهداری سیستم‌های مقیاس‌پذیر یادگیری ماشین وابسته شده است. بسیاری از مدل‌های قدرتمند در محیط‌های آزمایشگاهی عملکرد بسیار خوبی دارند، اما انتقال آن‌ها به محیط واقعی با چالش‌هایی مانند محدودیت منابع محاسباتی، تأخیر، هزینه، مدیریت داده، مقیاس‌پذیری، پایش مدل، تغییر توزیع داده‌ها و چرخه عمر مدل مواجه است.

هدف این درس آشنایی عمیق دانشجویان با اصول طراحی سیستم‌های مدرن یادگیری ماشین است؛ یعنی سیستم‌هایی که از مرحله جمع‌آوری و مدیریت داده تا آموزش، بهینه‌سازی، استقرار، سرویس‌دهی، پایش و بهبود مستمر مدل‌های یادگیری ماشین را پوشش می‌دهند. در این درس، دانشجویان یاد می‌گیرند چگونه بین الگوریتم‌های ML و زیرساخت‌های سیستم انتخاب‌های مهندسی مناسبی انجام دهند و محدودیت‌های واقعی مانند حافظه، توان پردازشی، هزینه و نیازهای سرویس‌دهی را در طراحی لحاظ کنند.

تمرکز این درس بر ترکیب مفاهیم سیستم‌ها، مهندسی نرم‌افزار، داده، یادگیری ماشین و عامل‌های هوشمند است.

در پایان این درس، دانشجو قادر خواهد بود:

* معماری یک سیستم کامل یادگیری ماشین را تحلیل و طراحی کند.  
* تفاوت بین محیط تحقیقاتی ML و محیط تولیدی (Production ML) را درک کند.  
* سیستم‌های آموزش و استنتاج مقیاس‌پذیر طراحی کند.  
* مدل‌های یادگیری ماشین را روی زیرساخت‌های ابری، توزیع‌شده و سخت‌افزارهای شتاب‌دهنده اجرا کند.  
* چرخه عمر کامل مدل شامل داده، آموزش، استقرار، پایش و بازآموزی را مدیریت کند.  
* طراحی KPI و مانتیورینگ آن برای سیستم‌های ML

## **ریز مواد درسی**

**بخش ۱: مقدمات و چرخه عمر سیستم‌های ML (تعداد جلسه: ۱)**

* تفاوت ML و Systems for ML  
* معیارهای خوب بودن یک مدل برای سرویس‌دهی  
* تکامل سیستم‌ها

**بخش ۲: معماری یک سیستم ML (تعداد جلسه: ۲)**

* معماری لایه‌ای (Data, Training, Model, Serving, Monitoring)   
*  رویکردهای Batch vs. Online

**بخش ۳: چرخه‌ی عمر یادگیری ماشین (تعداد جلسه: ۲)**

* چرخه عمر جامع: جمع‌آوری، آماده‌سازی، آموزش، ارزیابی، استقرار و بازآموزی مستمر  
* پاپلاین ML  
*  بدهی فنی (Technical Debt)

**بخش ۴: مهندسی داده برای ML (تعداد جلسه: ۱)**

* خطوط لوله داده (ETL/ELT)  
*  ارزیابی کیفیت  
*  اعتبارسنجی داده‌ها

**بخش ۵: مهندسی و مدیریت ویژگی‌های داده (تعداد جلسه: ۱)**

* مدیریت ویژگی‌ها در مقیاس صنعتی و حفظ همگامی Offline/Online  
*  Feature Store Architecture

**بخش ۶: ذخیره‌سازی و مدیریت داده  (تعداد جلسه: ۱)**

* Data Warehouse  و Data Lake   
* Vector Databases و Feature Store 

**بخش ۷: پردازش داده در مقیاس بزرگ  (تعداد جلسه: ۲)**

* Distributed Data Processing  
* آشنایی با معماری Mapreduce و Spark  
*  Streaming Systems مانند Apache Kafka و Apache Flink

**بخش ۸: زیرساخت‌های آموزش و سیستم‌های توزیع‌شده برای آموزش (تعداد جلسه: ۲)**

*  Data Parallelism  
* Model Parallelism  
* Pipeline Parallelism  
* Distributed SGD  
* Foundation Model Training  
*  Distributed Transformer Training

**بخش ۹: مدیریت آزمایش‌ها و بازتولیدپذیری  (تعداد جلسه: ۲)**

* مدیریت آزمایش‌ها  
*  نسخه‌بندی  
*  بازتولیدپذیری  
*  ML Metadata

**بخش ۱۰: تکنیک‌های کاهش حجم مدل  (تعداد جلسه: ۲)**

* Quantization  
* Pruning  
* Knowledge Distillation  
* Low Rank Adaptation  
* Tiny ML

**بخش ۱۱: MLOps، استقرار و پایش  (تعداد جلسه: ۲)**

* اصول MLOps  
* یکپارچه‌سازی مستمر (CI)،  
* آموزش مستمر (CT، Model Registry و تست A/B)

**بخش ۱۲: پایش سیستم‌های ML  (تعداد جلسه: ۱)**

* پایش سیستم‌های ML  
* رصد کارایی  
*  Data Drift  
*  Concept Drift

**بخش ۱۳: Human-in-the-loop Machine Learning (تعداد جلسه: ۱)**

* مفهوم (Human-In-The-Loop (HITL  
* جایگاه انسان در چرخه یادگیری ماشین  
* آشنایی با تفاوت‌های  
  * Human-In-The-Loop  
  * Human-On-The-Loop  
  * Human-Out-Of-The-Loop	

**بخش ۱۴: سیستم‌های Agent AI (تعداد جلسه: ۲)**

*  AI Agents  
* Agent Patterns  
*  Tool Calling  
* Memory Systems  
* Planning System

## 

## **ارزیابی**

* **آزمون‌ها (۴۰٪)**: شامل آزمون‌های میان‌نیم‌سال و پایان‌نیم‌سال.  
* **تمرین و پروژه (۴۰٪)**: شامل دو تمرین تئوری و دو پروژه عملی در طول نیم‌سال.  
* **گزارش پژوهشی (۲۰٪)**: تعریف موضوع پژوهش قبل از پایان‌نیم‌سال و ارائه نتیجه در قالب گزارش علمی.

**مراجع**

1. **C. Huyen, [Designing Machine Learning Systems: An Iterative Process for Production-Ready Applications](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/). Sebastopol, CA, USA: O'Reilly Media, 2022\.**  
2. **C. Huyen, "[Machine Learning Systems Design](https://stanford-cs329s.github.io/)", Stanford University, CS329S: Machine Learning Systems Design, Stanford, CA, USA, 2022\.**  
3. **V. Lakshmanan, S. Robinson, and M. Munn, [Machine Learning Design Patterns: Solutions to Common Challenges in Data Preparation, Model Building, and MLOps](https://www.oreilly.com/library/view/machine-learning-design/9781098115777/). Sebastopol, CA, USA: O'Reilly Media, 2020\.**  
4. **C. Chen, N. Y. Lee, and M. M. (eds.), [Reliable Machine Learning: Applying SRE Principles to ML Operations](https://www.oreilly.com/library/view/reliable-machine-learning/9781098106218/). Sebastopol, CA, USA: O'Reilly Media, 2023\.**  
5. **C. Huyen, [AI Engineering: Building Applications with Foundation Models](https://www.oreilly.com/library/view/ai-engineering/9781098166298/). Sebastopol, CA, USA: O'Reilly Media, 2025\.**  
6. **V. Reddi, “[Introduction to Machine Learning Systems](https://mlsysbook.ai/vol1/)”, Harvard University , 2026\.**  
7. **V. Reddi, “[Machine Learning Systems at Scale](https://mlsysbook.ai/vol2/)”, Harvard University , 2026\.**

## **دوره‌های مشابه در دانشگاه‌های معتبر**

* [**CS 229S \- Systems for Machine Learning (Stanford)**](https://cs229s.stanford.edu/)  
* [**Architecture of ML Systems (TU Berlin)**](https://mboehm7.github.io/teaching/ss25_amls/)  
* [**Systems for Data Management and Data Science (EPFL)**](https://edu.epfl.ch/coursebook/en/systems-for-data-management-and-data-science-CS-460)  
* [**Stanford MLSys Seminar (Stanford)**](https://mlsys.stanford.edu/)  
* [**AI-Sys (UC Berkeley)**](https://ucbrise.github.io/cs294-ai-sys-sp22/)  
* [**CS 329S \- ML Systems Design (Stanford)**](https://stanford-cs329s.github.io/syllabus.html)  
* [**15-442/15-642 Machine Learning Systems (CMU)**](https://mlsyscourse.org/)  
* [**CSCE 585 \- MLSystems (University of South Carolina)**](https://pooyanjamshidi.github.io/mls/)  
* [**CS 59200-MLS \- Machine Learning Systems (Purdue University)**](https://www.cs.purdue.edu/homes/miao83/CS59200-MLS/)  
* [**CSE 599W \- Systems for ML (University of Washington)**](https://dlsys.cs.washington.edu/schedule)  
* [**Machine Learning Systems Engineering (UC Berkeley School of Information)**](https://ischoolonline.berkeley.edu/data-science/curriculum/machine-learning-engineering-systems/)  
* 