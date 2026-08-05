# استوديو الفيديو الذكي — Sprints Video Studio

مولّد فيديوهات تعليمية بالذكاء الاصطناعي، يحوّل تعليمة بسيطة مثل *"أريد فيديو عن X، قم بتوليده"* إلى فيديو تعليمي كامل بأسلوب MOOC — يتضمن نص السيناريو، والتعليق الصوتي، والعناصر البصرية المؤقّتة، والرسوم المتحركة المتزامنة مع السرد.

هذا المستودع بُني كهيكل عمل للتعلّم (learning scaffold): يوفّر بنية المشروع، والتوثيق، وقواعد المساهمة، وسير عمل التعاون بين المتدربين، على أن يقوم المتدربون بإنشاء ملفات الميزات الفعلية كجزء من المهام المُسندة إليهم.

## نظرة عامة على الأنبوب (Pipeline)

يمرّ الطلب عبر أنبوب مراحل مرتبة، حيث تستهلك كل مرحلة المخرجات المُهيكلة للمرحلة السابقة:

```
instruction → transcript → scene plan → voiceover → timestamps → assets → composition → animation → render
```

| المرحلة | الوصف |
|---|---|
| **Transcript** | تحويل التعليمة إلى سيناريو مُهيكل (مقاطع + إشارات بصرية) |
| **Planner** | تحويل السيناريو إلى خطة مشاهد (تخطيط + عناصر بصرية لكل مشهد) |
| **Audio** | توليد التعليق الصوتي (Text-to-Speech) |
| **Alignment** | استخراج توقيتات على مستوى الكلمة/المقطع من التعليق الصوتي |
| **Assets** | إيجاد أو توليد أصل بصري مناسب لكل إشارة (صورة، مخطط، أيقونة، GIF، SVG، مقطع) |
| **Composition** | تجميع أصول كل مشهد في تخطيط شرائحي |
| **Animation** | تحريك العناصر بحيث تظهر متزامنة مع السرد الصوتي |
| **Render** | دمج المشاهد المتحركة والصوت في ملف فيديو نهائي |

## بنية المشروع

```
.
├── backend/            # منطق الأنبوب، الوكلاء (agents)، المخططات، الاختبارات، الـ API
│   ├── app/
│   │   ├── agents/     # director.py, planner.py
│   │   ├── config/     # إعدادات النماذج والجودة
│   │   ├── pipeline/    # orchestrator.py — منسّق تنفيذ الأنبوب
│   │   ├── prompts/     # قوالب البرومبت
│   │   ├── schemas/     # نماذج Pydantic (video, scene, script, audio, timestamps, asset)
│   │   ├── services/    # alignment, audio, script_agent, tts_provider
│   │   └── validators/  # scene_validator.py
│   ├── routes/          # video_routes.py — نقاط نهاية الـ API
│   ├── migrations/      # ملفات SQL لقاعدة بيانات Supabase
│   ├── tests/            # اختبارات pytest
│   └── main.py           # نقطة دخول تطبيق FastAPI
├── frontend/            # واجهة المستخدم (React + Vite + Tailwind)
│   └── src/
│       ├── components/  # ScenePlayer.jsx وغيره
│       └── App.jsx
├── data/                # نماذج بيانات محلية (بروبمتات، سيناريوهات، أصول)
├── docs/                # وثائق المنتج، البنية، الإعداد، النشر، سير العمل
├── scripts/             # سكربتات مساعدة للإعداد والاختبار
├── docker-compose.yml
├── requirements.txt
└── .env.example
```

## التقنيات المستخدمة (Tech Stack)

**الخلفية (Backend)**
- Python 3.11+ / FastAPI + Uvicorn
- CrewAI + LiteLLM (تنسيق الوكلاء واستدعاء نماذج LLM، مثل Gemini)
- WhisperX (محاذاة الصوت واستخراج التوقيتات)
- Supabase (قاعدة بيانات وتخزين)
- Pytest / Pytest-asyncio للاختبارات

**الواجهة الأمامية (Frontend)**
- React 19 + Vite
- Tailwind CSS
- ESLint

## نقاط نهاية الـ API الحالية

| الطريقة | المسار | الوصف |
|---|---|---|
| `POST` | `/api/generate` | بدء مهمة توليد فيديو جديدة من تعليمة نصية |
| `GET` | `/api/status/{job_id}` | جلب حالة مهمة معيّنة |
| `GET` | `/api/data/{job_id}/{stage_column}` | جلب مخرجات مرحلة محددة من الأنبوب |
| `GET` | `/api/render/{job_id}` | جلب نتيجة مرحلة الرندر |
| `GET` | `/api/video/{job_id}/download` | تحميل الفيديو النهائي |
| `GET` | `/health` | فحص حالة تشغيل الخادم |

## البدء السريع

### المتطلبات الأساسية

- Git
- Python 3.11 أو أحدث
- Node.js 20 أو أحدث
- ffmpeg (لمرحلة الرندر)
- Docker (اختياري)
- حساب Supabase (لقاعدة البيانات والتخزين)
- مفتاح API لنموذج LLM (مثل Gemini) عبر LiteLLM

### 1. استنساخ المستودع

```bash
git clone <repository-url>
cd ai-video-generation-app
```

### 2. إعداد متغيرات البيئة

```bash
cp .env.example .env
```

ثم عبّئ القيم التالية في `.env`:

```
SUPABASE_URL=...
SUPABASE_KEY=...
GEMINI_API_KEY=...
LITELLM_API_KEY=...
LITELLM_BASE_URL=...
FRONTEND_URL=http://localhost:5173
```

### 3. تشغيل الخلفية (Backend)

```bash
python -m venv venv
source venv/bin/activate   # على Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn backend.main:app --reload
```

الخادم سيعمل على `http://localhost:8000`.

### 4. تشغيل الواجهة الأمامية (Frontend)

```bash
cd frontend
npm install
npm run dev
```

الواجهة ستعمل على `http://localhost:5173`.

### 5. تشغيل الاختبارات

```bash
pytest backend/tests/
```

## التوثيق

| المستند | المحتوى |
|---|---|
| [`docs/PRD.md`](docs/PRD.md) | متطلبات المنتج |
| [`docs/architecture.md`](docs/architecture.md) | بنية النظام التفصيلية |
| [`docs/setup.md`](docs/setup.md) | دليل الإعداد الكامل |
| [`docs/api.md`](docs/api.md) | توثيق الـ API |
| [`docs/deployment.md`](docs/deployment.md) | دليل النشر |
| [`docs/tasks.md`](docs/tasks.md) | قائمة المهام المتاحة للمتدربين |
| [`docs/git-workflow.md`](docs/git-workflow.md) | سير عمل Git |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | قواعد المساهمة |

## قاعدة مهمة

**ممنوع** إضافة كود ميزات كبيرة مباشرة على فرع `main`. يجب أن يمرّ كل تغيير عبر فرع (branch) وطلب سحب (pull request).

راجع [`CONTRIBUTING.md`](CONTRIBUTING.md) و[`docs/git-workflow.md`](docs/git-workflow.md) قبل البدء بأي مساهمة.
