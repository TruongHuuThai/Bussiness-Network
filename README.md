# AI-integrated Business Information Network Website

## Project Title (VI)
**Website mạng lưới thông tin doanh nghiệp tích hợp trí tuệ nhân tạo**

## Final Scope (Sprint 1-11)
- Sprint 1-6: core platform, company modules, interactions
- Sprint 7-9: semantic AI search, RAG chatbot, recommendation, network graph
- Sprint 10: testing, Docker, deployment readiness
- Sprint 11: final documentation, academic report assets, handoff package

No DB schema changes or API renaming are introduced in Sprint 11.

## Quick Start (Local)

1. Start Supabase local:

```bash
supabase start
```

2. Start backend:

```bash
cd backend
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

3. Start frontend:

```bash
cd frontend
npm install
npm run dev
```

4. Open:
- Frontend: `http://localhost:3000`
- Swagger: `http://127.0.0.1:8000/docs`

## Quality and Build Commands

Backend:

```bash
cd backend
python -m pytest -vv
```

Frontend:

```bash
cd frontend
npm run typecheck
npm run build
```

## Docker

```bash
docker compose up --build
```

Note: Supabase is managed separately (`supabase start`) and is intentionally not bundled in compose.

## Documentation Index (Sprint 11)
- [00-project-overview.md](docs/00-project-overview.md)
- [01-requirements-analysis.md](docs/01-requirements-analysis.md)
- [02-system-architecture.md](docs/02-system-architecture.md)
- [03-database-design.md](docs/03-database-design.md)
- [04-api-documentation.md](docs/04-api-documentation.md)
- [05-ai-modules.md](docs/05-ai-modules.md)
- [06-testing-report.md](docs/06-testing-report.md)
- [07-deployment-guide.md](docs/07-deployment-guide.md)
- [08-user-manual.md](docs/08-user-manual.md)
- [09-admin-manual.md](docs/09-admin-manual.md)
- [10-demo-script.md](docs/10-demo-script.md)
- [11-presentation-outline.md](docs/11-presentation-outline.md)
- [12-final-handoff-checklist.md](docs/12-final-handoff-checklist.md)

Legacy Sprint 10 compatibility files:
- `docs/deployment-guide.md`
- `docs/api-summary.md`
- `docs/final-qa-checklist.md`
