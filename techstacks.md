# اختيارات الـTech Stack لنظام ERP مبني على Odoo

**الترشيح الأول من حيث المرونة هو Variant 3.** لو الأولوية إن الخدمات الإضافية تقف عند نفاد الحصة قبل ما تتخصم فلوس، ابدأ بتقييم Variant 1 من غير خدماته الاختيارية المدفوعة. استضافة Odoo المُدارة شرط مشترك لسه محتاج تغطية مالية مؤكدة. مفيش بديل هنا ثبت إنه يحقق كل الشروط مجانًا من أول خدمة لآخر خدمة.

نطاق المقارنة هو [الموديولات التمانية](modules.md#module-coverage-summary) في أول إصدار إنتاجي، لحد عشرة مستخدمين كبداية، مع [عزل المؤسسات وقابلية تغيير المكونات](prd.md#5-non-functional-requirements-and-constraints). كل الاختيارات سحابية مُدارة. لا توجد موافقة على دفع شخصي. الترتيب توصية بحثية بتاريخ 23 ديسمبر 2026، واختيار المزوّد النهائي مفتوح.

## 1. ترتيب الأولوية

رتّبت البدائل على أساس حرية تغيير الواجهة ولغة الخدمات، واستقلال نشر وتوسيع الـAI، ثم مخاطر الفوترة والاعتمادية وعبء الربط. الترتيب يفترض فقط للمقارنة إن استضافة الكور مغطاة. من غير التغطية دي، مفيش إطلاق إنتاجي معتمد لأي بديل.

| الأولوية | رقم البديل | إيه اللي يرجّحه؟ | إمتى تغيّر الترتيب؟ |
|---|---|---|---|
| 1 | **3 · Hybrid serverless** | تشغيل Python وRust وTypeScript بشكل مستقل، واختيار مختلف لكل خدمة | ينزل لو مفيش جهة تغطي تجاوزات Cloud Run أو لو تعدد المزوّدين بقى عبء |
| 2 | **4 · Managed backend platform** | أقل شغل ربط بين الهوية والملفات والـRealtime والبحث | يطلع للأول لو بساطة الإدارة أهم، بشرط حل التوقف والنسخ الاحتياطي |
| 3 | **1 · Cloudflare Workers + Neon** | أوضح حدود استهلاك للواجهة والـAPI الخفيف والاستدلال الجاهز | يطلع للأول لو ده يكفي والإنفاق الإضافي ممنوع. أحمال Python الثقيلة تحتاج حوسبة منفصلة |
| 4 | **2 · Azure Container Apps + Jobs** | تشغيل خدمات بلغات مختلفة ووظائف مجدولة تحت إدارة واحدة | يتقدم لو فيه تمويل Azure مؤكد ومهام Python طويلة أو متقطعة |
| 5 | **5 · AWS Lambda + SQS** | عزل أحداث التكامل ومستهلكيها وإعادة المحاولة لكل مهمة | يتقدم لو الأحداث القصيرة هي الحمل الأساسي وفيه حساب إنتاج مموّل |

## 2. هنستضيف Odoo فين؟

**المرشح الأول للتحقق هو Odoo Community 19 على Cloud Clusters** لتقليل تكلفة الكور لو فيه تمويل، والبديل Easy Instance لو محتاجين بيئة Staging ودعم إصدار 20. المزوّد مسؤول عن تشغيل Odoo وقاعدة بياناته والملفات والتحديثات. قواعد بيانات الخدمات الخارجية مخصصة لبيانات التطبيقات والتحليلات.

| العرض | اللي ثبت من المزوّد | أثره على القرار |
|---|---|---|
| [Cloud Clusters](https://www.odclusters.com/faq) | إدارة التشغيل والترقية والنسخ، وCommunity حتى 19، وتجربة 7 أيام. [صفحة الأسعار](https://www.odclusters.com/odoo-pricing) عرضت Express بـ4.99 دولار شهريًا ونسختين شهريًا، و[صفحة الخدمة](https://www.odclusters.com/odoo-cloud) عرضت 4.19 | السعر ومدة التعاقد محتاجين عرض مؤكد. احتفاظ 7 أيام مع نسختين في الشهر ممكن يسيب فترات من غير نسخة تلقائية متاحة. لازم حل استعادة موثوق قبل الاعتماد |
| [Easy Instance](https://easyinstance.com/odoo-community-hosting) | Community من 16 لـ20 وإضافات مخصصة ونسخ يومية للداتا والملفات. [Starter](https://easyinstance.com/pricing) بـ30 دولار شهريًا لعامل واحد و10 GB وتجربة 10 أيام | أقوى على الورق للاسترجاع وتجربة الترقيات، وتكلفته أعلى. وصف الخطة لعشرة مستخدمين تقدير المزوّد |
| [Odoo Online](https://www.odoo.com/pricing) و[Education](https://www.odoo.com/education/odoo-online) | One App Free محدود بتطبيق وتوابعه. [External API](https://www.odoo.com/documentation/20.0/developer/reference/external_api.html) غير متاح على One App Free وStandard. التعليم يصف شركة افتراضية لمدة 24 شهرًا | مفيش إثبات لحقوق استخدام إنتاجي بالموديولات والـAPI المطلوبين في العرض التعليمي. [Odoo Online](https://www.odoo.com/documentation/20.0/administration/hosting.html) لا يقبل إضافات مخصصة |
| [OEC.sh](https://oec.sh/free-odoo-hosting) | الإدارة مجانية، وحساب السيرفر وتكلفته على العميل | مستبعد لأنه يتطلب بنية تحتية من العميل |

الأسعار المعروضة تخص العرض الأساسي. ماتحسبهاش تلقائيًا لكل المؤسسات مجتمعة. لازم المزوّد يؤكد عدد قواعد البيانات المعزولة وتكلفتها، وحقوق الـAPI لكل مستخدم، وإضافاتنا، ومكان البيانات، والنسخ والاستعادة لكل مؤسسة. لو الجامعة أو جهة راعية عندها عقد مُدار ينطبق عليه ده، ممكن يحقق صفر دفع شخصي. مفيش عقد مؤكد حاليًا.

**الإصدار:** كود JSON-2 موجود في [19](https://github.com/odoo/odoo/blob/19.0/addons/rpc/controllers/json2.py) و[20](https://github.com/odoo/odoo/blob/20.0/addons/rpc/controllers/json2.py)، و[queue_job موجود لـ20](https://github.com/OCA/queue/blob/20.0/queue_job/__manifest__.py). اختيار 19 هنا مرتبط باستضافة وإضافات محددة. وجود الكود وحده ما يضمنش إن المضيف فاتح الوصول. نقارن تغطية [الإصدارات](https://www.odoo.com/page/editions) خصوصًا المحاسبة وHR والمخازن، وتراخيص الإضافات قبل تثبيت الإصدار.

## 3. الأدلة اللي غيّرت الاختيارات

| المشروع والدليل | طريقة التنفيذ والمقايضة | أثرها عندنا |
|---|---|---|
| [Schneider Electric مع SAP S/4HANA](https://www.sap.com/central-asia-caucasus/blogs/how-schneider-electric-india-eliminated-manual-shipping-delays) و[نموذج SAP المفتوح](https://github.com/SAP-samples/cross-stack-partner-reference-extension) | التكامل والواجهة وتجميع البيانات خارج الكور. سهولة الترقية مقابل إدارة عقود الربط. نموذج GitHub تعليمي منفصل عن كود الشركة | 2 و3 للخدمات المستقلة، و5 للأحداث |
| [Shopinvader](https://github.com/shopinvader/odoo-shopinvader) و[OCA REST](https://github.com/OCA/rest-framework) | واجهة خارجية فوق Odoo عبر FastAPI. الفرع المراجع لـShopinvader هو 18، وإضافة OCA متاحة على 19 | 3 و4 يدعموا واجهة مخصصة. استضافة FastAPI داخل Odoo تربط نشره بترقية Odoo |
| [Saleor–Odoo Bridge](https://github.com/BekkiBay/saleor-odoo-bridge) | FastAPI وRedis وworker وسجل إرسال داخل Odoo مع تسوية دورية. بيعالج التكرار مقابل حالة إضافية لازم تتراقب | 1 و3 و5 يستفيدوا من سجل الإرسال وتسوية الأحداث مع مصدرها |
| [Frappe Cloud](https://docs.frappe.io/cloud/new/pilot/sites) و[كود الترقية والاسترجاع](https://github.com/frappe/press/blob/develop/press/press/doctype/site_update/site_update.py) | قاعدة وملفات لكل Site مع مشاركة موارد وإصدارات التطبيقات. [نقاش #5849](https://github.com/frappe/press/issues/5849) في مارس 2026 بيوضح عبء تنوع خطط العزل | لكل البدائل، نفرّق بين عزل البيانات وتخصيص موارد لكل عميل |
| [Dynamics 365 Business Events](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/business-events/home-page) و[نقل البيانات](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/azure-synapse-link-select-fno-data) | الحدث صغير، ممكن يتكرر أو يوصل بترتيب مختلف. فيه نقل منفصل لتغييرات البيانات والحذف | 2 و3 و5 يفصلوا الإشعارات عن تغذية الـML والتاريخ التحليلي |
| [Frappe CRM PR #4278](https://github.com/frappe/crm/pull/4278) و[ERPNext #53640](https://github.com/frappe/erpnext/issues/53640) | تعديل ديسمبر 2026 بيراجع الحالة بعد اكتمال المعاملة في نفس الموقع. بلاغ مارس عن افتراض علاقة واحدة بين العميل والصفقة | كل بديل يحتاج معرفات مستقرة ومراجعة الحالة قبل تنفيذ الأثر. البلاغ مش دليل إن نفس العيب موجود عندنا |

[Reddit](https://www.reddit.com/r/Odoo/comments/1xa7scm/odoosh_alternatives/) و[Hacker News](https://news.ycombinator.com/item?id=46439993) أثاروا تكلفة إدارة الاستضافة وترقية الإضافات. استخدمناهم لتحديد أسئلة التحقق. نتائج X وStackShare المتاحة ماقدمتش دليل حديث كفاية لترجيح خدمة. دراسات المزوّدين بتوضح استخدام فعلي، وأمثلة GitHub بتوضح طريقة الربط. ولا واحدة منهم بتثبت قدرة حساباتنا.

## 4. الخمس اختيارات بالتفصيل

كل بديل بيستخدم Odoo المُدار الموضح في القسم 2، وبيحتفظ بالواجهة الأصلية OWL للوظائف الجاهزة. الواجهة المخصصة اختيار مستقل. مفيش إلزام بتطبيق منفصل لكل موديول أو بتشغيل كل خدمة مذكورة من أول يوم.

### Variant 1 — Cloudflare Workers + Neon

يناسب واجهة مخصصة وطلبات خفيفة وRAG بيستخدم نموذج جاهز. الخدمات الخفيفة بتتوسع على شبكة Cloudflare، والحوسبة الثقيلة لها قرار تكلفة مستقل.

| المسؤولية | الاختيار المقترح |
|---|---|
| الواجهة والـAPI | React + Vite على Workers Static Assets أو Next.js عبر OpenNext. كل API مخصص Worker مستقل بـTypeScript |
| الهوية والبيانات | Neon Auth، وNeon Postgres مع pgvector وObject Storage للملفات المصرح بيها |
| المعالجة | Cloudflare Queues لفهرسة المستندات على دفعات. سجل حالة دائم في Neon، وDurable Objects عند احتياج تنسيق حي بين مستخدمين |
| AI | Workers AI مع Cloudflare AI Gateway. مهام Python الثقيلة على Modal فقط مع تغطية مالية مؤكدة |
| حدود الاستبدال | [Rust عبر Wasm](https://developers.cloudflare.com/workers/runtime-apis/webassembly/) مناسب للكود المتوافق. تشغيل خدمة Axum أصلية أو مكتبات Python ثقيلة يرجّح 2 أو 3 |

[مشروع Cloudflare RAG](https://github.com/rafalwilinski/cloudflare-rag) بيستخدم Workers وD1 وVectorize وR2. اقتراحنا يبدّل تخزين البحث بـNeon علشان نوحّد البيانات المشتقة وعزلها. ده بيضيف اتصال خارجي. [Neon driver](https://neon.com/docs/serverless/serverless-driver) و[Workers AI binding](https://developers.cloudflare.com/ai-gateway/integrations/aig-workers-ai-binding/) بيوضحوا نقاط الربط. [أمثلة Modal](https://github.com/modal-labs/modal-examples) لحوسبة Python اختيارية.

**حد التشغيل:** شاشة ثابتة أخف من SSR. استهلاك CPU أو حصة الاستدلال ممكن يوقف طلب حتى مع مستخدم واحد. تعطّل التلخيص يوقف التلخيص فقط، وتفضل المعاملات الأصلية متاحة.

### Variant 2 — Azure Container Apps + Jobs

يناسب خدمات Python وRust مستقلة ومهام تحليلية طويلة أو مجدولة. المنصة بتدير موارد التشغيل وتوسيعها.

| المسؤولية | الاختيار المقترح |
|---|---|
| الواجهة والهوية | React كملفات ثابتة على Cloudflare أو Next.js كتطبيق Azure مستقل. [Microsoft Entra عبر Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/authentication) مع ربط المؤسسة بصلاحيات Odoo |
| الـAPI | FastAPI أو Axum، لكل خدمة إصدار وسياسة توسع مستقلة على Consumption مع إمكانية النزول لصفر |
| البيانات | Neon Postgres وpgvector وObject Storage. تجنب إبقاء الحوسبة نشطة باستعلامات دورية بلا عمل |
| AI والمهام | [Container Apps Jobs](https://learn.microsoft.com/en-us/azure/container-apps/jobs) لمهام Python المجدولة أو عند الطلب. Workers AI للاستدلال المسموح. Azure Queue Storage لو اتطلب تشغيل بالأحداث مع مراجعة تكلفتها |
| التحديثات | حالة المهمة تتقري من الـAPI. نضيف قناة حية لما يتطلبها الاستخدام |

[Microsoft Business Central](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/integration-azure-overview) بيوضح التكامل مع خدمات Azure. [مثال Azure Jobs](https://github.com/Azure-Samples/container-apps-jobs) بيفصل إرسال المهام والمعالجة والنتائج باستخدام Service Bus. استبدال الوسيط بجدولة مباشرة يقلل الخدمات، مقابل انتظار موعد التشغيل. [بلاغ #1650](https://github.com/microsoft/azure-container-apps/issues/1650) من فبراير 2026 مغلق، ووصف حالة انتهى فيها البرنامج وفضلت المهمة معلقة. عشان كده حالة النتيجة أهم من مجرد بدء المهمة.

**حد التشغيل:** التوسع من صفر ممكن يبطّأ أول طلب. [الوظائف بتتحاسب أثناء التنفيذ](https://learn.microsoft.com/en-us/azure/container-apps/billing) والتخزين والسجلات ونقل البيانات ليهم حساب منفصل.

### Variant 3 — Hybrid serverless

بيحتفظ بالاختيارات الأصلية. أقوى سبب لترشيحه إن تغيير لغة خدمة أو توسيع أحمال الـAI ممكن يحصل بشكل مستقل عن الواجهة والكور.

| المسؤولية | الاختيار المقترح |
|---|---|
| الواجهة | Next.js على Cloudflare Workers عبر [OpenNext](https://developers.cloudflare.com/workers/framework-guides/web-apps/opennext/) أو Vercel لو شروط الخطة تناسب الاستخدام |
| الـAPI | [Cloud Run Services](https://docs.cloud.google.com/run/docs/deploying-source-code) لخدمات FastAPI وTypeScript. Rust/Axum قابل للتشغيل كخدمة مبنية بشكل متوافق مع المنصة، وله مسار بناء مختلف عن Python |
| بيانات التطبيق والهوية | Neon Postgres وpgvector، وKinde للمؤسسات والدخول، وCloudflare R2 للملفات. Neon Object Storage بديل لو توحيد المزوّدين أهم من فصل حصة النقل |
| التحديثات والرسائل | Cloudflare Durable Objects للجلسات المشتركة عند الحاجة. Cloudflare Queues مع Worker مستهلك يرسل طلب موثّق للخدمة، أو [Cloud Tasks](https://docs.cloud.google.com/run/docs/triggering/using-tasks) لو المستهلك Cloud Run فقط |
| AI | Cloud Run Jobs للتدريب والفهرسة والمعالجة الدفعية. خدمة مستقلة للاستعلام وRAG مع AI Gateway ومزوّد معتمد |

[Estée Lauder](https://cloud.google.com/blog/products/serverless/cloud-run-worker-pools-at-estee-lauder-companies) استخدمت Worker Pools لمهام السحب، و[Liveblocks](https://www.cloudflare.com/case-studies/liveblocks/) استخدمت Durable Objects لغرف التعاون. المهام المتقطعة هنا مرشحة لـJobs لتفادي مستهلك دائم. نستخدم وسيط رسائل واحد لكل مسار، ونتجنب الاعتماد على سحب رسائل من خدمة توقفت عند الصفر.

**حد التشغيل:** تكامل هويات وسجلات وفواتير بين مزوّدين. لازم منع تضاعف الطلبات على Odoo عند توسع الـAPI، وتحديد حدود التنفيذ وإعادة المحاولة. [Cloud Run](https://cloud.google.com/run/pricing) قابل للفوترة فوق الحصة.

### Variant 4 — Managed backend platform

بيحتفظ بـSupabase كمزوّد رئيسي للخدمات الإضافية. ده يقلل عدد نقاط الربط ويزوّد أثر تعطل مشروع واحد.

| المسؤولية | الاختيار المقترح |
|---|---|
| الواجهة | Next.js أو React على Cloudflare |
| الهوية | Supabase Auth، أو [OIDC خارجي](https://supabase.com/docs/guides/auth/third-party/overview) بعد التحقق من توافق التوكن |
| البيانات والملفات | Supabase Postgres للبيانات المشتقة، وpgvector للبحث، وStorage للملفات، وRealtime للقنوات المصرح بيها |
| الـAPI والمهام | Edge Functions للتنسيق الخفيف، و[Supabase Queues](https://supabase.com/docs/guides/queues) مع مستهلك مجدول، وCloud Run لخدمات Python أو Rust المستقلة |
| AI | FastAPI على Cloud Run للـRAG وJobs للـML. Workers AI أو مزوّد خارجي معتمد للاستدلال |

[Chatbase](https://supabase.com/customers/chatbase) مثال على تجميع الخدمات، و[دليل الفهرسة بالكود](https://github.com/supabase/supabase/blob/master/apps/docs/content/guides/ai/automatic-embeddings.mdx) بيوضح فصل طلب الفهرسة عن تنفيذها. [البحث بصلاحيات](https://supabase.com/docs/guides/ai/rag-with-permissions) لازم يشمل المستند ونتيجة البحث. صلاحيات Odoo تفضل مرجع العمليات.

**حد التشغيل:** التوقف بعد الخمول ممكن يعطّل الهوية والبيانات معًا. [نسخ قاعدة البيانات](https://supabase.com/docs/guides/platform/backups) ما بتسترجعش محتوى ملفات Storage، فاسترجاعهم محتاج تغطية منفصلة.

### Variant 5 — AWS Lambda + SQS

يناسب التخصيصات اللي بتبدأ بحدث، زي وصول مستند أو انتهاء عملية تستدعي إعادة حساب. كل نوع مهمة له مستهلك مستقل.

| المسؤولية | الاختيار المقترح |
|---|---|
| الواجهة والهوية | React على Cloudflare Static Assets، وAmazon Cognito مع [API Gateway HTTP API وJWT](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) |
| الـAPI | Lambda Event Functions بـPython أو TypeScript أو [Rust runtime client](https://docs.aws.amazon.com/lambda/latest/dg/lambda-rust.html) |
| البيانات | Neon Postgres للحالة والنتائج وpgvector، وNeon Object Storage للوثائق. الرسائل تحمل مراجع للملفات |
| المهام | SQS مع مستهلك Lambda لكل فئة وحد للتوازي ورسائل فاشلة قابلة للمراجعة. الاستعلام عن النتيجة بالـAPI |
| AI | Lambda للتحضير والاسترجاع واستدعاء Workers AI عبر HTTPS. التدريب اللي يتخطى [حد تنفيذ الوظيفة](https://docs.aws.amazon.com/lambda/latest/dg/configuration-timeout.html) يحتاج خدمة دفعية منفصلة |

[مثال AWS للـOutbox](https://github.com/aws-samples/amazon-eventbridge-pipes-dynamodb-stream-transactional-outbox) بيستخدم DynamoDB وEventBridge وLambda وSQS. بناخد منه فكرة حفظ نية الإرسال مع التغيير، من غير فرض DynamoDB على Odoo. لو التغيير داخل Odoo، سجل الإرسال الذري يحتاج دعم من المضيف داخل نفس المعاملة. لو المتاح API فقط، نستخدم تسوية دورية ونصرّح باحتمال التأخير وفقد بعض الأحداث.

**حد التشغيل:** [التسليم ممكن يتكرر](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html). بنربط كل أمر بالمؤسسة ومعرّف العملية، ونراجع النتيجة قبل إعادة أمر حساس. إدارة IAM والطوابير والتتبّع عبء إضافي على فريق صغير.

## 5. إيه اللي ممكن يكلّف فلوس؟

الحصص دي تخص الخدمات الخارجية. عدد الحسابات وحده ما يحددش تكلفة فهرسة الملفات أو مدة تدريب نموذج أو نقل البيانات. كل الأرقام من صفحات المزوّدين وقت المراجعة، ومفيش قياس لحمل المشروع الفعلي.

| الخدمة | المتاح بدون مقابل ضمن حدود الخطة | الخطر عند الاستخدام |
|---|---|---|
| [Cloudflare Static Assets](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/) و[Workers](https://developers.cloudflare.com/workers/platform/pricing/) | الملفات الثابتة مجانية. تنفيذ Worker على Free له 100 ألف طلب يوميًا و10 ms CPU للاستدعاء العادي | SSR وتشغيل كود قبل تقديم الملف يدخل ضمن حساب Worker. [Vercel Hobby](https://vercel.com/pricing) شخصي وغير تجاري، فمش معتمد تلقائيًا للمشروع |
| [Cloudflare Queues](https://developers.cloudflare.com/queues/platform/pricing/) | 10 آلاف عملية يوميًا. الرسالة المعتادة لها كتابة وقراءة وحذف | إعادة المحاولة تضيف قراءة. [الاحتفاظ 24 ساعة](https://developers.cloudflare.com/queues/platform/limits/) على Free، فحالة المهام لازم تفضل محفوظة خارج الطابور |
| [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/reference/pricing/) و[Workers AI](https://developers.cloudflare.com/workers-ai/platform/pricing/) | وظائف البوابة الأساسية مجانية. Workers AI يتيح 10 آلاف Neurons يوميًا على Free ثم يرفض عمليات إضافية لحد التجديد | المزوّد الخارجي له فاتورته. راجع [تسجيل المحتوى](https://developers.cloudflare.com/ai-gateway/observability/logging/) وامنع حفظ الطلبات والردود الحساسة بدون تصريح |
| [Neon](https://neon.com/docs/introduction/plans) | للمشروع 1 GB قاعدة بيانات و100 CU-hours شهريًا و5 GB ملفات و5 GB نقل عام شهريًا مشترك | نفاد الحوسبة أو النقل يوقف المعالجة وفق الخطة. Neon AI Gateway يحتاج رصيد مسبق وFunctions تشغّل Node.js |
| [Kinde](https://www.kinde.com/pricing/) | 5 مؤسسات نشطة مشمولة على Free وفق [قواعد الاحتساب](https://docs.kinde.com/manage-your-account/your-data/check-your-mau/) | عدد المؤسسات ممكن يكون أهم من عدد المستخدمين. [R2](https://developers.cloudflare.com/r2/get-started/) يتطلب اشتراكًا منفصلًا ومراجعة الفوترة |
| [Supabase](https://supabase.com/pricing) | مشروعان نشطان، و500 MB لقاعدة المشروع | توقف بعد أسبوع خمول وغياب النسخ التلقائية على Free. ما تعتمدش على مشروع مجاني مستقل لكل عميل |
| [Modal](https://modal.com/pricing) | 30 دولار رصيد شهري على Starter | [وسيلة دفع مطلوبة](https://modal.com/docs/guide/billing) وتحصيل بعد الرصيد. مستبعد من البداية بدون تمويل |
| [Azure Container Apps](https://azure.microsoft.com/en-us/pricing/details/container-apps/) | لكل اشتراك شهريًا 180 ألف vCPU-second و360 ألف GiB-second ومليونا طلب على Consumption | التجاوز والخدمات الملحقة قابلين للفوترة. [رصيد الطلاب](https://azure.microsoft.com/en-us/free/students) مرتبط بالأهلية والمدة، ولا نفترض حق استخدامه للإنتاج |
| [Cloud Run](https://cloud.google.com/run/pricing) و[Cloud Tasks](https://cloud.google.com/tasks/pricing) | حصة الطلبات على نظام الدفع بالطلب منفصلة عن حوسبة Jobs. أول مليون عملية Tasks شهريًا مشمولة | Jobs بتتحاسب على مدة التشغيل بحد أدنى دقيقة للمثيل. [تنبيهات الميزانية](https://docs.cloud.google.com/billing/docs/how-to/budgets) ما بتوقفش الخصم |
| [AWS Lambda](https://aws.amazon.com/lambda/pricing/) و[SQS](https://aws.amazon.com/sqs/pricing/) | مليون طلب و400 ألف GB-second شهريًا لوظائف Lambda العادية، ومليون طلب SQS شهريًا | [الحساب المجاني الجديد](https://aws.amazon.com/free/free-tier-faqs/) مؤقت لحد 6 شهور أو نفاد الرصيد أيهما أقرب. راجع [API Gateway](https://aws.amazon.com/api-gateway/pricing/) و[Cognito](https://aws.amazon.com/cognito/pricing/) والسجلات والنقل منفصلين |

## 6. إيه اللي هيتغير لما نضيف ميزة؟

| التغيير | المكوّن اللي نغيّره | إيه اللي نحافظ عليه؟ |
|---|---|---|
| نستخدم شاشة Odoo الأصلية | إعدادات الواجهة الأصلية حسب الحاجة | استخدام Odoo مباشرة من غير اشتراط تشغيل خدمات AI |
| نستبدل شاشة بـNext.js أو React | الواجهة وعميل الـAPI | عقد العملية وصلاحيات السجل وقواعد Odoo |
| ننقل خدمة من Python إلى Rust | الخدمة وبيئة تنفيذها فقط لو العقد متوافق | نفس المدخلات والنتائج والأخطاء ودلالة إعادة المحاولة. [FastAPI](https://fastapi.tiangolo.com/advanced/generate-clients/) و[Axum مع utoipa](https://docs.rs/utoipa-axum/latest/utoipa_axum/) يدعموا OpenAPI |
| نضيف توقع أو نغيّر نموذج | وظيفة التدريب أو الاستدلال وإصدار النتيجة | واجهة قراءة النتيجة، هوية العميل، زمن البيانات، وموافقة الإنسان على الفعل الحساس |
| نضيف RAG خاص أو نبدّل بوابة AI | المسترجع أو موصل المزوّد | صلاحيات الوثيقة قبل الاسترجاع وسجل الإجراء. حقائق ERP من أدوات مخوّلة، والموديل ملوش وصول مباشر للقاعدة |

**عزل العملاء.** نرشّح قاعدة Odoo وملفات مستقلة لكل مؤسسة مستقلة، مع [Multi-company](https://www.odoo.com/documentation/20.0/applications/general/companies/multi_company.html) للشركات التابعة اللي بينها مشاركة مسموحة. طريقة توفير ده عند المضيف وتكلفة كل قاعدة لسه محتاجين تأكيد. [بلاغ Odoo #259549](https://github.com/odoo/odoo/issues/259549) في أبريل 2026 عن نطاق إدارة الصلاحيات بيوضح ليه الفصل بالشركة وحدها محتاج حذر. العزل يمتد للبحث والملفات والرسائل والمحادثات وسجل التدقيق.

**الموافقات.** هوية Kinde أو Supabase أو Entra بتثبت تسجيل الدخول. قبل تنفيذ أي عملية لازم تتحدد صلاحيات مستخدم Odoo نفسه. مفتاح بوت مشترك لوحده ما يثبتش ده. كل [نداء JSON-2](https://www.odoo.com/documentation/20.0/developer/reference/external_api.html) معاملة مستقلة. العملية الحساسة تحتاج تحقق من الحالة والصلاحيات والموافقة عند التنفيذ، وتسجيل الفاعل والنتيجة حتى لو اترفضت. لو المضيف ما يقدرش يضمن ده، خلي التنفيذ من مسار Odoo الأصلي لحد ما يتثبت دعم التكامل.

**دليل الترشيح.** في مكتبة المشروع، [Building Microservices](references/Architecture/Building%20Microservices%20Designing%20Fine-Grained%20Systems%202nd%20By%20Sam%20Newman.pdf) صفحات PDF 22 و158 و504 عن النشر والتوافق والتكرار. [Designing Web APIs](references/System%20Design/Designing%20Web%20APIs%20Building%20APIs%20That%20Developers%20Love.pdf) ص141 عن توافق العملاء. [Designing Data-Intensive Applications](references/System%20Design/Designing%20Data%20Intensive%20Applications.pdf) ص114 عن فصل التحليلات. طبقنا ده في معايير المفاضلة، مع بقاء التصميم التفصيلي مفتوح.

**حدود التحقق.** المراجعة شملت الكود المنشور ووثائق الخطط والحالات العملية. مفيش بيئة اتنشرت أو حساب اتفعّل أو تكلفة فعلية اتقاست. قبل اعتماد أي اختيار، المطلوب إثبات الاستعادة والعزل وصلاحيات الـAPI، وإمكانية نشر تغيير متوافق لخدمة مستقلة، واستمرار العمليات الأساسية عند توقف AI، وتغطية أي رسوم. تفاصيل القبول في [PRD](prd.md#7-acceptance-criteria-and-verification).

## 7. مرشحات الـAI للبدائل الخمسة

ده اقتراحي لمعالجة الحاجات المعقدة الموجودة في الـ PRD وتحويلها لقدرات عملية.

| الـ Feature | الاتجاه المناسب لمشروعنا |
|---|---|
| Demand Forecasting | StatsForecast، Statistical Models |
| Customer Churn | Logistic Regression أو Gradient Boosting |
| Customer Value | تحديد هل الهدف CLV أو مبيعات قبل اختيار نموذج التوقع (OQ-03) |
| Stockout Risk | قواعد المخزون خط أساس. عرض احتمال نفاد يحتاج بيانات وتقييم، وغيابها يظهر كعدم توفر تقدير |
| Supplier Risk | Supplier Scorecards + Tabular ML |
| Payment Risk | توقّع التأخير أحد البدائل. تعريف الخطر لسه مفتوح (OQ-04) |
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
