# الهيكلية التقنية لمنصة AdPilot (AI-Driven AdTech)

تعتمد الهيكلية على فصل المهام بين واجهة المستخدم (Frontend)، محرك الذكاء الاصطناعي (AI Layer)، ومحرك الإعلانات (Ads Engine).

## 1. الطبقات الأساسية (Core Layers)

### أ. طبقة المستخدم (User Layer)
*   **Frontend:** React Native (للجوال) + Next.js (للوحة التحكم).
*   **Input:** واجهة بسيطة جداً (Chat-based أو Form-based) تطلب 4 مدخلات فقط: (النشاط، المدينة، الميزانية، الهدف).

### ب. طبقة الذكاء الاصطناعي (AI Layer - The Brain)
*   **Campaign Architect:** يستخدم LLM (مثل GPT-4o أو Claude 3.5) لتحليل مدخلات المستخدم وتحديد الاستراتيجية (المنصة الأنسب، الجمهور، الكلمات المفتاحية).
*   **Creative Engine:**
    *   **Text Generation:** توليد نصوص إعلانية (Hooks, Body, CTA) متوافقة مع سياسات المنصات.
    *   **Image/Video Generation:** الربط مع APIs مثل Midjourney أو Flux لتوليد صور، و HeyGen أو Runway لتوليد فيديوهات قصيرة.
*   **Audience Builder:** تحويل وصف المستخدم إلى "Targeting Parameters" دقيقة لكل منصة (Snapchat Interests, TikTok Hashtags, Meta Lookalikes).

### ج. محرك الإعلانات (Ads Engine - The Executor)
*   **API Connectors:** الربط المباشر مع Marketing APIs (Snap, TikTok, Meta, Google).
*   **Auto-Publisher:** جدولة ونشر الحملات تلقائياً بعد موافقة المستخدم.
*   **Budget Optimizer:** خوارزمية تراقب الأداء كل ساعة وتوزع الميزانية بين المنصات بناءً على الـ ROAS.

### د. طبقة البيانات والتحليلات (Analytics & CRM)
*   **Data Warehouse:** تخزين نتائج الحملات لتحسين نماذج الذكاء الاصطناعي الخاصة بالمنصة.
*   **WhatsApp Integration:** ربط الحملات بـ WhatsApp Business API لتتبع الـ Leads وتحويلهم إلى مبيعات.

---

## 2. تدفق البيانات (Data Flow)
1.  **المستخدم:** يدخل "مطعم شاورما في الرياض، ميزانية 2000 ريال".
2.  **AI Layer:** يحلل أن "سناب شات" هو الأفضل لهذا النشاط في الرياض، ويولد 3 تصاميم إعلانية ونصوص جذابة.
3.  **Ads Engine:** ينشئ الحملة على سناب شات باستهداف (عشاق الطعام، سكان الرياض، الفئة العمرية 18-35).
4.  **Optimization Engine:** يلاحظ أن الإعلان رقم 2 يحقق نقرات أكثر، فيحول 70% من الميزانية له تلقائياً.
5.  **Analytics:** يرسل تقرير يومي للمستخدم عبر الواتساب: "حملتك حققت 50 طلباً جديداً اليوم، تكلفة الطلب 4 ريال".

---

## 3. التقنيات المقترحة (Tech Stack)
*   **Backend:** Node.js (TypeScript) أو Python (FastAPI).
*   **Database:** PostgreSQL (للبيانات المنظمة) + Redis (للكاش والمهام اللحظية).
*   **AI Integration:** LangChain (لإدارة تدفقات الـ AI) + OpenAI/Anthropic APIs.
*   **Infrastructure:** AWS أو Google Cloud (مع التركيز على خوادم في السعودية لتقليل الـ Latency).
