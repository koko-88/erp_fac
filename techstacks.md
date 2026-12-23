# AI-native ERP — Tech Stack Variants

إحنا بنصمم **Production-grade AI-native ERP** يخدم في البداية 10 مستخدمين، ويدعم Multi-tenancy، ويتيح تطوير وتوسيع أجزائه باستقلالية، بميزانية شخصية صفر.

القواعد اللي اتفقنا عليها موجودة في القسم `Work with Kerolos` داخل [AGENTS.md](./AGENTS.md).

# 1. أهم نتائج البحث

## Odoo Core

| الاختيار | النتيجة |
|---|---|
| Odoo Community | مفتوح المصدر ومجاني الترخيص، ويسمح بالتخصيص والاستضافة الذاتية |
| Odoo Enterprise | اشتراك مدفوع، مع إمكانيات إضافية |
| Odoo.sh | استضافة مدفوعة بالإضافة إلى ترخيص Enterprise |
| Odoo Education | وصول أكاديمي مجاني إلى Odoo Online، وفق شروط البرنامج |

**ترشيحي المبدئي هو Odoo Community 19.**

رغم صدور Odoo 20، مراجعة مستودعات OCA كشفت عن عمليات migration جارية لبعض الـ Accounting والـ Queue والـ Audit modules خلال 2026. لذلك اختيار أحدث إصدار يتوقف على توافق الـ modules المطلوبة.

في المقابل، Community عندها limitations في Comprehensive Accounting وOCR وبعض وظائف Warehouse وHR المتقدمة، وده محتاج Fit-Gap Analysis قبل اعتمادها نهائياً.

