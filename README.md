<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,50:24283b,100:364f6b&height=220&section=header&text=Khabib%20Toshev&fontSize=58&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Backend%20%26%20AI%20Engineer%20%E2%80%A2%20Python%20%E2%80%A2%20FastAPI%20%E2%80%A2%20Django%20%E2%80%A2%20Applied%20LLM&descAlignY=58&descAlign=50" width="100%" alt="Khabib Toshev, Backend and AI Engineer"/>

</div>

I'm a **Backend & AI Engineer** based in Tashkent, Uzbekistan. At **Steppe Venture Builders**, I build production Python APIs, asynchronous pipelines, multi-provider LLM workflows (Claude, OpenAI, Gemini), and self-hosted ONNX inference workers for education, wellbeing, business operations, and creator media products.

Open to **Backend & Applied AI / LLM Engineering** roles.

## Public projects

| Repository | What it shows |
| --- | --- |
| [IELTS Writing Feedback](https://github.com/thekhabib/ielts-writing-demo) | Multimodal IELTS Academic Writing evaluator built with FastAPI and Gemini (`gemini-3.1-flash-lite`). Sends Task 1 chart PNGs + structured JSON data, validates criterion scores against a strict Pydantic JSON Schema, drops ungrounded quotes/corrections via deterministic `ground_quotes` filtering, guards against prompt injection, and maps upstream 429/502/503 errors with pytest tests. |
| [Online Education Bot](https://github.com/thekhabib/online-edu-bot) | Educational Telegram bot built with aiogram 3 and PostgreSQL for structured lesson flows and interactive checks. |

## Selected production work

| Product | My contribution |
| --- | --- |
| [Darstop](https://darstop.com) | Built the FastAPI, aiogram 3, and Celery Telegram bot & Next.js Mini App gateway (680 pytest tests), GHL CRM sync with retries, Zoom attendance and settlement reconciliation, and per-session tutor payout computation. |
| [NERMAN](https://nerman.uz) | Owned backend APIs (DRF, Payme verification, expiring download tokens; 913 pytest tests, mypy strict). Deployed self-hosted background-removal inference (`rembg` + `onnxruntime` `u2net`) in dedicated Celery workers with SHA-256 content-addressed caching, plus a virtual-time Playwright + FFmpeg 1080×1920 @ 30 FPS video render pipeline. |
| [Sokin](https://getsokin.app) | Built a dual-provider AI Coach (Claude & Gemini) with strict JSON schema replies, compact 3/7/30-day behavioral context snapshots, deterministic insight rules, and mobile timeout budgeting (9 s × 2 attempts), alongside family controls, challenges, Kotlin screen-time monitoring, and RevenueCat webhooks (432 pytest tests). |
| IELTSNeon | Built a unified multi-provider LLM evaluation layer (Claude primary, OpenAI, Gemini) with 7 strict JSON Schemas, a versioned prompt registry, multimodal grading (Task 1 chart images + Speaking audio) on Celery, exponential-backoff retries, cross-vendor failover, and a 16,384 output-token cap (606 pytest tests, mypy strict). |
| Internal ERP & MyRehab | Built async FastAPI, SQLAlchemy, and Alembic services for multi-branch financial reporting, POS sync, inventory, and access controls (**Internal ERP**); developed clinic-scoped APIs and contributed to AI-assisted treatment planning with Claude/OpenAI fallback (**MyRehab**). |
| Earlier Backend Systems | Built multi-branch **Sifat Library** APIs (RBAC, Eskiz SMS OTP, Telegram alerts, Celery Beat overdue jobs), **Navoiy Industrial Zones Portal** (Django, Redis cache invalidation, rate limiting), and **Gulistan Bazaar** rental payment allocation/reversal workflows. |

## Core stack

- **AI / LLM & Media:** Anthropic Claude API, OpenAI API, Google Gemini API (`google-genai`), Structured JSON Outputs, Prompt Versioning, Context Engineering, Citation Grounding, Multimodal (Image/Audio), ONNX Runtime, `rembg` (`u2net`), FFmpeg, Playwright
- **Backend & Data:** Python, FastAPI, Django REST Framework, SQLAlchemy, Alembic, PostgreSQL, SQL, Redis, Celery, Celery Beat, aiogram 3, TypeScript (Next.js)
- **Quality & Infrastructure:** Docker, Docker Compose, Linux, Nginx, Gunicorn, Uvicorn, Git, pytest, Ruff, mypy (strict), Sentry, Prometheus

## Contact

[LinkedIn](https://www.linkedin.com/in/khabib-toshev/) · [Telegram](https://t.me/habibtoshev) · [Email](mailto:khabibtoshev@gmail.com)