المصادر [Odoo Editions](https://www.odoo.com/page/editions)، [Odoo Supported Versions](https://www.odoo.com/documentation/master/administration/supported_versions.html)، [OCA Accounting PRs](https://github.com/OCA/account-financial-reporting/pulls)، [Odoo.sh Pricing](https://www.odoo.sh/pricing).

---

# 2. المشاريع الفعلية اللي بنيت عليها المقارنة

| المشروع | الـ Engineering Pattern الموجود فيه | الاستفادة لمشروعنا |
|---|---|---|
| [DISH Digital Solutions](https://hazenfield.com/work/dish-bss) | Odoo، Python، FastAPI، PostgreSQL، RabbitMQ، OpenAPI | فصل ERP Core عن الأنظمة الخارجية |
| [Saleor-Odoo Bridge](https://github.com/BekkiBay/saleor-odoo-bridge) | Odoo 19 CE، FastAPI، Redis، Workers، Outbox، Docker | Synchronization آمن وقابل للاستعادة |
| [Shopinvader](https://github.com/shopinvader/odoo-shopinvader) | Odoo backend، FastAPI endpoints، واجهات خارجية | استقلالية الـ Frontend |
| [frePPLe](https://github.com/frePPLe/frepple) | Forecasting، Inventory Planning، Optimization، ERP Integration | بناء الـ Predictive Intelligence |
| [Tecnativa Doodba](https://github.com/Tecnativa/doodba) | Docker-based Odoo deployment، Custom Addons، Dependencies | استضافة Odoo وتطويره باستقلالية |
| [Estée Lauder](https://cloud.google.com/blog/products/serverless/cloud-run-worker-pools-at-estee-lauder-companies) | FastAPI، Cloud Run، Async AI Processing | فصل الـ AI workloads عن الـ Web API |
| [Liveblocks](https://www.cloudflare.com/en-gb/case-studies/liveblocks/) | Workers، Durable Objects، WebSockets | Realtime services قابلة للتوسع |
| [Chatbase](https://supabase.com/customers/chatbase) | PostgreSQL، Auth، Realtime، Storage، pgvector | Managed AI Backend |

الحالات دي بتثبت استخدام الأنماط الهندسية في منتجات فعلية، مع اختلاف أحجام المشاريع ومتطلباتها.

وبالنسبة لإطار البحث، راجعت GitHub repositories والـ Issues والـ PRs والوثائق الرسمية وStackShare وReddit وHacker News وX. نتائج X كانت محدودة، وبيانات StackShare المتاحة أقدم، فكان الاعتماد الرئيسي على الكود الفعلي والوثائق الحالية.

# 3. AI Features Audit

ده اقتراحي لمعالجة الحاجات المعقدة الموجودة في الـ PRD وتحويلها لقدرات عملية.

| الـ Feature | الاتجاه المناسب لمشروعنا |
|---|---|
| Demand Forecasting | StatsForecast، Statistical Models |
| Customer Churn | Logistic Regression أو Gradient Boosting |
| Customer Lifetime Value | Transaction-based prediction |
| Stockout Risk | Demand Forecasting + Inventory Rules + ML عند توافر البيانات |
| Supplier Risk | Supplier Scorecards + Tabular ML |
| Payment Risk | Late Payment Prediction من تاريخ الفواتير والمدفوعات |
| Anomaly Detection | Business Rules + Isolation Forest |
| Recommendations | Item Similarity أو Collaborative Filtering |
| Optimization | OR-Tools لحل القيود والتخصيص والجدولة |
| Explainability | SHAP حيث يناسب النموذج |
| RAG | PostgreSQL + pgvector + Permission-aware Retrieval |
| Agents | Controlled Tool Calling + Human Approval |

دي اختيارات مرشحة للتقييم بناءً على البيانات والنتائج المطلوبة لكل feature.

الأدلة الصناعية تشمل [SAP Supplier Evaluation](https://help.sap.com/docs/SAP_S4HANA_CLOUD/0e602d466b99490187fcbb30d1dc897c/d628857f20b146dc818ffdcc11e3dea0.html)، [SAP Payment Prediction](https://help.sap.com/docs/SAP_BUSINESS_BYDESIGN/2754875d2d2a403f95e58a41a9c7d6de/33850e53b6d14a17aebe47111da3eb6b.html)، [Microsoft Customer Churn](https://learn.microsoft.com/en-us/dynamics365/customer-insights/data/predict-transactional-churn)، [Stripe Radar](https://support.stripe.com/questions/how-radar-prevents-ach-and-sepa-direct-debit-payment-fraud)، [StatsForecast](https://github.com/Nixtla/statsforecast)، [OR-Tools](https://developers.google.com/optimization/routing).

**أرشح إزالة أو تأجيل الآتي من نطاق التنفيذ الإلزامي.**

- GNN كسيناريو إلزامي للـ Supplier Risk.
- Neuro-Symbolic AI كسيناريو إلزامي للـ Anomaly Detection.
- LLM Fine-tuning قبل إثبات الحاجة إليه.
- فرض Agent مستقل لكل module.
- Enterprise Feature Store.

الـ Business Features نفسها تقدر تتنفذ بأساليب أبسط، وقرارات تعديل الـ PRD تظل محتاجة اعتمادك.

# 4. الخمسة Tech Stack Variants

## Variant 1 — Odoo-centric self-hosted

أقل تعقيد تشغيلي.

| Layer | Technology |
|---|---|
| ERP Core | Odoo Community |
| Frontend | Odoo OWL |
| Custom Backend | Python + FastAPI |
| ERP Database | PostgreSQL |
| Analytics & Vector | Separate PostgreSQL databases + pgvector |
| Background Jobs | OCA Queue Job |
| Identity | Odoo Authentication |
| Deployment | Docker Compose على سيرفر متاح |

**المميزات:** تحكم كامل، عدد قليل من الخدمات، وإعادة استخدام قوية للـ Odoo ecosystem.

**القيود:** تخصيصات الواجهة مرتبطة أكثر بإصدارات Odoo، والتوسع يحتاج موارد وتوزيع أحمال إضافية.

**التكلفة:** صفر ترخيص، وصفر تكلفة استضافة إضافية بشرط وجود سيرفر متاح.

---

## Variant 2 — Self-hosted modular services

فصل الخدمات بشكل أكبر مع امتلاك الـ Infrastructure.

| Layer | Technology |
|---|---|
| ERP Core | Odoo Community |
| Frontend | OWL + Next.js أو React |
| Custom Services | FastAPI أو Rust/Axum حسب الحاجة |
| Databases | PostgreSQL منفصل للـ ERP وللخدمات |
| Identity | Keycloak/OIDC |
| Background Jobs | PostgreSQL Queue أو Redis-based Worker |
| Deployment | Coolify + Docker |
| Hosting | University Server أو Oracle Always Free |

**المميزات:** كل custom service يقدر يتطور ويتعمله deploy بصورة مستقلة، مع حرية اختيار اللغة والـ framework.

**القيود:** مسؤولية الـ backups والـ monitoring والـ networking عليك. التوسع الفعلي مرتبط بموارد السيرفر.

Oracle حالياً يوفر ضمن Always Free ما يعادل **2 OCPUs و12 GB RAM** من Ampere A1، مع احتمال عدم توافر الـ capacity أو استرداد الـ idle instances.

المصادر [Coolify](https://coolify.io/docs)، [Oracle Always Free](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)، [Axum](https://github.com/tokio-rs/axum).

---

## Variant 3 — Hybrid serverless

**ده أقرب Variant للاتجاه اللي شرحته.**

| Layer | Technology |
|---|---|
| ERP Core | Odoo CE على persistent host |
| Frontend | Next.js/Vercel أو Cloudflare Workers |
| Custom APIs | Google Cloud Run |
| Application Database | Neon |
| Realtime | Cloudflare Durable Objects |
| Messaging | Cloudflare Queues |
| Identity | Kinde |
| Object Storage | Cloudflare R2 |
| AI Services | Cloud Run + AI Gateway |

**المميزات:** Independent deployment وIndependent scaling للخدمات الخارجية، مع حرية إضافة خدمات Python أو Rust أو TypeScript.

**القيود:** تكامل أكبر بين الـ providers، وCold Starts، وتكاليف مرتبطة بالاستهلاك، وضرورة ضبط الاتصالات والـ authentication بين الخدمات.

ده مسار قوي لما يتوفر حساب استضافة مناسب وضمان التحكم في الـ billing.

---

## Variant 4 — Managed backend platform

دمج مجموعة من الخدمات في منصة واحدة.

| Layer | Technology |
|---|---|
| ERP Core | Odoo CE على persistent host |
| Frontend | Next.js أو React |
| Analytics & App Database | Supabase PostgreSQL |
| Identity | Supabase Auth |
| Realtime | Supabase Realtime |
| RAG Storage | pgvector |
| Object Storage | Supabase Storage |
| AI Backend | FastAPI على Cloud Run أو السيرفر الخاص |

**المميزات:** عدد integrations أقل، مع وجود Authentication وRealtime وDatabase وStorage في نفس الـ platform، ودعم عزل البيانات باستخدام RLS.

**القيود:** الـ Free plan معرض للـ pausing بسبب قلة النشاط، وسعة قاعدة البيانات محدودة، والـ automatic backups غير متاحة ضمن الخطة المجانية.

المصادر [Supabase Pricing](https://supabase.com/pricing)، [RAG with Permissions](https://supabase.com/docs/guides/ai/rag-with-permissions).

---

## Variant 5 — Managed Odoo Enterprise

| Layer | Technology |
|---|---|
| ERP Core | Odoo Enterprise |
| ERP Hosting | Odoo.sh |
| Frontend | OWL + Next.js |
| Custom Services | Cloud Run |
| Application Database | Neon أو Supabase |
| AI | External AI Services |

**المميزات:** الاستفادة من إمكانيات Enterprise، وإدارة Odoo hosting والـ backups والـ staging بشكل أسهل.

**القيود:** تكلفة اشتراك Enterprise وتكلفة Odoo.sh منفصلتين.

الـ Variant ده مناسب فقط لو الجامعة أو جهة أخرى وفرت الترخيص والاستضافة.

# 5. مقارنة التكلفة الفعلية للخدمات

الأسعار والحدود التالية حسب الوثائق المتاحة في 23 ديسمبر 2026.

| الخدمة | الـ Free Tier | القيد المؤثر |
|---|---|---|
| Vercel Hobby | مجاني | Personal/non-commercial use |
| Cloudflare Workers | 100,000 request/day | 10 ms CPU لكل HTTP request |
| Cloudflare Queues | 10,000 operation/day | 24 ساعة message retention |
| Google Cloud Run | 2M requests/month + compute allowance | Overage قابل للفوترة |
| Neon | 1 GB DB/project + 100 CU-hours/month | توقف الـ compute عند نفاد الحصة |
| Supabase | 500 MB DB | Pausing وغياب automatic backups |
| Kinde | 10,500 MAU | 5 Active Organizations ضمن الخطة المجانية |
| Oracle Always Free | 2 OCPUs و12 GB RAM | Capacity وIdle Reclamation |
| Azure for Students | $100 credits | مشروط بالأهلية ومحدود زمنياً |

المصادر [Vercel](https://vercel.com/legal/terms)، [Cloudflare Workers](https://developers.cloudflare.com/workers/platform/pricing/)، [Cloudflare Queues](https://developers.cloudflare.com/changelog/post/2026-02-04-queues-free-plan/)، [Cloud Run](https://cloud.google.com/run/pricing)، [Neon](https://neon.com/docs/introduction/plans)، [Kinde](https://www.kinde.com/pricing/)، [Azure for Students](https://azure.microsoft.com/en-us/free/students).

فيه اكتشاف مهم هنا. خدمة زي Cloud Run مناسبة جداً للـ stateless APIs والـ ML jobs، لكن تشغيل Odoo نفسه عليها مع الـ Cron وPostgreSQL والـ Filestore المحتاجين persistence هيحتاج معالجة إضافية للتخزين والتشغيل والتكلفة. [Cloud Run Container Contract](https://docs.cloud.google.com/run/docs/container-contract).

# 6. الـ Separation of Concerns والـ Multi-tenancy

التصور المشترك للـ Variants

```mermaid
flowchart TD
    A[Native Odoo UI] --> B[Odoo ERP Core]
    C[Custom Frontend] --> D[Custom API Services]
    D --> B
    B --> E[ERP PostgreSQL]
    B --> F[Data Integration]
    F --> G[Analytics and Feature Data]
    G --> H[ML and Optimization]
    G --> I[RAG and Copilot]
    H --> D
    I --> D
    D --> J[Identity and Authorization]
    D --> K[Audit and Approvals]
```

بالنسبة للـ Multi-tenancy، عندنا اتجاهين قابلين للدراسة.

- **Multi-company داخل Odoo Database واحدة.** مناسب لو الشركات تابعة لنفس المؤسسة وفيه احتياج لمشاركة بعض البيانات.
- **Database per tenant.** يوفر عزل أقوى للعملاء المستقلين، مع زيادة مسؤولية provisioning والـ backups والـ migrations.

الـ tenant isolation لازم يمتد للـ APIs والـ AI conversations والـ RAG documents والـ Background Jobs والـ Realtime channels.

المصادر [Odoo Multi-company Guidelines](https://www.odoo.com/documentation/19.0/developer/howtos/company.html)، [Odoo Deployment](https://www.odoo.com/documentation/19.0/administration/on_premise/deploy.html).

# 7. التقييم النهائي

ده تقييمي الهندسي بناءً على القيود اللي حددتها.

| Variant | Scalability | Flexibility | سهولة التشغيل | ملاءمة الميزانية |
|---|---|---|---|---|
| 1. Odoo-centric | متوسطة | متوسطة | مرتفعة | مرتفعة |
| 2. Self-hosted modular | مرتفعة | مرتفعة جداً | متوسطة | مرتفعة |
| 3. Hybrid serverless | مرتفعة جداً | مرتفعة جداً | متوسطة | مشروطة |
| 4. Managed backend | مرتفعة | مرتفعة | مرتفعة | مشروطة |
| 5. Managed Odoo Enterprise | مرتفعة | مرتفعة | مرتفعة | تحتاج تمويلاً |

رجعت في التقييم للمراجع الموجودة عندك.

- **Fundamentals of Software Architecture** لتقييم الـ Architecture Characteristics والـ Trade-offs.
- **Building Microservices** لتقييم استقلالية الخدمات وأعباء توزيعها.
- **Designing Data-Intensive Applications** لفصل الـ OLTP عن الـ Analytical workloads والـ Data Integration.
- **Designing Web APIs** لتحديد الـ API Contracts وإمكانية تطوير الخدمات باستقلالية.

## ترشيحي

**Variant 3** أقرب اتجاه لرؤيتك، خصوصاً استقلالية الـ services والـ deployments والـ scalability.

**Variant 2** أقوى بديل عند أولوية الميزانية الصفرية والتحكم في الـ infrastructure.

الاختيار النهائي بينهما يتوقف على توافر استضافة Odoo الدائمة، وحدود الحسابات السحابية، وحجم البيانات الفعلية.

وبالنسبة لـ `create-verification-skill`، المشروع الحالي يحتوي على وثائق المتطلبات فقط. إنشاء الـ verification skill وتشغيله يتطلب وجود تطبيق فعلي وواجهات وأوامر تشغيل قابلة للتحقق.

تم تعديل `AGENTS.md` والتحقق من التعديل. أما `prd.md` و`modules.md` فلم يتم تعديلهما، والـ five variants معروضة للاختيار قبل الدخول في الـ Architecture وSystem Design.
